# Chatbot Administrativo — Enfócate Más

> Asistente virtual 24/7 para más de 3.000 familias. Automatiza inscripciones, pagos, certificados y consultas frecuentes mediante Twilio WhatsApp y la landing page institucional.

---

## Descripción del Proyecto

**Enfócate Más** es una institución educativa que atiende diariamente a miles de familias con necesidades administrativas recurrentes: consultar pagos, renovar matrículas, obtener certificados, agendar citas y resolver dudas sobre el calendario escolar. Estos procesos, gestionados manualmente, generan cuellos de botella y carga operativa en el personal administrativo.

Este proyecto implementa un **chatbot administrativo avanzado** que resuelve esa problemática mediante:

- Disponibilidad **24/7**, sin depender de horario de oficina.
- Respuestas instantáneas en **español colombiano**.
- Integración nativa con **Twilio WhatsApp** (canal preferido por las familias).
- Acceso a la base de datos institucional (pagos, matrículas, usuarios).
- Arquitectura modular y extensible para crecer con la institución.

---

## Arquitectura Resumida

```
Usuario (WhatsApp / Web)
        │
        ▼
  FastAPI Gateway  ←──── Webhook Twilio / REST endpoint
        │
        ▼
  LangGraph StateGraph
  ┌─────────────────────────────────────┐
  │  intent_classifier_node             │
  │         │ (arista condicional)      │
  │    ┌────┼────┬────────┐             │
  │    ▼    ▼    ▼        ▼             │
  │  faq  auth pagos  soporte           │
  │    └────┴────┴────────┘             │
  │              │                      │
  │    response_builder_node            │
  │              │                      │
  │       logger_node → END             │
  └─────────────────────────────────────┘
        │
        ▼
  Respuesta al canal (WhatsApp API / HTTP JSON)
```

Consulta la arquitectura completa en [`docs/arquitectura.md`](docs/arquitectura.md).

## Estructura de Carpetas

```
enfocate-mas-chatbot/
│
├── src/
│   ├── graph.py
│   ├── flows/
│   ├── integrations/
│   ├── memory/
│   ├── nodes/
│   └── utils/
│
├── data/
│   ├── csv/
│   ├── documents/
│   └── embeddings/
│
├── tests/
├── experiments/
├── docs/
├── logs/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

## Inteligencia Artificial

El sistema utiliza un enfoque de **RAG (Retrieval-Augmented Generation)**:

- Se consultan documentos institucionales usando embeddings
- Se recupera información relevante desde ChromaDB
- Un modelo GPT-4o-mini genera la respuesta final

Esto permite respuestas contextualizadas sin necesidad de entrenar un modelo desde cero.

---

## Benchmark de Modelos

Se evaluaron diferentes configuraciones para encontrar el modelo adecuado

### Configuraciones comparadas

| Modelo        | Embeddings |
| ------------- | ---------- |
| GPT-4o        | OpenAI     |
| GPT-4o-mini   | OpenAI     |
| GPT-3.5-turbo | OpenAI     |

### Resultados

| Configuración                        | F1-Score | Latencia | Costo/1K |
| ------------------------------------- | -------- | -------- | -------- |
| GPT-4o + OpenAI Emb + chunk500        | 0.9316   | 1.74s    | $2.50    |
| GPT-4o-mini + OpenAI Emb + chunk500   | 0.6795   | 0.69s    | $0.15    |
| GPT-3.5-turbo + OpenAI Emb + chunk500 | 1.0000   | 1.00s    | $0.50    |

### Modelo Elegido: GPT-4o-mini

- **Costo mensual estimado:** ~$50-100 USD/mes
- Mejor balance costo / rendimiento
- Respuesta rápida para WhatsApp
- Escalable para miles de usuarios

(El F1= 1.0 de GPT-3.5 puede indicar un sobreajuste en los datos)

### Ejecutar benchmark

```bash
python experiments/benchmark_rag.py
```

### Generar gráficos finales

```bash
python experiments/plot_final_results.py
```

# Instalación

Requisitos previos:

- Python 3.11+
- pip
- Cuenta en OpenAI (o proveedor LLM compatible)
- Cuenta en Twilio (para despliegue)

`python -m venv venv source venv/bin/activate pip install -r requirements.txt`

### Crear entorno virtual e instalar dependencias

```bash
python -m venv venv
source venv/bin/activate       # Linux/Mac
# venv\Scripts\activate        # Windows

