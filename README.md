# Juan Fernando Rojas

Applied machine learning, LLM systems and remote sensing. Dual degrees in Applied Mathematics & Computer Science and in Economics (Universidad del Rosario, 2026). Bogotá, Colombia.

I care most about measuring whether a model really works: leakage-safe evaluation, error analysis and diagnosis on real data.

## Public projects

| Project | What it does | What it shows |
|---|---|---|
| [forecasting-demanda-electrica](https://github.com/chamjf234/forecasting-demanda-electrica) · [demo](https://forecasting-demanda-electrica-vksx6ueygoucdhwzvoordf.streamlit.app/) | Forecasts hourly PJM electricity demand every day, unattended, with four models | Automation with GitHub Actions and leakage-safe backtesting. LightGBM: 4.5% sMAPE against 9.4% for the baseline |
| [m1p1-triage-soporte](https://github.com/chamjf234/m1p1-triage-soporte) | Classifies free-text support tickets with an LLM and returns validated JSON (course project) | Versioned prompts, evals on a holdout set and an adversarial set, guardrails, fallback between two providers, and cost and latency logged per call. Prompt v3 with Claude Haiku: 32 of 32 on the holdout |
| [llm-preference-judge](https://github.com/chamjf234/llm-preference-judge) | Predicts which of two LLM responses a person prefers | A well-designed baseline (log loss 1.045) beat DeBERTa-v3 fine-tunes, small and base (~1.07), and the repo explains why |
| [fashion-visual-recommender](https://github.com/chamjf234/fashion-visual-recommender) | Recommends similar garments from an image | EfficientNetB1 embeddings and approximate search with Annoy |

## Work that is not public

- **MapBiomas Fuego Colombia** (research assistant, Universidad del Rosario): statistical validation of the national burned-area map and feature selection for the next version.
- **Appointment system and WhatsApp agent for an integrative medicine clinic:** both in production. The LLM agent answers questions, checks availability and books through tool use (Next.js, Postgres, Claude API). Private because it handles health data.
- **Personal assistant on Telegram:** tool-using agent deployed on Oracle Cloud (Python, PydanticAI).

Happy to walk through them in a conversation. Part of my code is written with AI assistance (Claude Code).

## Contact

[LinkedIn](https://www.linkedin.com/in/juan-fernando-rojas-santiago-) · rojasjuanfernando11@gmail.com

<details>
<summary>Español</summary>

Machine learning aplicado, sistemas con LLM y teledetección. Doble titulación en Matemáticas Aplicadas y Ciencias de la Computación y en Economía (Universidad del Rosario, 2026). Bogotá, Colombia. Lo que más me interesa es medir si un modelo funciona de verdad: evaluación sin fugas de datos, análisis de errores y diagnóstico sobre datos reales.

**Proyectos públicos**

- [forecasting-demanda-electrica](https://github.com/chamjf234/forecasting-demanda-electrica) ([demo](https://forecasting-demanda-electrica-vksx6ueygoucdhwzvoordf.streamlit.app/)): pronostica cada día, sin intervención, la demanda eléctrica horaria de la región PJM, con backtest sin fugas. LightGBM llega a 4,5 % de sMAPE frente a 9,4 % del baseline.
- [m1p1-triage-soporte](https://github.com/chamjf234/m1p1-triage-soporte): clasifica tickets de soporte con un LLM y devuelve un JSON validado (proyecto de curso). Prompts versionados, evals con holdout y set adversarial, guardrails, respaldo entre dos proveedores, y costo y latencia registrados por llamada. El prompt v3 con Claude Haiku acierta 32 de 32 en el holdout.
- [llm-preference-judge](https://github.com/chamjf234/llm-preference-judge): predice cuál de dos respuestas de un LLM prefiere una persona. Un baseline bien diseñado (log loss 1,045) superó al fine-tuning de DeBERTa-v3, small y base (~1,07), y el repo explica por qué.
- [fashion-visual-recommender](https://github.com/chamjf234/fashion-visual-recommender): recomienda prendas parecidas a partir de una imagen, con embeddings de EfficientNetB1 y Annoy.

**Trabajo que no está público**

- **MapBiomas Fuego Colombia** (asistente de investigación, Universidad del Rosario): validación estadística del mapa nacional de áreas quemadas y selección de variables para la siguiente versión.
- **Agenda y agente de WhatsApp para una clínica de medicina integrativa:** ambos en producción. El agente con LLM responde dudas, consulta disponibilidad y agenda mediante tool use (Next.js, Postgres, Claude API). El código es privado porque maneja datos de salud.
- **Asistente personal en Telegram:** agente con herramientas desplegado en Oracle Cloud (Python, PydanticAI).

Puedo explicarlos en detalle en una conversación. Parte de mi código lo escribo con asistencia de IA (Claude Code).

</details>
