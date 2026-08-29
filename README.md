# 🤖 Agente Inteligente para la Elaboración de Informes Técnicos

## Proyecto Integrador M2

### Desarrollo de un Agente Inteligente con Memoria y Arquitectura Justificada

## 📌 Descripción

Este proyecto implementa una solución basada en Inteligencia Artificial
Generativa para automatizar la elaboración de informes técnicos
utilizando un **Agente ReAct** construido con `create_agent`,
herramientas personalizadas y memoria conversacional.

El agente interactúa con el usuario en lenguaje natural, recopila la
información necesaria, valida los datos, mantiene el contexto de la
conversación y genera automáticamente un informe técnico en formato
Excel.

## 🎯 Objetivo

Diseñar y desarrollar un agente inteligente capaz de asistir al usuario
durante la elaboración de documentación técnica mediante:

-   Agente ReAct utilizando `create_agent`
-   Herramientas personalizadas
-   Memoria conversacional
-   Generación automática de informes en Excel

## 💼 Problema de negocio

-   Elaboración manual de informes.
-   Errores de digitación.
-   Omisión de información.
-   Formatos inconsistentes.
-   Alto tiempo de elaboración.

## 🏗 Arquitectura

Usuario → Agente ReAct (`create_agent`) → Herramientas → Memoria →
Generación del informe Excel.

## 🧰 Tecnologías

-   Python
-   Google Colab
-   LangChain
-   LangGraph
-   OpenAI
-   Pandas
-   OpenPyXL

## 🛠 Herramientas

-   `leer_plantilla()`
-   `validar_datos()`
-   `calcular_avance()`
-   `generar_informe()`

## 💬 Memoria

Se utiliza `MemorySaver()` y `thread_id` para mantener el contexto
conversacional.

## 🔒 Controles

-   Validación de entradas.
-   Manejo de errores.
-   Confirmación antes de generar el archivo.
-   Restricción del dominio.
-   Mensajes de fallback.

## 🚀 Mejoras futuras

-   Integración con RAG.
-   Memoria persistente.
-   LangSmith.
-   Interfaz Web.
-   Integración con SharePoint.

## 👤 Autor

Mercedes Gonzales

Proyecto Integrador M2 IA Generativa
