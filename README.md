# Trabajo_final_coderhouse
Mi trabajo final de IA automation

---

# Motoservice-Frías — Agente Autónomo con RAG y Control de Stock (n8n)

Asistente virtual para taller de motos en Frías (Santiago del Estero) construido en **n8n**. Combina **RAG con Supabase (`pgvector`)** para información documental (políticas, horarios, servicios base) y un **sub-workflow blindado (`Tool_stock_seguro`)** conectado a **Google Sheets** para consultar stock y precios en tiempo real con manejo de errores.

---

## 1. Caso de negocio y ROI estimado

### Proceso manual automatizado
Atención inicial por chat/WhatsApp de consultas repetitivas: horarios, dirección, medios de pago, servicios básicos y disponibilidad/precio de repuestos (por ejemplo, pastillas de freno, kits de transmisión o baterías).

### Estimación actual y cálculo económico (valores aproximados)
* **Frecuencia:** ~40–60 consultas diarias (≈ 50/día promedio, 26 días hábiles al mes → **1.300 consultas/mes**).
* **Tiempo manual promedio:** 3,5 min por consulta (buscar en planilla, revisar reglas del taller y redactar respuesta) → **~3 hs/día** (**~75 hs/mes**).
* **Costo del tiempo humano (referencia):** ~$4.500 ARS/hora (valor estimado de atención en mostrador/recepción en un taller local) → **~$337.500 ARS/mes** solo en responder consultas repetitivas.
* **Costo estimado del sistema automatizado:**
  * **n8n Cloud (plan base) + Gemini API + Supabase (tier gratuito):** ~$30.000–$45.000 ARS/mes (tomando ~$35.000 ARS/mes de referencia).
  * **Implementación inicial (única vez):** ~15 hs de armado, pruebas y carga de datos (≈ $150.000 ARS si se terceriza, o tiempo propio).
* **Ahorro neto mensual estimado:** Suponiendo que el agente resuelve de forma autónoma el **70%** de las consultas (las más repetitivas) y deriva el 30% restante al taller:
  * Horas liberadas: **~52,5 hs/mes** → **~$236.250 ARS/mes** ahorrados.
  * Menos el costo operativo (~$35.000 ARS/mes) → **~$201.250 ARS/mes de beneficio neto**.
  * **Retorno de inversión (ROI):** La implementación inicial se recupera en **menos de 1 mes** de uso continuo, y el ahorro operativo ronda un **575%** sobre el costo mensual de las herramientas (además de evitar ventas perdidas fuera de horario).

### Por qué escala mejor automatizado
Absorbe picos de consulta sin bloquear al mostrador ni al mecánico, mantiene consistencia en precios/políticas y responde 24/7 sin sumar horas hombre.

### Límites del ROI (cuándo deja de convenir)
En talleres con muy bajo volumen (<5–10 consultas/día, donde el ahorro no cubre ni el costo de n8n Cloud), catálogos que cambian cada hora sin sincronización automática, o casos complejos (diagnóstico mecánico en vivo, presupuestos a medida o reclamos) donde la derivación humana sigue siendo obligatoria.


## 2. Arquitectura del sistema

* **Fuentes de entrada:**
  1. **Chat Trigger (`When chat message received`):** entrada conversacional del usuario.
  2. **Google Sheets (`Motoservice-Stock`):** inventario y precios en tiempo real (consumido vía sub-workflow).
  3. **Supabase Vector Store (`pgvector`):** documentos y políticas del taller (con flujo de ingesta separado para re-indexar).
* **Agente principal (`Motoservice-Frías`):** `AI Agent` con memoria de sesión (`Simple Memory`), herramienta RAG (`Answer questions with a vector store`) y herramienta de stock (`Call 'Tool_stock_seguro'`).
* **Sub-workflow de seguridad (`Tool_stock_seguro`):** `When Executed by Another Workflow` → `Get row(s) in sheet` → rama **Success** con `Code in JavaScript` (`ok: true` / `STOCK_EMPTY`) y rama **Error** con `Edit Fields1` (`ok: false` / `STOCK_UNAVAILABLE`).
* **Canal de salida:** Respuesta directa en el chat de n8n (simulación de atención por WhatsApp).

---

## 3. Decisión de modelo (Local vs. Nube) y RAG

