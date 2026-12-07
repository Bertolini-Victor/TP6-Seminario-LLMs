# Oportunidades de Mejora Identificadas (TP6 – Evaluación con DeepEval)

Este documento recopila las oportunidades de mejora detectadas tras aplicar las tres métricas de **DeepEval** (`GEval`, `FaithfulnessMetric` y `AnswerRelevancyMetric`) sobre el pipeline RAG con **LangChain** desarrollado en el TP5 (`procesar_mensaje_con_rag` en [`TP6_Resolucion.ipynb`](./TP6_Resolucion.ipynb)).

---

## 1. Resumen de Hallazgos Empíricos (DeepEval sobre TP5)

Al ejecutar la suite de **8 `LLMTestCase`** (`TC_01` a `TC_08`) sobre `procesar_mensaje_con_rag`:

| Métrica DeepEval | Score Promedio | Pass Rate (`>= 0.70`) | Caso Crítico Detectado |
| :--- | :---: | :---: | :--- |
| **`GEval` (Few-Shot)** | **0.9375** | **87.5%** (7/8) | `TC_08_DATOS_FALTANTES_FACTURA` (`0.500`, *Fail*) |
| **`FaithfulnessMetric`** | **1.0000** | **100.0%** (8/8) | Ninguno en el set actual; riesgo potencial en `TC_04` por ruido de chunks |
| **`AnswerRelevancyMetric`** | **1.0000** | **100.0%** (8/8) | Ninguno |

---

## 2. Oportunidades de Mejora Identificadas

### Oportunidad 1: Incorporar ejemplos *Few-Shot* en `Prompt 2.md` para manejo de datos faltantes (`TC_08`)
- **Evidencia detectada:** En `TC_08_DATOS_FALTANTES_FACTURA` (*"necesito una Nota de Crédito para corregir el CUIT de mi factura, pero no tengo a mano la fecha de emisión ni el PDF"*), el pipeline de TP5 obtuvo **`GEval = 0.500` (Fail)** y seleccionó `ACC_ESCALAR_HUMANO` en lugar de `ACC_SOLICITAR_DATOS`.
- **Causa raíz:** A diferencia de `Prompt 1.md` (que incluye 10 ejemplos *few-shot*), `Prompt 2.md` opera en modalidad *zero-shot*. Sin ejemplos explícitos de casos con información incompleta, el modelo tiende a derivar a un operador humano o a omitir la solicitud conjunta de **fecha de emisión, PDF de la factura original y constancia de CUIT**.
- **Mejora propuesta (a futuro):** Evolucionar `Prompt 2.md` agregando una sección de **3 a 5 ejemplos *few-shot*** curados que cubran: (a) arrepentimiento vencido vs. garantía vigente, (b) consulta fuera de corpus con escalamiento, y (c) solicitud de datos obligatorios faltantes (`ACC_SOLICITAR_DATOS`).

### Oportunidad 2: Filtrado de recuperación por umbral de similitud coseno (`score_threshold`) en `recuperar_fragmentos`
- **Evidencia detectada:** En `TC_04_FUERA_DE_CORPUS_VIP` (consulta sobre el programa inexistente *"Crypto-Millas VIP"*), `recuperar_fragmentos(..., k=3)` devolvió igualmente **3 fragmentos** del corpus (`Similitud_Max = 0.5229`), inyectando cláusulas no relacionadas dentro de `<contexto_politicas>`. De forma similar, en `TC_05_ARREPENTIMIENTO_EN_PLAZO`, la similitud máxima fue `0.3282` con un tercer chunk marginal.
- **Causa raíz:** `Chroma.similarity_search_with_score(..., k=3)` siempre retorna los $K$ vecinos más cercanos sin importar si pertenecen o no al dominio de la consulta.
- **Mejora propuesta (a futuro):** Incorporar un **umbral mínimo de similitud coseno** (por ejemplo `min_similitud = 0.35` o `search_type="similarity_score_threshold"` en el retriever de LangChain) para descartar fragmentos ruidosos y señalizar explícitamente ausencia de contexto relevante cuando ningún chunk supere el umbral.

### Oportunidad 3: Re-evaluación de `TC_05_ARREPENTIMIENTO_EN_PLAZO` y separación de chunks en Sección 4
- **Evidencia detectada:** En `TC_05_ARREPENTIMIENTO_EN_PLAZO` (*"recibí mis auriculares hace 5 días corridos... botón de arrepentimiento"*), el pipeline devolvió `ACC_ESCALAR_HUMANO` con `Similitud_Max = 0.3282`, evidenciando que la formulación coloquial del cliente ("auriculares", "no me convenció el sonido") tiene baja similitud semántica con el chunk de la Sección 4 (*Botón de Arrepentimiento*).
- **Causa raíz:** El vocabulario normativo de la Sección 4 es formal (*"revocar su aceptación"*), lo que reduce la similitud coseno frente a consultas cotidianas.
- **Mejora propuesta (a futuro):** Enriquecer los chunks o aplicar **Hybrid Search (BM25 + Embeddings)** / *Query Expansion* en LangChain (`MultiQueryRetriever` o sinónimos de dominio) para mejorar el *recall* de la Sección 4 ante lenguaje natural del cliente.

### Oportunidad 4: Ampliación del Juez `GEval` con LLM remoto y métricas de *Retrieval* (`ContextualPrecision` / `ContextualRecall`)
- **Observación:** Cuando el entorno se ejecuta sin `OPENAI_API_KEY`, el adaptador `LangChainJudgeLLM` utiliza un evaluador determinista local. Al configurar una API Key real, se habilita la evaluación semántica completa con `ChatOpenAI`, lo que permitiría además sumar `ContextualPrecisionMetric` y `ContextualRecallMetric` de DeepEval para auditar el *retriever* de ChromaDB de manera independiente al generador.
