# Apps Profesionales con LLMs, IA Generativa y Agentes (LangChain & LangGraph)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-LangChain%20%2F%20LangGraph-red)](https://github.com/langchain-ai/langgraph)

Este repositorio contiene el desarrollo y la implementación de aplicaciones de Inteligencia Artificial de nivel empresarial utilizando **Python**, **LangChain** y **LangGraph**. El objetivo principal es diseñar, orquestar y desplegar agentes autónomos y sistemas multi-agente capaces de resolver flujos de trabajo corporativos complejos.

---

## 🚀 Objetivos del Proyecto

*   **Agentes de IA Profesionales desde Cero:** Automatización de procesos empresariales complejos mediante lógica de agentes autónomos.
*   **Sistemas Multi-Agente Coordinados:** Arquitecturas avanzadas donde agentes especializados colaboran entre sí para resolver problemas multidisciplinarios.
*   **Workflows Inteligentes con LangGraph:** Implementación de gráficos de flujo cíclicos que incluyen escalado humano (*human-in-the-loop*), checkpoints persistentes, pausas/reanudación y control de estado avanzado.
*   **RAG Avanzado (Retrieval-Augmented Generation):** Integración experta de documentos PDF, bases de datos relacionales y fuentes externas para auditoría y consulta de información contextualizada.

---

## 🛠️ Características Principales & Arquitectura

### 🧠 Memoria Inteligente y Multi-Herramienta
*   **Memoria de Conversación Persistente:** Chatbots capaces de mantener el contexto a través de múltiples sesiones y aprender de interacciones pasadas.
*   **Agentes Multi-Herramienta:** Capacidad de decisión autónoma para ejecutar búsquedas en la web (Tavily), procesar documentos locales y consumir APIs externas de manera dinámica.

### 🔀 Integración Ecosistema Multi-LLM
Orquestación cohesiva en un único sistema utilizando:
*   OpenAI (GPT-4o/GPT-3.5)
*   Google Gemini
*   Tavily Search API
*   Herramientas personalizadas (*Custom Tools*) escritas nativamente en Python.

### 🗄️ Bases de Datos Vectoriales e Ingesta
*   Implementación de **ChromaDB** y **FAISS**.
*   Estrategias de **recuperación híbrida** (*Hybrid Search*) y re-ranking para búsquedas semánticas de ultra-precisión.

### 📐 Prompt Engineering Avanzado
*   Diseño de plantillas dinámicas (*Prompt Templates*) y técnicas de *Few-Shot Learning*.
*   Asignación estricta de roles y estructuración / validación de respuestas de los LLMs utilizando **Pydantic**.

---

## 💼 Casos de Uso Empresariales Incluidos

El repositorio incluye implementaciones completas de extremo a extremo para entornos de producción real:
1.  **Helpdesks Inteligentes:** Soporte técnico automatizado con escalado dinámico a agentes humanos.
2.  **Asistentes Legales:** Análisis, extracción y validación de cláusulas en documentos y contratos complejos.
3.  **Procesadores de Reuniones:** Transcripción, resumen ejecutivo, extracción de puntos clave y asignación de tareas automatizada.
4.  **Evaluadores Automáticos de Candidatos:** Sistemas de cribado curricular basados en embeddings y alineación de perfiles técnicos.

---

## 🛠️ Instalación y Configuración

### Prerrequisitos
*   Python 3.10 o superior
*   Cuenta y API Keys de los proveedores correspondientes (OpenAI, Anthropic, Google, Tavily).

#hatch13 #PoetryInCode....
