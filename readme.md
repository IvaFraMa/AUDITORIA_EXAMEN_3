# INFORME FINAL DE AUDITORÍA DE SISTEMAS

## CARÁTULA

**Entidad Auditada:** CORPORATE EPIS PILOT  
**Ubicación:** Tacna, Tacna, Tacna, Perú   
**Equipo Auditor:** Ivan Francisco Málaga Espinoza  
**Fecha del informe:** 19/11/2025  


## ÍNDICE

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)  
2. [Antecedentes](#2-antecedentes)  
3. [Objetivos de la Auditoría](#3-objetivos-de-la-auditoría)  
4. [Alcance de la Auditoría](#4-alcance-de-la-auditoría)  
5. [Normativa y Criterios de Evaluación](#5-normativa-y-criterios-de-evaluación)  
6. [Metodología y Enfoque](#6-metodología-y-enfoque)  
7. [Hallazgos y Observaciones](#7-hallazgos-y-observaciones)  
8. [Análisis de Riesgos](#8-análisis-de-riesgos)  
9. [Recomendaciones](#9-recomendaciones)  
10. [Conclusiones](#10-conclusiones)  
11. [Plan de Acción y Seguimiento](#11-plan-de-acción-y-seguimiento)  
12. [Anexos](#12-anexos)  



## 1. RESUMEN EJECUTIVO

Este apartado se desarrolla al final de la auditoría realizada y es una descripción breve y concisa del propósito de la auditoría, principales hallazgos, conclusiones y recomendaciones más relevantes.



## 2. ANTECEDENTES

El sistema auditado es CORPORATE EPIS PILOT, un Asistente de IA conversacional diseñado para entornos empresariales. Su propósito es optimizar la Mesa de Ayuda, utilizando una arquitectura RAG (Retrieval-Augmented Generation) basada en documentos privados para responder dudas.

El sistema incorpora un Router de Intenciones para clasificar la solicitud del usuario (pregunta general, reporte de problema, despedida). Una característica clave es el Flujo de Conversación Guiado y el bucle de feedback que intenta resolver el problema con la base de conocimiento antes de proceder a la creación de un ticket.

La pila tecnológica es completamente local y Open-Source, utilizando Ollama (modelo smollm:360m para la auditoría). El despliegue está listo para producción, con "dockerización" completa y manifiestos de Kubernetes. La funcionalidad crítica a validar es el registro de tickets en la base de datos (SQLite) mediante la acción ACTION_CREATE_TICKET.


## 3. OBJETIVOS DE LA AUDITORÍA

Objetivo General: Evaluar el diseño, la implementación y la operatividad del sistema "CORPORATE EPIS PILOT" para asegurar su eficiencia funcional, la correcta gestión del ciclo de vida del ticket y el cumplimiento de las buenas prácticas de despliegue con contenedores.

Objetivos Específicos:

- Verificar la Integridad y Disponibilidad del servicio al 100% (operatividad completa con el modelo smollm:360m).

- Evaluar el Cumplimiento Funcional de los requisitos clave: RAG, Router de Intenciones, Flujo de Conversación Guiado y la acción de Creación de Tickets.

- Evaluar la Integridad de Datos en el proceso de registro de tickets, verificando que los datos se persistan correctamente en la base de datos SQLite.

- Revisar la Gestión de Cambios y Configuración mediante el análisis de la infraestructura de contenedores (Docker, docker-compose.yml) y la preparación para Kubernetes.

## 4. ALCANCE DE LA AUDITORÍA

- Ámbitos evaluados (tecnológico, organizacional, normativo, etc.)
- Sistemas y procesos incluidos
- Unidades o áreas auditadas
- Periodo auditado



## 5. NORMATIVA Y CRITERIOS DE EVALUACIÓN

Lista de normas, marcos de referencia o políticas aplicadas como base para la auditoría. Ejemplos:

- COBIT 2019  
- ISO/IEC 27001:2022  
- Ley de Protección de Datos Personales [local]  
- Políticas internas de TI de la entidad


## 6. METODOLOGÍA Y ENFOQUE

Descripción del enfoque utilizado (basado en riesgos, cumplimiento, mixto) y métodos aplicados:

- Entrevistas con usuarios y responsables de TI  
- Inspección de documentos y registros  
- Pruebas técnicas (análisis de logs, escaneo de vulnerabilidades)  
- Revisión de configuraciones  
- Aplicación de listas de verificación


## 7. HALLAZGOS Y OBSERVACIONES

Presentación detallada de los hallazgos, estructurados por áreas evaluadas. Cada hallazgo debe incluir:

- Descripción del hallazgo  
- Evidencia objetiva  
- Grado de criticidad (alto, medio, bajo)  
- Criterio vulnerado  
- Causa y efecto


## 8. ANÁLISIS DE RIESGOS

Evaluación del impacto y probabilidad de los riesgos identificados, asociados a los hallazgos encontrados.

| Hallazgo | Riesgo asociado | Impacto | Probabilidad | Nivel de Riesgo |
|----------|-----------------|---------|--------------|-----------------|
| [N°]     | [Descripción]   | Alto/Medio/Bajo | Alta/Media/Baja | Alto/Medio/Bajo |


## 9. RECOMENDACIONES
¿Qué debe hacerse al respecto para mejorar, corregir o mitigar los riesgos?. Propuestas técnicas y organizativas para mitigar los riesgos y subsanar los hallazgos. Cada recomendación debe estar vinculada al hallazgo correspondiente.


## 10. CONCLUSIONES
¿Qué se ha encontrado? ¿Cuál es el estado general del sistema auditado?. Síntesis evaluativa sobre el estado de control y gestión de los sistemas de información auditados. Indicar si los controles existentes son adecuados, eficaces y cumplen con la normativa aplicable.


## 11. PLAN DE ACCIÓN Y SEGUIMIENTO

Propuesta de plan de acción acordado con la entidad auditada:

| Hallazgo | Recomendación | Responsable | Fecha Comprometida |
|----------|----------------|-------------|---------------------|
| [N°]     | [Texto]         | [Área o persona] | [dd/mm/aaaa]     |



## 12. ANEXOS

Incluir documentos de respaldo como:

- Cuestionarios aplicados  
- Capturas de pantalla  
- Registros de logs  
- Políticas internas revisadas  
- Cualquier otro elemento que sustente los hallazgos



# Corporate EPIS Pilot

Asistente de IA conversacional para entornos empresariales, creado para responder dudas de los usuarios con base en una fuente de conocimiento interna y guiar al usuario a través de un flujo de solución de problemas antes de crear tickets de soporte técnico.

---

## Características Principales

- **Arquitectura RAG (Retrieval-Augmented Generation):** El bot basa su conocimiento en un conjunto de documentos privados (PDFs, TXTs) para garantizar respuestas precisas y reducir alucinaciones.
- **Router de Intenciones:** Un LLM clasifica la intención del usuario (`pregunta general`, `reporte de problema`, `despedida`) para dirigir la conversación de forma inteligente.
- **Flujo de Conversación Guiado:** En lugar de crear un ticket directamente, el bot primero ofrece una solución de la base de conocimiento. Luego, pregunta explícitamente al usuario si el problema se ha solucionado, implementando un **bucle de feedback** efectivo.
- **Creación de Tickets por Acción:** Si la solución no es suficiente, el frontend ofrece al usuario la opción de crear un ticket. Esta decisión se comunica al backend mediante un mensaje de acción especial (`ACTION_CREATE_TICKET`), demostrando un patrón de diseño robusto para agentes de IA.
- **Pila Tecnológica Local y Open-Source:** El sistema funciona 100% localmente usando Ollama con Llama 3.1 y modelos de embeddings de alto rendimiento, sin depender de APIs de pago.
- **Listo para Despliegue (Docker y Kubernetes):** El proyecto está completamente "dockerizado" y cuenta con manifiestos de Kubernetes para su orquestación, demostrando un flujo de trabajo listo para producción.
- **CI/CD Automatizado:** Un workflow de GitHub Actions se encarga de construir y publicar automáticamente las imágenes de Docker en Docker Hub cada vez que se actualiza el código.

---

## Arquitectura del Sistema

La arquitectura consiste en un frontend que gestiona el estado de la conversación y un backend stateless que responde a cada pregunta a través de un único endpoint. La lógica de decisión reside en el router de LangChain.

```mermaid
graph TD
    A[Usuario] --> B{Frontend React MUI};
    B --> C{Ingress Kubernetes};
    C -- ruta / --> B;
    C -- ruta /api/ask --> D{Backend FastAPI};
    D --> E[Router LangChain];
    E -- Intencion: pregunta_general --> F[RAG Chain];
    E -- Intencion: reporte_de_problema --> F;
    E -- Intencion: despedida --> G[Respuesta Directa];
    F --> H[(Vector Store - ChromaDB)];
    D -- ACTION_CREATE_TICKET --> I[Funcion de Tickets];
    I --> J[(DB - SQLite)];
    H --> K[Documentos PDF TXT];
``` 

## Stack Tecnológico

| Área | Tecnologías |
|------|--------------|
| **Backend** | Python, FastAPI, LangChain, Ollama (Llama 3.1), Uvicorn |
| **IA & NLP** | RAG, Hugging Face Embeddings (`multilingual-e5-large`), ChromaDB |
| **Frontend** | React, TypeScript, Material-UI (MUI), Vite |
| **Base de Datos** | SQLite |
| **DevOps** | Docker, Docker Compose, Kubernetes, NGINX Ingress, GitHub Actions |

Al acceder a la interfaz http://localhost:5173 debe interactuar hasta  Registra el Ticket en la Base de Datos, el cual debe ser vericable.

Nota. Para este examen deberán usar smollm:360m en lugar de Llama 3.1