pip install -r requirements.txt
```

## Configuración

 Variables necesarias:

* OPENAI_API_KEY
* TWILIO_ACCOUNT_SID
* TWILIO_AUTH_TOKEN
* TWILIO_WHATSAPP_NUMBER

### Inicializar datos de prueba

Los datos sintéticos se generan con el script:

```bash
python -m src.utils.generate_synthetic_data
```

Esto genera `data/csv/datos_estudiantes.csv` con 3.500 registros de prueba.

Para producción, reemplaza con los datos reales de la institución (respetando el formato de columnas documentado en cada nodo).

### Ingestar documentos para FAQ

Copia los documentos institucionales (Word/PDF/TXT) a `data/documents/` y ejecuta:

```bash
python -m src.utils.ingest_documents --folder data/documents/
```

Esto genera el índice vectorial en `data/embeddings/`.

### Iniciar el servidor

```bash
uvicorn src.integrations.gateway:app --reload --port 8000
```

La API estará disponible en `http://localhost:8000`.

### Tests

**Unitarias (`tests/unit/`)**

- `test_auth_node.py` — Extracción de credenciales, normalización de teléfonos, login exitoso/fallido, cuenta bloqueada, nunca expone datos sensibles.
- `test_faq_node.py` — Retorna respuesta IA, fallback si no hay documentos, actualiza contexto.
- `test_pagos_node.py` — Requiere autenticación, consulta pagos/asistencia, actualiza datos.

**Integración (`tests/integration/`)**

- `test_conversational_flow.py` — Routing de intents, flujo auth éxito/fallo, pagos requiere auth, escalación soporte, logger registra, response no vacío.

**Regresión (`tests/regression/`)**

- `test_regression.py` — Hash nunca expuesto, máximo 3 intentos, estado bloqueado permanente, formatos estables, truncado WhatsApp 1600 chars, routing de intents inmutable.

**Vector Store (`tests/vectorstore/`)**

- `test_vectorstore.py` — Validación de ChromaDB y búsqueda vectorial con queries de prueba.

**Carga (`tests/load/`)**

- `locustfile.py` — Simula 100 usuarios concurrentes: FAQ (60%), Auth (25%), Mixto (15%). Valida throughput y latencia.

## Uso Básico

### ¿Qué información es pública? (Sin autenticación)

El chatbot responde **sin necesidad de iniciar sesión** a preguntas generales sobre la institución:

```
Usuario:  ¿Cuál es el horario de atención?
Bot:      📚 El horario de atención en Enfócate Más es de lunes a viernes,
           de 7:00 am a 5:00 pm. Los sábados atendemos de 8:00 am a 12:00 pm.

Usuario:  ¿Dónde están ubicados?
Bot:      Nos encontramos en [dirección de la institución]. 
           Horario: Lunes a Viernes 8am-6pm.

Usuario:  ¿ Cuáles son los requisitos de matrícula?
Bot:      Los requisitos son: [respuesta basada en documentos subidos]
```

### ¿Qué información requiere autenticación?

Para consultar **pagos, asistencia o información personal**, el usuario debe iniciar sesión.

#### Opción 1: Login con número de teléfono

```
Usuario:  Quiero ver mis pagos
Bot:      🔐 Para consultar esta información necesito verificar tu identidad.
           Por favor, ingresa tu número de teléfono.

Usuario:  +57 300 123 4567
Bot:      ✅ Hola, [Nombre del estudiante]. ¿En qué te puedo ayudar?

Usuario:  ¿cuánto debo?
Bot:      💰 Estado de Cuenta:
           • Pensión: $350.000 pagado / $50.000 pendiente
           • Clases: $120.000 pagado / $0 pendiente
           ✅ ¡Estás al día!
```

#### Opción 2: Login con correo y contraseña

```
Usuario:  usuario: micorreo@mail.com contraseña: miClave123
Bot:      ✅ Hola, [Nombre]. ¿En qué te puedo ayudar?
```

**Datos actualizables:**

- Correo electrónico
- Contraseña
- Teléfono principal
- Nombre completo

### Consultar información del estudiante (usuario autenticado)

El usuario autenticado puede consultar su información personal y académica:

```
Usuario:  ¿tengo hermano?
Bot:      📋 Información del Estudiante:
          • Nombre: Juan Perez
          • Colegio: Instituto Central
          • Grupo: Grupo 1
          • Tiene hermano: SI
          • Correo: juan.perez@mail.com

Usuario:  ¿cómo voy en asistencia?
Bot:      📚 Resumen de Asistencia:
          • Total clases: 44
          • Asistidas: 30 (68%)
            - Con pago: 15
            - Sin pago: 15
          • No asistió: 14
          ✅ Asististe a la última clase ✓

Usuario:  ¿en estos días tenemos clase?
Bot:      📚 Resumen de Asistencia:
          (muestra información general de asistencia)

Usuario:  ¿cuánto debo?
Bot:      💰 Estado de Cuenta:
          • Pensión: $48.772 pagado / $45.290 pendiente
          • Clases: $120.000 pagado / $120.000 pendiente
          ⚠️ Saldo pendiente: $99.024
```

**Consultas disponibles:**

- Información general (nombre, colegio, grupo, hermano, correo)
- Estado de asistencia (total, asistidas, con/sin pago, última clase)
- Estado de cuenta (pagos, deudas, saldos)
- Teléfonos registrados

## Generación de Datos Sintéticos

Este módulo genera datos sintéticos de estudiantes para pruebas y desarrollo.

### Ubicación

```bash
src/utils/generate_synthetic_data.py
```

### Ejecución

```bash
python -m src.utils.generate_synthetic_data
```

Esto genera un archivo `datos_estudiantes.csv` en el directorio actual con 3.500 registros.

### Configuración

Puedes ajustar los parámetros al inicio del script:

| Variable                | Descripción                    | Valor por defecto |
| ----------------------- | ------------------------------- | ----------------- |
| `NUM_REGISTROS`       | Cantidad de registros a generar | 3500              |
| `CLASE_VALOR_NORMAL`  | Valor de clase sin hermano      | 10000             |
| `CLASE_VALOR_HERMANO` | Valor de clase con hermano      | 8000              |

### Estructura del CSV generado

