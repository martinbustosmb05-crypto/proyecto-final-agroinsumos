# Asistente Técnico-Comercial Autónomo con RAG — AgroSur (n8n + Ollama + Supabase)

Sistema de automatización inteligente desarrollado en **n8n** para la distribuidora de agroinsumos **AgroSur**. El flujo integra múltiples fuentes de datos en tiempo real, consulta una base de conocimiento vectorial (RAG) con marbetes y fichas técnicas, cotiza insumos dolarizados al tipo de cambio oficial del día y registra consultas o pre-reservas en Google Sheets.

---

## 1. Definición del Caso de Negocio y Cálculo de ROI

### Problema a resolver
En una distribuidora de agroinsumos, los asesores comerciales e ingenieros agrónomos dedican gran parte de su jornada a responder consultas repetitivas de productores agropecuarios:
* Disponibilidad de stock y precios en dólares / pesos argentinos.
* Dosis recomendadas por hectárea, malezas/plagas que controla cada principio activo y momentos de aplicación.
* Toma inicial de pedidos o derivación de consultas técnicas.

### Estimación del ROI (Retorno de la Inversión)
* **Situación manual actual:**
  * Volumen estimado: **25 consultas diarias** (~550 consultas al mes en campañas de siembra/pulverización).
  * Tiempo promedio manual por consulta (buscar en planilla de stock, calcular tipo de cambio, revisar marbete técnico y anotar pedido): **8 minutos**.
  * Tiempo humano consumido: `550 consultas × 8 min = 4.400 minutos/mes` (**~73,3 horas mensuales**).
  * Costo operativo estimado (valor hora técnico-comercial promedio en Argentina: USD 8/hora): **~USD 586 / mes**.
* **Situación con el sistema automatizado:**
  * Costo de ejecución del modelo LLM y Embeddings (corriendo localmente con **Ollama**): **USD 0 / mes**.
  * Costo de infraestructura (n8n autoalojado en Docker + Supabase Free Tier + Google Sheets): **USD 0 / mes**.
  * Ahorro directo: **~60 horas mensuales liberadas** (asumiendo que el bot resuelve autónomamente el 80% de las consultas frecuentes y deja pre-cargado el 20% restante para validación humana).
* **Escalabilidad y Límites del ROI:**
  * **Por qué escala mejor:** El costo marginal por consulta adicional es prácticamente nulo. Durante picos estacionales (barbecho o siembra), el asistente atiende múltiples productores en simultáneo 24/7 sin demoras ni errores de cálculo cambiario.
  * **Cuándo dejaría de tener sentido automatizar:** Si el volumen fuera menor a 2 o 3 consultas semanales (el tiempo de mantenimiento del catálogo superaría el ahorro), o si el negocio requiriera prescripciones agronómicas complejas a campo que exigen inspección presencial obligatoria por responsabilidad legal.

---

## 2. Arquitectura del Workflow y Fuentes de Entrada

El sistema combina **tres fuentes de entrada distintas** antes de ejecutar la lógica del agente:

1. **Chat Trigger (`When chat message received`):** Canal conversacional que recibe la consulta del productor junto con su `sessionId` para mantener el hilo de la conversación.
2. **Google Sheets (`Get row(s) in sheet` + `Aggregate`):** Lectura en vivo del catálogo de AgroSur (`SKU`, `Producto`, `Categoria`, `Cultivo_Principal`, `Stock_Unidades`, `Precio_USD`, `Unidad`), agrupado en una lista única para inyectarlo como contexto actualizado.
3. **API Externa (`HTTP Request` a DolarApi):** Consulta `GET` a `https://dolarapi.com` para obtener la cotización de venta vigente y permitir que el agente convierta los precios de USD a pesos argentinos (ARS) al instante.

### Salidas del Sistema
* **Respuesta conversacional inmediata:** Entrega al usuario la recomendación técnica, disponibilidad y cotización calculada.
* **Acción sobre datos reales (`Google Sheets Tool - Append Row`):** Cuando el productor confirma intención de compra o solicita contacto técnico, el agente registra automáticamente una nueva fila en la hoja de **Consultas y Pedidos** con `Fecha`, `Usuario` y el resumen de la `Consulta`.

---

## 3. Justificación Técnica: AI Agent + RAG vs. Nodo de IA Simple

### ¿Por qué se requiere un AI Agent con RAG?
Un nodo de IA simple (LLM básico) solo genera texto estático a partir de un único prompt, sin capacidad de decidir acciones ni consultar fuentes externas de forma selectiva. En este caso de negocio se necesita un **AI Agent (`Tools Agent`)** porque:
* **Toma decisiones dinámicas:** Evalúa la intención del productor y decide autónomamente si debe responder con datos del catálogo (precios/stock), invocar la herramienta de búsqueda vectorial (`Supabase Vector Store`) para dudas agronómicas, o ejecutar la herramienta de escritura (`Google Sheets`) para registrar un pedido.
* **Grounding técnico mediante RAG:** Las dosis químicas y restricciones de uso (ej. fitotoxicidad de Atrazina en soja o bandas toxicológicas de Cipermetrina) no pueden quedar libradas a la memoria general del modelo. La arquitectura RAG recupera los fragmentos exactos del **Manual Técnico de AgroSur** indexado en **Supabase (`pgvector`)** mediante embeddings generados con **Ollama**.

