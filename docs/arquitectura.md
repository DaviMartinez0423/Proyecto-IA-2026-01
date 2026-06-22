# Arquitectura del Chatbot Administrativo — Enfócate Más

## Visión General

El sistema es un chatbot administrativo basado en **LangGraph** que orquesta flujos conversacionales para atender más de 3.000 familias de la institución educativa *Enfócate Más*. Opera 24/7 a través de Twilio WhatsApp API y un widget embebido en la landing page institucional.

---

## Diagrama de Módulos y Nodos (LangGraph)

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ENTRADAS (Sources)                           │
│                                                                     │
│   	Twilio WhatsApp             Landing Page Widget               │
│         │                                     │                     │
└─────────┼─────────────────────────────────────┼────────────────────┘
          │                                     │
          └──────────────┬──────────────────────┘
                         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    GATEWAY / WEBHOOK ROUTER                         │
│              (FastAPI — src/integrations/gateway.py)                │
└─────────────────────────┬───────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  LANGGRAPH STATE MACHINE                            │
│                                                                     │
│  State: { messages, user_id, intent, auth_status, context, logs }    │
│  Definición: src/graph.py                                           │
│  Estado: src/memory/state.py                                        │
│  Flujos: src/flows/conversational_blueprint.py                      │
│                                                                     │
│  ┌──────────────┐                                                   │
│  │   START NODE │                                                   │
│  │  (entrada)   │                                                   │
│  └──────┬───────┘                                                   │
│         │                                                           │
│         ▼                                                           │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              INTENT CLASSIFIER NODE                          │   │
│  │   Clasifica: FAQ | AUTH | PAGOS | MATRICULA | SOPORTE       │   │
│  │   (LLM + embeddings semánticos)                              │   │
│  │   Archivo: src/nodes/classifier.py                           │   │
│  └──────┬────────────┬─────────────┬───────────────────────────┘   │
│         │            │             │                                │
│   [FAQ] │    [AUTH]  │  [PAGOS /   │  [SOPORTE /                   │
│         │            │  MATRICULA] │   OTROS]                       │
│         ▼            ▼             ▼             ▼                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐  ┌──────────┐             │
│  │   FAQ    │ │   AUTH   │ │  PAGOS   │  │ SOPORTE  │             │
│  │  NODE    │ │   NODE   │ │   NODE   │  │  NODE    │             │
│  │ faq.py  │ │ auth.py  │ │ pagos.py │  │soporte.py│             │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘  └────┬─────┘             │
│       │            │            │              │                    │
│       ▼            ▼            ▼              ▼                    │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                  RESPONSE BUILDER NODE                       │   │
│  │    Formatea respuesta en español, clara y breve              │   │
│  │    Archivo: src/nodes/response_builder.py                     │   │
│  └──────────────────────────────┬───────────────────────────────┘   │
│                                 │                                   │
│                                 ▼                                   │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    LOGGER NODE                               │   │
│  │    Registra interacción, métricas, errores                   │   │
│  │    Archivo: src/nodes/logger.py                              │   │
│  └──────────────────────────────┬───────────────────────────────┘   │
│                                 │                                   │
│                                 ▼                                   │
│                             END NODE                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Detalle de Nodos LangGraph

### 1. `intent_classifier_node`

- **Archivo:** `src/nodes/classifier.py`
- **Entrada:** mensaje del usuario + historial de sesión
- **Proceso:** embeddings semánticos + clasificación por LLM
- **Salida:** `intent` ∈ {`faq`, `auth`, `pagos`, `matricula`, `soporte`}
- **Arista condicional:** enruta al nodo correspondiente

### 2. `faq_node`

- **Archivo:** `src/nodes/faq.py`
- **Entrada:** consulta del usuario
- **Proceso:** búsqueda vectorial en documentos institucionales (Word/PDF embebidos)
- **Salida:** respuesta contextual en español
- **Fuente de datos:** `data/embeddings/` + documentos en `data/documents/`
- **Utilidad:** `src/utils/ingest_documents.py` (Pipeline de ingesta de documentos)

### 3. `auth_node`

- **Archivo:** `src/nodes/auth.py`
- **Entrada:** usuario y contraseña
- **Proceso:** validación contra CSV de credenciales (hash comparado, sin exponer datos sensibles)
- **Salida:** `auth_status` ∈ {`ok`, `fail`, `locked`}
- **Seguridad:** no devuelve información personal, solo confirma acceso
- **Fuente de datos:** `data/csv/datos_estudiantes.csv` (generado con script sintético)