| Campo                               | Descripción                              |
| ----------------------------------- | ----------------------------------------- |
| `country_code`                    | Código de país (57 para Colombia)       |
| `cellphone`                       | Número de teléfono móvil               |
| `TIENE_HERMANO`                   | Si tiene hermano en el sistema (SI/NO)    |
| `PAGO_MATRICULA`                  | Monto pagado de matrícula                |
| `PAGO_CLASES`                     | Monto total pagado de clases              |
| `DEBE_MATRICULA`                  | Monto pendiente de matrícula             |
| `DEBE_CLASES`                     | Monto pendiente de clases                 |
| `SALDO_NETO_REAL`                 | Saldo neto numérico                      |
| `SALDO_NETO_PALABRA`              | Saldo en texto (A_FAVOR/DEBE/PAZ_Y_SALVO) |
| `HISTORIAL_ASISTENCIA_Y_PAGOS`    | Historial separadas por `                 |
| `nombre_estudiante`               | Nombre completo                           |
| `CUANTAS_CLASES_LLEVAMOS`         | Total de clases del curso                 |
| `CUANTAS_CLASES_ASISTIO`          | Clases asistidas                          |
| `CUANTAS_CLASES_ASISTIO_CON_PAGO` | Clases asistidas con pago                 |
| `CUANTAS_CLASES_ASISTIO_SIN_PAGO` | Clases asistidas sin pago                 |
| `CUANTAS_CLASES_NO_HA_ASISTIDO`   | Clases no asistidas                       |
| `ASISTIO_SI_NO_A_LA_ULTIMA_CLASE` | Asistió a última clase (SI/NO)          |
| `ASISTIO_ULTIMOS_3_MESES`         | Asistencia últimos 3 meses (SI/NO)       |
| `COLEGIO`                         | Nombre del colegio                        |
| `COLEGIO_SLUG`                    | Slug del colegio                          |
| `GRUPO`                           | Grupo asignado                            |
| `CORREO`                          | Correo electrónico                       |
| `CONTRASENA`                      | Contraseña generada                      |
| `all_phone_numbers`               | Teléfonos separados por `;`            |

## Seguridad

- **Contraseñas:** almacenadas como hash bcrypt. El sistema nunca guarda ni transmite contraseñas en texto plano.
- **Auth:** máximo 3 intentos por sesión. Cuenta bloqueada automáticamente tras el tercer fallo.
- **Datos sensibles:** el nodo auth solo confirma acceso/denegación. Nunca expone información personal.
- **Firmas WhatsApp:** verificación HMAC-SHA256 en cada mensaje entrante.
- **Variables de entorno:** todas las claves fuera del código fuente (`.env`).
- **Cumplimiento:** diseñado según la **Ley 1581 de 2012** (habeas data, Colombia).

---

## Arquitectura de Referencia LangGraph

Este proyecto sigue los patrones oficiales de [LangGraph](https://langchain-ai.github.io/langgraph/):

- `StateGraph` con `TypedDict` para estado tipado
- `MemorySaver` como checkpointer para memoria conversacional por sesión
- Aristas condicionales (`add_conditional_edges`) para enrutamiento dinámico
- Nodos como funciones puras que reciben y retornan diccionarios de estado

## Licencia

Uso interno — Institución Educativa Enfócate Más © 2026

## Flujo de Entregas

### Desarrollo y Pruebas Locales

Antes de desplegar a producción, el chatbot se desarrolla y prueba localmente usando la API REST:

1. **Iniciar el servidor:**

   ```bash
   uvicorn src.integrations.gateway:app --reload --port 8000
   ```
2. **Probar con curl** (ejemplos en la sección siguiente):

   ```bash
   curl -X POST http://localhost:8000/chat/web \
     -H "Content-Type: application/json" \
     -d '{"session_id": "test-1", "message": "¿Cuál es el horario?"}'
   ```

Esta etapa permite validar todos los flujos sin costos de Twilio y sin exponer el servidor a internet.

---

### Despliegue en Producción con WhatsApp

Una vez validado localmente, se despliega para pruebas en WhatsApp real:

1. **Configurar Twilio** (ver sección "Configuración de Twilio WhatsApp"):

   - Crear cuenta en Twilio
   - Configurar el webhook apuntando al servidor desplegado
   - Obtener número de WhatsApp
2. **Desplegar el servidor** (opciones):

   - **Render / Railway / Fly.io:** `uvicorn src.integrations.gateway:app --host 0.0.0.0 --port $PORT`
   - **Docker:** `docker compose up --build -d`
   - **VPS propio:** Same que local pero con dominio/IP pública
3. **Exponer webhook** (si es desarrollo):

   ```bash
   ngrok http 8000
   # Usar la URL de ngrok como webhook en Twilio
   ```
4. **Probar en WhatsApp:** Enviar mensajes al número de la institución desde un celular real.

---

### Interacción vía WhatsApp

El usuario escribe al número de WhatsApp de la institución (mismos flujos que arriba):

### Interacción vía Widget Web (API)

```bash
curl -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "abc-123",
    "message": "¿Cuáles son los requisitos de matrícula?",
    "user_id": ""
  }'
```

Respuesta:

```json
{
  "session_id": "abc-123",
  "response": "Para matricularte en Enfócate Más necesitas: ...",
  "timestamp": "2025-04-11T14:30:00"
}
```

### Ejemplos de API para pruebas

**Iniciar sesión con teléfono:**

```bash
curl -s -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "test-1", "message": "3874290099"}'
```

**Consultar información personal:**

```bash
curl -s -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "test-1", "message": "tengo hermano?"}'
```

**Consultar asistencia:**

```bash
curl -s -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "test-1", "message": "como voy en asistencia"}'
```

**Consultar estado de cuenta:**

```bash
curl -s -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "test-1", "message": "cuánto debo"}'
```

**Actualizar datos:**

```bash
# Actualizar correo
curl -s -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "test-1", "message": "actualizar mi correo a nuevo@correo.com"}'

# Actualizar contraseña
curl -s -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "test-1", "message": "cambiar mi contraseña a nueva123"}'

# Actualizar teléfono
curl -s -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "test-1", "message": "cambiar mi telefono a 3209876543"}'

# Actualizar nombre
curl -s -X POST http://localhost:8000/chat/web \
  -H "Content-Type: application/json" \
  -d '{"session_id": "test-1", "message": "cambiar mi nombre a Ana Lopez"}'
```

**Nota:** El número de teléfono (3874290099) es un dato de ejemplo. Usa un teléfono existente en `data/csv/datos_estudiantes.csv` para probar.