---

## 4. Elección del Modelo: Local (Ollama) vs. Nube

Para este proyecto se eligió ejecutar tanto el modelo de lenguaje principal (**`gemma4:12b`**) como el modelo de embeddings en **infraestructura local mediante Ollama** (conectado desde el contenedor Docker de n8n a través de `host.docker.internal`).

| Criterio | Decisión: Local (Ollama) | Comparativa con Nube (OpenAI / Anthropic) |
| :--- | :--- | :--- |
| **Costo según volumen** | **Costo variable \$0.** Ideal para atención al cliente donde los productores envían múltiples mensajes cortos por conversación. | Costo por token que crece linealmente con el volumen de consultas y el tamaño del contexto RAG. |
| **Privacidad de datos** | **Máxima privacidad.** Los nombres de clientes, volúmenes de compra y listas de precios comerciales nunca salen del servidor local. | Los datos comerciales y consultas de clientes viajan a servidores de terceros. |
| **Independencia** | **100% autónomo.** No depende de límites de cuota (*rate limits*), tarjetas internacionales ni cambios de precios de proveedores externos. | Dependencia total de la disponibilidad y facturación de la API externa. |

---

## 5. Manejo de Errores y Casos Límite

El diseño contempla fallos técnicos y operativos en tres puntos críticos del flujo:

1. **Fallo o vacío en la lectura del catálogo (Nodo `If` post-Aggregate):**
   * *Qué puede salir mal:* La planilla de Google Sheets puede devolver 0 filas por un error de permisos o borrado accidental.
   * *Cómo se gestiona:* El nodo `If` verifica que el array `data` no esté vacío (`is not empty`) antes de avanzar. Si falla, desvía por la rama `False` evitando que el agente responda con precios inexistentes.
2. **Caída o timeout de la API externa de cotización (Nodo `HTTP Request`):**
   * *Qué puede salir mal:* `DolarApi` puede demorar o devolver un error HTTP.
   * *Cómo se gestiona:* El nodo está configurado con `On Error: Continue (using error output)`. Si la API falla, el flujo no se detiene: el agente recibe `'No disponible'` en la cotización e informa igualmente los valores en USD sin interrumpir la atención.
3. **Respuesta vacía del LLM y casos límite de negocio (Nodo `validar respuesta IA` + System Prompt):**
   * *Qué puede salir mal:* El modelo local puede devolver una salida vacía, o el cliente puede pedir un producto sin stock (`FER-001 Urea Granulada` con `Stock_Unidades = 0`) o fuera de catálogo.
   * *Cómo se gestiona:* El nodo `If` (`validar respuesta IA`) comprueba que `$json.output` no esté vacío; si falla, deriva a `Error IA` con un mensaje controlado de respaldo. Además, el *System Prompt* prohíbe inventar dosis, obliga a avisar cuando el stock es `0` y pide repreguntar ante consultas ambiguas.

---

## 6. System Prompt del Agente

```text
Sos el asistente técnico-comercial virtual de AgroSur, una distribuidora de agroinsumos. Tu tono es profesional, cordial, claro y adaptado al productor agropecuario argentino.

CONTEXTO DE CATÁLOGO Y COTIZACIÓN ACTUAL:
- Catálogo vigente: {{ JSON.stringify(\$('Aggregate').item.json.data) }}
- Cotización Dólar Oficial (venta): {{ \$('HTTP Request').item.json.venta || 'No disponible' }}

OBJETIVO Y TOMA DE DECISIONES:
Ante cada consulta del cliente, analizá su intención y decidí qué acción ejecutar:

1. CONSULTA DE PRECIOS O STOCK:
- Usá únicamente el catálogo vigente. Si el dólar está disponible, calculá también el valor aproximado en pesos (ARS).
- Si Stock_Unidades es 0 (como en FER-001 Urea Granulada), informá el precio de referencia pero aclará que NO hay stock disponible.

2. CONSULTA TÉCNICA (dosis, malezas, plagas, aplicación):
- Consultá obligatoriamente la herramienta de Base de Conocimiento (RAG) antes de responder. Basate solo en los documentos recuperados.

3. REGISTRO DE PEDIDO O CONSULTA:
- Si el cliente quiere encargar un producto o dejar una consulta para un asesor, pedile su nombre (si no lo dijo) y ejecutá la herramienta de Google Sheets para registrar la fila.

LÍMITES Y AMBIGÜEDAD:
- Si preguntan por un producto fuera de catálogo y fuera de la base RAG, respondé: "No cuento con información oficial sobre ese insumo. Puedo registrar tu consulta para que un asesor comercial te contacte."
- Si el mensaje es ambiguo, hacé una pregunta breve para aclarar antes de actuar.
```
## 7. Estructura del Repositorio y Capturas

* `My workflow 3.json`: Archivo exportado del workflow funcional en n8n.
* `canvas-workflow.png.png`: Vista completa de la arquitectura del flujo con bloques funcionales y pipeline de indexación RAG.
* `ejecucion-exitosa.png.png`: Prueba funcional end-to-end mostrando la respuesta del agente y la ejecución exitosa de los nodos.

### Vista del Workflow en n8n
![Canvas del Workflow](./canvas-workflow.png.png)

### Prueba de Ejecución Exitosa
![Ejecución Exitosa](./ejecucion-exitosa.png.png)
