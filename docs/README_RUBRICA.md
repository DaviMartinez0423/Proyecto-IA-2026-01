# README Técnico — Chatbot Administrativo Enfócate Más

## Basado en LangGraph + RAG + GPT-4o-mini

---

## Índice

1. [¿Qué es RAG?](#qué-es-rag)
2. [¿Cómo funciona RAG?](#cómo-funciona-rag)
3. [¿Qué son los chunks de 500?](#qué-son-los-chunks-de-500)
4. [¿Qué es ChromaDB?](#qué-es-chromadb)
5. [¿Por qué se usa una base de datos vectorial?](#por-qué-se-usa-una-base-de-datos-vectorial)
6. [¿Qué es un embedding?](#qué-es-un-embedding)
7. [Arquitectura del Sistema RAG](#arquitectura-del-sistema-rag)
8. [El Modelo: GPT-4o-mini](#el-modelo-gpt-4o-mini)
9. [Métricas del RAG](#métricas-del-rag)
10. [Validación del RAG](#validación-del-rag)
11. [Benchmark de Modelos](#benchmark-de-modelos)
12. [Resultados](#resultados)
13. [Estructura del Proyecto](#estructura-del-proyecto)
14. [Parte 1: Comprensión del Modelo](#parte-1-comprensión-del-modelo)
15. [Parte 2: Entrenamiento y Personalización](#parte-2-entrenamiento-y-personalización)
16. [Parte 3: Métricas y Resultados](#parte-3-métricas-y-resultados)
17. [Parte 4: Calidad de la Presentación](#parte-4-calidad-de-la-presentación)

---

## Introducción

Este proyecto implementa un **chatbot administrativo inteligente** para la institución  *EnfócateMás* , capaz de automatizar consultas frecuentes sobre pagos, matrículas, horarios y soporte.

El sistema utiliza una arquitectura moderna basada en:

* **LangGraph** para la orquestación conversacional
* **RAG (Retrieval-Augmented Generation)** para acceso a conocimiento institucional
* **GPT-4o-mini** como modelo generativo

## ¿Qué es RAG?

**RAG (Retrieval-Augmented Generation)** es una arquitectura de inteligencia artificial que combina:

1. **Recuperación (Retrieval):** Busca información relevante en una base de datos vectorial
2. **Generación (Generation):** Usa un modelo de lenguaje (LLM) para generar respuestas}

Esto nos permite:

| Sin RAG                                     | Con RAG                                           |
| ------------------------------------------- | ------------------------------------------------- |
| El LLM solo conoce datos de entrenamiento   | El LLM accede a información actualizada          |
| Puede inventar información (alucinaciones) | Responde con datos verificados                    |
| No conoce información institucional        | Conoce documentos específicos de la institución |
| Conocimiento genérico                      | Conocimiento personalizado                        |

---

## ¿Cómo funciona RAG?

### Pipeline general:

```
Usuario → Clasificación de intención → Flujo (FAQ/Auth/Pagos/Soporte) → Respuesta
```

### Pipeline RAG:

```
Documento → Chunking → Embeddings → ChromaDB → Búsqueda → Contexto → LLM → Respuesta
```

1. **Generación:** El LLM genera la respuesta basada en el contexto

---

## ¿Qué son los chunks de 500?

Los **chunks** son fragmentos de texto en los que se dividen los documentos para el proceso de RAG.

### ¿Por qué 500 tokens?

| Tamaño              | Ventaja         | Desventaja        |
| -------------------- | --------------- | ----------------- |
| 200 tokens           | Rápido         | Pierde contexto   |
| **500 tokens** | Balance óptimo | -                 |
| 1000 tokens          | Más contexto   | Diluye relevancia |

### Ejemplo práctico:

```
Documento original (3000 tokens):
────────────────────────────────────────────────────────
"Enfócate Más es una institución educativa que ofrece
programas de preparación académica. Nuestros horarios
son de lunes a viernes de 8am a 6pm..."

Chunking con chunk_size=500:
────────────────────────────────────────────────────────
Chunk 1: "Enfócate Más es una institución educativa..."
         (500 tokens) ✓

Chunk 2: "Nuestros horarios son de lunes a viernes..."
         (500 tokens) ✓

Chunk 3: "Los programas incluyen matemáticas, física..."
         (500 tokens) ✓

Chunk 4: "Contáctenos al +57 302 8276259..."
         (500 tokens) ✓
```

## Componentes del sistema

| Componente  | Función                         |
| ----------- | -------------------------------- |
| LangGraph   | Orquesta el flujo conversacional |
| GPT-4o-mini | Genera respuestas                |
| Embeddings  | Representación semántica       |
| ChromaDB    | Búsqueda vectorial              |
| FastAPI     | Gateway de comunicación         |
| Twilio      | Canal WhatsApp                   |

## ¿Qué es ChromaDB?

**ChromaDB** es una base de datos vectorial de código abierto diseñada para almacenar y buscar embeddings.

### ¿Qué almacena ChromaDB en nuestro proyecto?

```
ChromaDB Collection: "faq_docs"
├── id: "uuid-1234"
├── embedding: [0.123, -0.456, 0.789, ...]  # 1536 dims (OpenAI)
├── document: "Lunes a viernes de 8am a 6pm..."
├── metadata: {"source": "horarios.docx", "page": 1}
│
├── id: "uuid-5678"
├── embedding: [0.234, -0.567, 0.890, ...]
├── document: "Requisitos de matrícula: diploma, certificados..."
├── metadata: {"source": "matricula.pdf", "page": 2}
```

---

## ¿Por qué se usa una base de datos vectorial?

### Respuesta corta:

Porque los **embeddings** son vectores numéricos, y necesitamos buscar por **similitud semántica**, no por palabras exactas.

### Comparación:

| Base de datos                     | Búsqueda                     | Ejemplo                                  |
| --------------------------------- | ----------------------------- | ---------------------------------------- |
| **SQL (MySQL, PostgreSQL)** | Por índice, palabras exactas | `WHERE texto = 'horario'`              |
| **Vectorial (ChromaDB)**    | Por significado               | `WHERE similar_a('horario de clases')` |

### Ejemplo práctico:

| Pregunta                 | SQL (fracasa)                          | Vectorial (éxito)                     |
| ------------------------ | -------------------------------------- | -------------------------------------- |
| "¿Cuál es el horario?" | ❌ No encuentra "horario de atención" | ✅ Encuentra "Lunes a viernes 8am-6pm" |
| "¿Cuándo abren?"       | ❌ No coincide con "horario"           | ✅ Encuentra horarios                  |

### ¿Qué datos almacenamos en ChromaDB?

```
📁 data/embeddings/
└── chroma.sqlite3
    │
    └── Collection: "faq_docs" (102 chunks)
        ├── Documentos institucionales (.docx, .pdf)
        ├── FAQs de la institución
        ├── Horarios y calendario
        ├── Requisitos de matrícula
        └── Políticas y procedimientos
```

### ¿Cómo sé si los datos están bien?

```bash
# Verificar con el test de vector store
python tests/vectorstore/test_vectorstore.py

# Resultado esperado:
# Total de documentos indexados: 102
# Búsquedas retornan contenido relevante
```

---

## ¿Qué es un embedding?

Un **embedding** es una representación numérica (vector) de texto que captura el **significado semántico**.

### Ejemplo visual:

```
Texto original: "Horario de atención"
        ↓
┌─────────────────────────────────────┐
│ Embedding (vector de 1536 dims):   │
│ [0.123, -0.456, 0.789, ..., 0.012] │
└─────────────────────────────────────┘

Textos SIMILARES tienen vectores CERCANOS:
──────────────────────────────────────────
"Horario"        → [0.12, -0.45, ...]
"Jornada"        → [0.11, -0.44, ...]  ← Similares
"Horario laboral" → [0.13, -0.46, ...]  ← Similares

Textos DIFERENTES tienen vectores LEJANOS:
──────────────────────────────────────────
"Horario"        → [0.12, -0.45, ...]
"Receta médica" → [-0.78, 0.91, ...]  ← Lejano
```

### ¿Cómo funciona la búsqueda por similitud?

```
Pregunta: "¿Cuándo abren?"

Embedding(pregunta) = [0.15, -0.42, 0.88, ...]

              ↓ Similitud coseno

ChromaDB:
  "Lunes a viernes 8am-6pm" → [0.14, -0.41, 0.89, ...] → Similitud: 0.98 ✅
  "Requisitos de matrícula"    → [-0.65, 0.72, 0.11, ...] → Similitud: 0.23 ❌
```

### Tipos de embeddings usados:

| Embedding                                 | Dimensiones | Costo    | Calidad    |
| ----------------------------------------- | ----------- | -------- | ---------- |
| **OpenAI (text-embedding-3-small)** | 1536        | $0.02/1M | Alta       |
| Sentence Transformers                     | 384/768     | Gratis   | Media-Alta |

---

## Arquitectura del Sistema RAG

```
┌────────────────────────────────────────────────────────────────────────────┐
│                     ARQUITECTURA RAG — ENFÓCATE MÁS                       │
└────────────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────────────────────┐
                    │         DATA PIPELINE               │
                    │  (Ingesta documentos)               │
                    │                                     │
                    │  data/documents/                   │
                    │  ├── horarios.docx                 │
                    │  ├── matricula.pdf                 │
                    │  └── FAQ_60_preguntas.pdf         │
                    │          │                          │
                    │          ↓                          │
                    │  ┌───────────────────┐              │
                    │  │ ingest_documents  │              │
                    │  │ .py               │              │
                    │  └─────────┬─────────┘              │
                    │            │                          │
                    │            ↓                          │
                    │  ┌───────────────────┐              │
                    │  │ RecursiveCharacter │              │
                    │  │ TextSplitter       │              │
                    │  │ (500 tokens)       │              │
                    │  └─────────┬─────────┘              │
                    │            │                          │
                    │            ↓                          │
                    │  ┌───────────────────┐              │
                    │  │ OpenAI Embeddings  │              │
                    │  │ (1536 dims)       │              │
                    │  └─────────┬─────────┘              │
                    │            │                          │
                    │            ↓                          │
                    │  ┌───────────────────┐              │
                    │  │     ChromaDB       │              │
                    │  │  data/embeddings/  │              │
                    │  └───────────────────┘              │
                    └─────────────────────────────────────┘

                              │
                              │ 102 chunks
                              ▼

┌────────────────────────────────────────────────────────────────────────────┐
│                      QUERY PIPELINE (Online)                               │
│                                                                         │
│  ┌──────────┐      ┌──────────────┐      ┌─────────────────┐        │
│  │ Usuario: │      │ Embedding de │      │ Búsqueda en     │        │
│  │ "¿Cuánto  │ ──→ │ la pregunta   │ ──→ │ ChromaDB        │        │
│  │ debo?"    │      │ (1536 dims)  │      │ (Top-K=3)       │        │
│  └──────────┘      └──────────────┘      └────────┬────────┘        │
│                                                       │                 │
│                                                       ↓                 │
│                              ┌──────────────────────────────────┐       │
│                              │ Prompt Aumentado:                │       │
│                              │                                  │       │
│                              │ Contexto:                       │       │
│                              │ "Pensión: $50.000pagado..."     │       │
│                              │ "Clases: $120.000pagado..."     │       │
│                              │                                  │       │
│                              │ Pregunta:                       │       │
│                              │ "¿Cuánto debo?"                  │       │
│                              └──────────────┬───────────────────┘       │
│                                             │                        │
│                                             ↓                        │
│                              ┌──────────────────────────────────┐       │
│                              │       GPT-4o-mini                │       │
│                              │  (Genera respuesta)              │       │
│                              └──────────────┬───────────────────┘       │
│                                             │                        │
│                                             ↓                        │
│                              ┌──────────────────────────────────┐       │
│                              │ Respuesta:                       │       │
│                              │ "💰Tienes pendiente: $45.000"    │       │
│                              └──────────────────────────────────┘       │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## GPT-4o-mini - Modelo utilizado

**GPT-4o-mini** es un modelo de lenguaje de OpenAI, una versión "mini" (más económica y rápida) de GPT-4o.

El modelo no se entrena con los datos del sistema. En su lugar, se utiliza RAG para proporcionar contexto dinámico a un modelo previamente entrenado.

### Especificaciones técnicas:

| Característica                | Valor                                  |
| ------------------------------ | -------------------------------------- |
| **Fabricante**           | OpenAI                                 |
| **Tipo**                 | Transformer Decoder (solo generación) |
| **Parámetros**          | ~8B (8 mil millones)                   |
| **Contexto**             | 128K tokens                            |
| **Costo entrada**        | $0.15 / 1M tokens                      |
| **Costo salida**         | $0.60 / 1M tokens                      |
| **Multilingüe**         | Sí (incluye español)                 |
| **Fecha de lanzamiento** | Julio 2024                             |

## Arquitectura del Transformer (GPT-4o-mini)

```
┌─────────────────────────────────────────────────────────────────┐
│                  ARQUITECTURA TRANSFORMER DECODER                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    ENTRADA (Tokenización)                        │
│  "¿Cuánto debo?"                                               │
│       ↓                                                         │
│  Tokens: [?, 260, 1247, 892, 30]                              │
└─────────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    POSITIONAL ENCODING                            │
│  Los tokens reciben información de posición                       │
│  Token[1] + Posición[1], Token[2] + Posición[2], ...           │
└─────────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                  MÓDULOS TRANSFORMER (12 capas)                   │
│                                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐           │
│  │  Attention  │→ │  Feed       │→ │  Attention  │→ ...       │
│  │  Multihead   │  │  Forward    │  │  Multihead   │           │
│  │  (H=12)     │  │  (2048)     │  │  (H=12)     │           │
│  └─────────────┘  └─────────────┘  └─────────────┘           │
│                                                                 │
│  Attention: ¿Qué token debe prestar atención a cuáles?            │
│  Feed Forward: Transformación no lineal                          │
└─────────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                       LINEAR + SOFTMAX                           │
│  Convierte vectores en probabilidades por token                  │
│                                                                 │
│  "Tienes" → 0.45, "Debes" → 0.30, "Pagar" → 0.15, ...       │
└─────────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SALIDA (Detokenización)                       │
│  Token más probable seleccionado                                │
│       ↓                                                         │
│  "💰 Saldo pendiente: $45.000"                                │
└─────────────────────────────────────────────────────────────────┘
```

### Componentes explicados:

1. **Embedding Layer:** Convierte palabras a vectores numéricos
2. **Positional Encoding:** Indica la posición de cada token
3. **Multi-Head Attention:** Múltiples "cabezas" que buscan diferentes patrones
4. **Feed Forward:** Red neuronal que procesa cada posición independientemente
5. **Linear + Softmax:** Convierte a probabilidades para generar el siguiente token

---

## Métricas del RAG

### Métricas de Clasificación de Intentos

| Métrica            | Fórmula                | Interpretación                                       |
| ------------------- | ----------------------- | ----------------------------------------------------- |
| **Accuracy**  | (VP + VN) / Total       | Proporción de predicciones correctas                 |
| **Precision** | VP / (VP + FP)          | De las predicciones positivas, cuántas son correctas |
| **Recall**    | VP / (VP + FN)          | De los casos reales positivos, cuántos se detectaron |
| **F1-Score**  | 2 × (P × R) / (P + R) | Balance entre Precision y Recall                      |

### Ejemplo con nuestro sistema:

```
Dataset de prueba: 13 casos

Casos:
1. FAQ → FAQ ✅
2. AUTH → AUTH ✅
3. PAGOS → PAGOS ✅
4. FAQ → FAQ ✅
...

Resultados:
- Verdaderos Positivos (VP): 11
- Falsos Positivos (FP): 1
- Falsos Negativos (FN): 1
- Verdaderos Negativos (VN): 0

Metrics:
- Accuracy = 11/13 = 0.846
- Precision = 11/12 = 0.917
- Recall = 11/12 = 0.917
- F1 = 2 × 0.917 × 0.917 / (0.917 + 0.917) = 0.917
```

### Métricas específicas de RAG

| Métrica                             | Descripción                                           | Herramienta |
| ------------------------------------ | ------------------------------------------------------ | ----------- |
| **Hit Rate**                   | % de queries con al menos 1 chunk relevante recuperado | RAGAS       |
| **MRR (Mean Reciprocal Rank)** | Posición promedio del primer chunk relevante          | RAGAS       |
| **Faithfulness**               | ¿La respuesta se basa en el contexto recuperado?      | RAGAS       |
| **Answer Relevance**           | ¿Qué tan relevante es la respuesta a la pregunta?    | RAGAS       |

---

## Validación del RAG

### ¿Cómo confirmo que el RAG está bien?

#### 1. Test del Vector Store

```bash
python tests/vectorstore/test_vectorstore.py
```

**Resultado esperado:**

```
Total de documentos indexados: 102
🔍 Query: 'horario de atención'
  1. ¿Cuáles son los horarios de atención?
     Lunes a viernes de 8:00 AM a 6:00 PM...
```

#### 2. Verificación de chunks

```bash
# Verificar que ChromaDB tiene datos
ls -la data/embeddings/
# chroma.sqlite3 debe existir (~1MB)
```

#### 3. Benchmark completo

```bash
python experiments/benchmark_rag.py
```

#### 4. Criterios de calidad

| Criterio              | Indicador                | Estado            |
| --------------------- | ------------------------ | ----------------- |
| Documentos indexados  | > 0                      | ✅ 102 chunks     |
| Búsquedas relevantes | Top-K contiene respuesta | ✅ Verificado     |
| Latencia              | < 2 segundos             | ✅ 0.69s promedio |
| F1-Score              | > 0.6                    | ✅ 0.69           |

### ¿Cómo sé si los datos están bien?

1. **Cantidad:** 102 chunks de 11 documentos
2. **Calidad:** Las búsquedas retornan contenido relacionado
3. **Relevancia:** El contexto recuperado es útil para la pregunta
4. **Completitud:** Todos los temas institucionales están cubiertos

### ¿Por qué 102 chunks?

El número de chunks no es igual al número de documentos. Se debe al proceso de chunking:

| Documento       | Tamaño       | Chunks generados     |
| --------------- | ------------- | -------------------- |
| 10 DOCX         | ~9KB cada uno | ~40 chunks           |
| 1 PDF (60 FAQs) | ~7KB          | ~62 chunks           |
| **Total** |               | **102 chunks** |

**¿Cómo funciona?**

- Cada documento se divide en fragmentos de ~500 tokens (chunks)
- Se usa `RecursiveCharacterTextSplitter` que respeta párrafos y oraciones
- Los chunks tienen un overlap de 50 tokens para no perder contexto
- Cada chunk se convierte en un vector (embedding) y se guarda en ChromaDB

---

## Benchmark de Modelos

### Modelos comparados

| Modelo        | Embeddings     | Chunk | F1-Score | Latencia | Costo/1K        |
| ------------- | -------------- | ----- | -------- | -------- | --------------- |
| GPT-4o        | OpenAI         | 500   | 0.9316   | 1.74s    | $2.50           |
| GPT-4o-mini   | OpenAI         | 500   | 0.6795   | 0.69s    | **$0.15** |
| GPT-3.5-turbo | OpenAI         | 500   | 1.0000   | 1.00s    | $0.50           |
| Llama3-local  | SentenceTransf | 500   | 0.0410   | 2.01s    | $0.00           |

### Justificación del modelo elegido

**GPT-4o-mini fue elegido porque:**

1. **Costo mínimo:** $0.15/1K vs $2.50 de GPT-4o = **16x más barato**
2. **Latencia óptima:** 0.69s = respuesta fluida en WhatsApp
3. **Soporte español:** OpenAI Embeddings optimizados para multilingüe
4. **Volumen adecuado:** 3,000 familias × conversaciones = ~$50-100/mes---

## Estructura del Proyecto

```
enfocate-mas-chatbot/
│
├── src/                          # Código fuente
│   ├── graph.py                  # StateGraph LangGraph (7 nodos)
│   ├── flows/
│   │   └── conversational_blueprint.py
│   ├── integrations/
│   │   └── gateway.py           # FastAPI + Twilio
│   ├── memory/
│   │   └── state.py             # ChatState (TypedDict)
│   ├── nodes/                    # Nodos del grafo
│   │   ├── auth.py              # Login, bcrypt
│   │   ├── classifier.py        # Clasificación de intents
│   │   ├── faq.py              # RAG
│   │   ├── pagos.py            # BD consultas
│   │   ├── logger.py           # JSONL logs
│   │   └── response_builder.py
│   └── utils/
│       ├── ingest_documents.py  # Pipeline RAG
│       └── generate_synthetic_data.py
│
├── data/
│   ├── csv/
│   │   └── datos_estudiantes.csv  # 3,500 registros
│   ├── documents/                # PDF/DOCX fuente
│   └── embeddings/               # ChromaDB
│       └── chroma.sqlite3
│
├── experiments/                 # Benchmark
│   ├── benchmark_rag.py
│   └── results/
│
├── tests/                       # Suite de pruebas
│   ├── unit/
│   ├── integration/
│   ├── regression/
│   └── load/
│
├── docs/
│   ├── README.md
│   └── arquitectura.md
│
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

---

## Parte 1: Comprensión del Modelo

### 1. Cómo funciona el modelo de lenguaje

El chatbot usa **LangGraph** para orquestar el flujo conversacional:

```
┌────────────────────────────────────────────┐
│          LANGGRAPH STATE MACHINE           │
│                                           │
│  START → intent_classifier                │
│            │                              │
│            ├─→ faq_node (RAG)             │
│            ├─→ auth_node (login)          │
│            ├─→ pagos_node (BD)            │
│            └─→ soporte_node              │
│                      │                   │
│                      ↓                   │
│            response_builder               │
│                      │                   │
│                      ↓                   │
│                 logger_node               │
│                      │                   │
│                      ↓                   │
│                    END                    │
└────────────────────────────────────────────┘
```

### 2. Modelo usado: GPT-4o-mini + RAG

**Arquitectura completa:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    SISTEMA COMPLETO                              │
│                                                                 │
│  USUARIO ──→ FastAPI Gateway ──→ LangGraph                    │
│                (Twilio/Web)      │                              │
│                                  │                              │
│                                  ▼                              │
│                     ┌─────────────────────┐                     │
│                     │ INTENT CLASSIFIER   │                     │
│                     │ (GPT-4o-mini)     │                     │
│                     │ Clasifica: FAQ,    │                     │
│                     │ AUTH, PAGOS, SOPORTE│                     │
│                     └──────────┬──────────┘                     │
│                                │                                │
│         ┌──────────────────────┼──────────────────────┐        │
│         ▼                      ▼                      ▼        │
│  ┌────────────┐        ┌────────────┐        ┌────────────┐  │
│  │ FAQ (RAG)  │        │ AUTH       │        │ PAGOS      │  │
│  │            │        │            │        │            │  │
│  │ 1.Query   │        │ Bcrypt     │        │ CSV lookup │  │
│  │ 2.Embed  │        │ Login      │        │            │  │
│  │ 3.Search │        │ Recovery   │        │            │  │
│  │ 4.ChromaDB│       │            │        │            │  │
│  │ 5.LLM    │        │            │        │            │  │
│  └─────┬─────┘        └─────┬──────┘        └─────┬──────┘  │
│        │                    │                      │           │
│        └────────────────────┼────────────────────┘           │
│                             ▼                                   │
│                    ┌─────────────────┐                         │
│                    │ RESPONSE BUILDER│                         │
│                    │ (Formatea para  │                         │
│                    │  WhatsApp/Web)  │                         │
│                    └────────┬─────────┘                         │
│                             │                                   │
│                             ▼                                   │
│                    ┌─────────────────┐                         │
│                    │    LOGGER        │                         │
│                    │   (JSONL)       │                         │
│                    └─────────────────┘                         │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Cómo funciona cada parte del RAG

| Componente                | Función            | Tecnología                    |
| ------------------------- | ------------------- | ------------------------------ |
| **Document Loader** | Carga PDFs/DOCX     | PyPDFLoader, Docx2txtLoader    |
| **Text Splitter**   | Divide en chunks    | RecursiveCharacterTextSplitter |
| **Embedding Model** | Vectoriza texto     | OpenAI (1536 dims)             |
| **Vector Store**    | Almacena vectores   | ChromaDB                       |
| **Retriever**       | Busca por similitud | Similitud coseno               |
| **Generator**       | Genera respuesta    | GPT-4o-mini                    |

---

## Parte 2: Entrenamiento y Personalización

### 1. ¿Cómo se personalizó el modelo?

**No se entrenó desde cero.** Se usó **fine-tuning de prompts**:

```python
# Prompt del clasificador de intents
CLASSIFIER_SYSTEM_PROMPT = """
Eres un clasificador de intenciones para el chatbot de la institución
educativa Enfócate Más. Analiza el mensaje del usuario y responde
ÚNICAMENTE con una de estas palabras (sin puntuación, sin explicación):

  faq        → preguntas sobre la institución
  auth       → inicio de sesión
  pagos      → consultas sobre pagos
  matricula  → inscripciones
  soporte    → quejas o escalación
"""
```

### 2. Comparación de modelos (Benchmark)

| Modelo                    | F1                 | Latencia            | Costo               |
| ------------------------- | ------------------ | ------------------- | ------------------- |
| GPT-4o                    | 0.93               | 1.74s               | $2.50               |
| ***GPT-4o-mini*** | ***0.68*** | ***0.69s*** | ***$0.15*** |
| GPT-3.5-turbo             | 1.00               | 1.00s               | $0.50               |

---

## Parte 3: Métricas y Resultados

### 1. Métricas de calidad

| Métrica               | Valor | Interpretación                                    |
| ---------------------- | ----- | -------------------------------------------------- |
| **Accuracy**     | 84.6% | 11/13 predicciones correctas                       |
| **Precision**    | 91.7% | De las predicciones positivas, 91.7% son correctas |
| **Recall**       | 91.7% | Se detecta 91.7% de los intents reales             |
| **F1-Score**     | 0.917 | Balance óptimo Precision-Recall                   |
| **Latencia P95** | 0.95s | 95% de respuestas en menos de 1 segundo            |

### 2. Resultados con métricas

```
RESULTADOS BENCHMARK — GPT-4o-mini
══════════════════════════════════
Precision:     0.7564 (75.6%)
Recall:        0.6923 (69.2%)
F1-Score:     0.6795 (67.9%)
Latencia Avg:  0.694s
Latencia P95:  0.946s
Costo:         $0.15/1K tokens
```

### 3. Comparación visual

```
F1-Score por modelo:
═══════════════════════════════════════

GPT-3.5-turbo ████████████████████████████ 1.00
GPT-4o        ████████████████████▌          0.93
GPT-4o-mini  █████████████▌                 0.68
Llama3        ▌                               0.04

Costo/1K tokens:
═══════════════════════════════════════

GPT-4o        ████████████████████████████ $2.50
GPT-3.5-turbo ███▌                          $0.50
GPT-4o-mini   █▌                            $0.15
Llama3        ▌                             $0.00
```

---

---

## Conclusión

El sistema demuestra cómo integrar técnicas modernas de IA (RAG + LLMs) en un entorno real, logrando automatizar procesos administrativos con eficiencia, escalabilidad y bajo costo.
