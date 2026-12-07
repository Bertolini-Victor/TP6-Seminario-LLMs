# Sistema Backend de Triaje y Resolución Inteligente con RAG + LangChain + DeepEval (v6)

**Trabajo Práctico 6 – Seminario de LLMs: Evaluación Automatizada de Pipelines RAG con DeepEval**

---

## Descripción del Proyecto

Este proyecto constituye la **versión 6 (v6)** del motor de triaje y resolución inteligente de reclamos de E-Commerce. Conserva el pipeline RAG completo sobre **LangChain** del **TP5** (`Secciones 1 a 7`) y lo amplía en la **Sección 8** con un marco formal de evaluación automatizada utilizando **DeepEval**:

1. **Adaptador `LangChainJudgeLLM(DeepEvalBaseLLM)`**: integra el juez evaluador con `ChatOpenAI` (cuando hay `OPENAI_API_KEY` configurada en `.env`) o con un evaluador determinista local reproducible cuando se ejecuta offline.
2. **Tres métricas de DeepEval**:
   - **`GEval`** (obligatoria): métrica personalizada con rúbrica y calibración *few-shot* ([`Prompt_Evaluacion_GEval.md`](./Prompt_Evaluacion_GEval.md)) para evaluar fidelidad normativa, precisión en plazos y calidad de resolución.
   - **`FaithfulnessMetric`**: verifica que todas las afirmaciones de la respuesta estén respaldadas estrictamente por los fragmentos recuperados (`retrieval_context`).
   - **`AnswerRelevancyMetric`**: verifica que la respuesta responda de forma directa y pertinente a la consulta del cliente.
3. **Suite de 8 `LLMTestCase`**: cubre casos estándar, los 4 casos borde del negocio, *prompt injection* y consultas con datos faltantes (`TC_01` a `TC_08`).
4. **Oportunidades de Mejora Identificadas**: documentadas en el archivo aparte [`Oportunidades_de_Mejora.md`](./Oportunidades_de_Mejora.md) a partir del diagnóstico de DeepEval sobre el pipeline TP5 (`GEval = 0.9375`, *pass rate* 87.5%, con falla detectada en `TC_08_DATOS_FALTANTES_FACTURA`).

---

## Estructura del Repositorio

* `TP6_Resolucion.ipynb`: **Entregable principal**. Jupyter Notebook ejecutable con las 8 secciones (pipeline TP5 + evaluación DeepEval y gráficos).
* `Oportunidades_de_Mejora.md`: **Documento aparte de oportunidades de mejora** identificadas tras evaluar el código de TP5 con DeepEval.
* `Prompt_Evaluacion_GEval.md`: **Prompt de evaluación para `GEval`** con rúbrica y 3 ejemplos *few-shot* de calibración.
* `politicas_ecommerce_integral.md`: Corpus oficial de políticas de envíos, garantías, facturación/notas de crédito y botón de arrepentimiento.
* `Prompt 1.md`, `Prompt 2.md`, `Prompt 2_TP3.md`: Plantillas de prompts del pipeline RAG.
* `requirements.txt`: Dependencias reproducibles (`langchain*`, `chromadb`, `sentence-transformers`, `deepeval>=4.0.0`, etc.).
* `.env.example`: Plantilla de variables de entorno (`OPENAI_API_KEY`, `OPENAI_BASE_URL`, `MODEL_NAME`).

---

## Instrucciones de Ejecución

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=300 TP6_Resolucion.ipynb
```