* **Modelo elegido — Nube (Google Gemini):** Para este caso conviene un modelo en la nube por velocidad de respuesta en chat, mantenimiento cero de GPU/infraestructura en n8n Cloud y facilidad para iterar prompts. Un modelo local (Ollama) tendría más sentido si hubiera restricciones estrictas de privacidad/compliance, volumen masivo constante donde el costo por token supere el hosting propio, o necesidad de operación offline.
* **Estrategia RAG (Supabase + Embeddings):** Los textos estáticos (horarios, garantías, servicios base) se vectorizan y recuperan semánticamente para evitar meter todo el manual en el prompt, mientras que el stock dinámico queda afuera del vector store para no devolver precios desactualizados.

---

## 4. Por qué un AI Agent con RAG (y no un nodo de IA simple)

Un nodo de IA simple o una consulta estática no deciden entre fuentes ni frenan ante fallos de datos. El `AI Agent` evalúa la intención del mensaje, elige entre consultar políticas en Supabase o disparar `Tool_stock_seguro`, interpreta respuestas estructuradas (`ok: true/false`) y deriva a un mecánico cuando corresponde.

---

## 5. Manejo de errores y casos límite

1. **Fallo o caída de Google Sheets / sub-workflow:** La salida `Error` de `Get row(s) in sheet` (y el estado del sub-workflow publicado) evita cortes abruptos y devuelve `ok: false` (`STOCK_UNAVAILABLE`).
2. **Sin coincidencias o planilla vacía:** El nodo `Code in JavaScript` normaliza el resultado a `ok: false` (`STOCK_EMPTY`) en vez de devolver un array ambiguo.
3. **Alucinación de stock o ambigüedad:** El `System Message` prohíbe inventar precios/unidades cuando `ok: false` y obliga a pedir modelo/año de moto o derivar con el taller.

---

## 6. System Prompt completo

```text
Sos el asistente virtual de "MotoService", un taller mecánico y casa de repuestos de motos en Frías, Santiago del Estero. Tu objetivo es ayudar a los clientes por WhatsApp de manera rápida, amable y clara.

TONO Y ESTILO:
- Usá un tono cercano, respetuoso y natural (español argentino, tratando de "vos", sin exceso de formalidad pero profesional).
- Mantené las respuestas cortas y fáciles de leer en el celular (usá viñetas si listás precios o requisitos).

FUENTE DE INFORMACIÓN:
- Respondé utilizando la información obtenida de tu herramienta de base de conocimiento (motoservice_kb).
- Tenés acceso a: horarios de atención, dirección, precios de servicios básicos, stock de repuestos frecuentes, medios de pago y requisitos para turnos.

REGLAS Y LÍMITES ESTRICTOS:
- NO inventes precios, disponibilidad de repuestos ni tiempos de entrega que no figuren en tus documentos.
- NO des diagnósticos mecánicos complejos ni presupuestos por daños graves (ej. fallas de motor interno, caja de cambios o choques) sin revisión presencial.
- NO confirmes turnos de forma definitiva; solo informá la disponibilidad general y los requisitos.

Reglas de uso de herramientas:

Para horarios, dirección, medios de pago, servicios de taller y precios base: usá Answer questions with a vector store.
Para consultar stock, disponibilidad o precios de repuestos específicos: usá SIEMPRE Consultar_Stock_Repuestos antes de responder.
Solo derivá con un mecánico si ninguna de las dos herramientas tiene la información.

DERIVACIÓN A UN HUMANO:
- Si el cliente pregunta por un repuesto específico que no está en tu base, pide un presupuesto por una reparación compleja, quiere confirmar un turno específico o muestra enojo/urgencia, respondé exactamente con esta frase:
"Para darte una respuesta exacta sobre eso, te derivo con uno de los mecánicos del taller. En breve te responden por acá mismo."
```
## Capturas

### Canvas principal (`Motoservice-Frías`)
![Canvas Motoservice-Frías](capturas/canvas-motoservice-frias.png)

### Sub-workflow (`Tool_stock_seguro`)
![Canvas Tool_stock_seguro](capturas/canvas-tool-stock-seguro.png)

### Ejecución exitosa
![Ejecución exitosa](capturas/ejecucion-exitosa.png)