> Para generar datos sintéticos de prueba: `python -m src.utils.generate_synthetic_data`

### 4. `pagos_node`

- **Archivo:** `src/nodes/pagos.py`
- **Entrada:** user_id autenticado + consulta
- **Proceso:** lectura de CSV unificado con datos de estudiante
- **Salida:** estado de pago, saldo pendiente, asistencia, información personal
- **Fuente de datos:** `data/csv/datos_estudiantes.csv`

### 5. `soporte_node`

- **Archivo:** `src/nodes/soporte.py`
- **Entrada:** mensaje de soporte
- **Proceso:** detección de urgencia + respuesta estándar + escalación humana si necesario
- **Salida:** respuesta + flag de escalación

### 6. `response_builder_node`

- **Archivo:** `src/nodes/response_builder.py`
- **Entrada:** output de cualquier nodo funcional
- **Proceso:** formateo para WhatsApp (texto plano, máx. 1600 chars) o widget web (HTML)
- **Salida:** mensaje final al usuario

### 7. `logger_node`

- **Archivo:** `src/nodes/logger.py`
- **Entrada:** interacción completa
- **Proceso:** escritura en `logs/interactions.jsonl` con timestamp, user_id, intent, duración
- **Salida:** confirmación de log

---

## Flujo de Estado LangGraph

```python
# Estado compartido entre nodos
class ChatState(TypedDict):
    messages: list[BaseMessage]       # historial conversacional
    user_id: str                      # identificador del usuario
    intent: str                       # intención clasificada
    auth_status: str                  # estado de autenticación
    auth_attempts: int                # intentos fallidos
    context: dict                     # datos recuperados (pagos, etc.)
    channel: str                      # "whatsapp" | "web"
    session_id: str                   # ID de sesión única
    logs: list[dict]                  # registro de la interacción
```

---

## Flujo de Datos

```
Usuario
  │
  ├─→ Twilio WhatsApp API ──→ Webhook FastAPI
  └─→ Landing Page Widget  ──→ REST endpoint
                                    │
                                    ▼
                          LangGraph State Machine
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              data/csv/      data/documents/   data/embeddings/
              (datos_        (Word/PDF FAQs)   (índice vectorial)
              estudiantes.csv)
                    │
                    ▼
              Respuesta formateada
                    │
                    ├─→ WhatsApp API (sendMessage)
                    └─→ HTTP response (widget)
```

---

## Stack Tecnológico

| Capa                       | Tecnología                       |
| -------------------------- | --------------------------------- |
| Orquestación              | LangGraph 0.2+                    |
| LLM                        | OpenAI GPT-4o / Llama3 (vía API) |
| Embeddings                 | sentence-transformers (es)        |
| Vector Store               | ChromaDB (local)                  |
| API Gateway                | FastAPI + Uvicorn                 |
| Canal WhatsApp             | Twilio WhatsApp API               |
| Base de datos fase inicial | CSV (pandas)                      |
| Seguridad                  | passlib (bcrypt), python-dotenv   |
| Logs                       | structlog + JSONL                 |
| Pruebas                    | pytest + locust                   |
| Contenedor                 | Docker + docker-compose           |

---

## Módulos Futuros (documentados, no implementados)

| Módulo           | Descripción                                    | Dependencias                            |
| ----------------- | ----------------------------------------------- | --------------------------------------- |
| Notifications     | Recordatorios automáticos vía Twilio WhatsApp | Cron jobs, API Twilio                   |
| Payments avanzado | Integración pasarela de pagos local            | SDK pasarela, webhooks de confirmación |
| OCR / Visión     | Digitalización de recibos físicos con CNN     | TensorFlow/PyTorch, Tesseract           |
| LMS Integration   | Sincronización con sistema académico          | API LMS, autenticación OAuth2          |
| Voz WhatsApp      | Respuesta por audio vía WhatsApp               | Whisper (STT), TTS engine               |

---

## Consideraciones de Seguridad

- **Auth:** contraseñas almacenadas como hash bcrypt. El nodo solo responde si credenciales coinciden, sin exponer datos personales.
- **Datos sensibles:** nunca se retornan en texto plano. Solo status codes internos.
- **Cumplimiento:** alineado con Ley 1581 de 2012 (habeas data Colombia).
- **Rate limiting:** máx. 3 intentos de autenticación por sesión, luego bloqueo temporal.
- **Variables de entorno:** todas las claves en `.env`, nunca en código fuente.
