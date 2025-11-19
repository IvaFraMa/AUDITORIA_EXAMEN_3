# INFORME FINAL DE AUDITORÍA DE SISTEMAS

## CARÁTULA

**Entidad Auditada:** CORPORATE EPIS PILOT  
**Ubicación:** Tacna, Tacna, Tacna, Perú   
**Equipo Auditor:** Ivan Francisco Málaga Espinoza  
**Fecha del informe:** 19/11/2025  
**Link git hub:** https://github.com/IvaFraMa/AUDITORIA_EXAMEN_3.git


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

Para la ejecucion correcta debe ejecutar el database_setup.py dentro del contenedor del backend ej: docker exec auditoriahelpdeskia-backend-1 python database_setup.py

## 1. RESUMEN EJECUTIVO

La auditoría de código y funcionamiento del sistema CORPORATE EPIS PILOT concluye que el sistema cumple satisfactoriamente con sus objetivos funcionales principales, incluyendo la arquitectura RAG, el enrutamiento de intenciones y la creación de tickets.

Se identificaron dos hallazgos principales de criticidad media a baja relacionados con la Gestión de Cambios y Configuración. El Hallazgo 02 (Desfase de Configuración del LLM) fue subsanado durante la auditoría. El Hallazgo 01 (Inicialización Manual de la DB) requiere atención para garantizar una implementación "lista para despliegue" sin intervención manual.

En general, el sistema opera con un nivel de control Adecuado para ser un piloto, aunque se necesitan mejoras en la automatización del despliegue para alcanzar un nivel de producción robusto.


## 2. ANTECEDENTES

El sistema auditado es CORPORATE EPIS PILOT, un Asistente de IA conversacional diseñado para entornos empresariales. Su propósito es optimizar la Mesa de Ayuda, utilizando una arquitectura RAG (Retrieval-Augmented Generation) basada en documentos privados para responder dudas.

La pila tecnológica es completamente local y Open-Source, utilizando Ollama (modelo smollm:360m para la auditoría). El despliegue está listo para producción, con "dockerización" completa y manifiestos de Kubernetes. La funcionalidad crítica a validar es el registro de tickets en la base de datos (SQLite) mediante la acción ACTION_CREATE_TICKET.


## 3. OBJETIVOS DE LA AUDITORÍA

Objetivo General: Evaluar el diseño, la implementación y la operatividad del sistema "CORPORATE EPIS PILOT" para asegurar su eficiencia funcional, la correcta gestión del ciclo de vida del ticket y el cumplimiento de las buenas prácticas de despliegue con contenedores.

Objetivos Específicos:

- Verificar la Integridad y Disponibilidad del servicio al 100% (operatividad completa con el modelo smollm:360m).

- Evaluar el Cumplimiento Funcional de los requisitos clave: RAG, Router de Intenciones, Flujo de Conversación Guiado y la acción de Creación de Tickets.

- Evaluar la Integridad de Datos en el proceso de registro de tickets, verificando que los datos se persistan correctamente en la base de datos SQLite.

 - Revisar la Gestión de Cambios y Configuración mediante el análisis de la infraestructura de contenedores (Docker, docker-compose.yml) y la preparación para Kubernetes.

## 4. ALCANCE DE LA AUDITORÍA

Ámbitos evaluados: Tecnológico, Funcional y de Despliegue (DevOps).

Sistemas y procesos incluidos:

- Código fuente del Backend (Python, FastAPI, LangChain).

 - Código fuente del Frontend (React, TypeScript).

- Archivos de Infraestructura (Dockerfile, docker-compose.yml, manifiestos de orquestación).

- Proceso funcional de Creación de Tickets por Acción y su registro en la DB.

- Proceso de Persistencia de la Base de Datos (tickets.db) en el entorno de contenedores.

Período auditado: El período cubre la revisión del código y la prueba de funcionamiento del sistema en el momento de la ejecución de la auditoría.

## 5. NORMATIVA Y CRITERIOS DE EVALUACIÓN

La auditoría se realiza en base a:

1.  Requisitos de Operación del Examen: El sistema debe funcionar al 100% con el modelo smollm:360m y la persistencia de datos debe ser verificable.

2. Criterios de Buenas Prácticas de Desarrollo de Agentes de IA: Evaluación del patrón de diseño robusto para agentes de IA (uso de ACTION_CREATE_TICKET).

3. Marcos de Referencia (Sugeridos):

    - COBIT 2019: Aplicable a los procesos de Gestión de Incidentes y Peticiones (AI08: Gestionar el conocimiento; DSS02: Gestionar los incidentes y peticiones de servicio).

    - Políticas internas de TI: Basadas en la promesa de "Listo para Despliegue" (Docker, Kubernetes) y "CI/CD Automatizado".


## 6. METODOLOGÍA Y ENFOQUE

Enfoque: Verificación Funcional y de Cumplimiento de Infraestructura (enfoque mixto basado en riesgos y cumplimiento).

Métodos aplicados:

- Revisión de Configuraciones: Análisis del docker-compose.yml para validar la correcta vinculación de volúmenes y variables de entorno.

- Pruebas Técnicas: Ejecución del sistema, prueba de conectividad (http://localhost:5173), y verificación de logs para confirmar el uso del modelo de IA correcto.

- Pruebas Funcionales (Caja Negra): Interacción con el chatbot para validar el enrutamiento de intenciones, la respuesta RAG y, críticamente, el flujo completo hasta la Creación del Ticket.

- Inspección de Registros (Evidencia): Acceso directo al archivo persistente tickets.db desde el host para confirmar la integridad y el registro de datos del ticket.


## 7. HALLAZGOS Y OBSERVACIONES

1. Inicialización Manual de la DB: La tabla tickets no se crea automáticamente al levantar el contenedor por primera vez, requiriendo una ejecución manual (docker exec ... python database_setup.py) para inicializar la estructura de datos. Nota: La persistencia de datos (registro de tickets) fue verificada después de la ejecución manual.
    - Objetivo relacionado: O.E. 3 (Integridad de Datos) y O.E. 4 (Gestión de Configuración)
    - Evidencia: Evidencia 1.png
    - Criterio vulnerado:Gestión de Cambios y Configuración
    - Causa y efecto: Causa: El entrypoint del contenedor no incluye la ejecución de database_setup.py antes de iniciar main.py. Efecto: La base de datos no está lista para registrar tickets hasta una intervención manual, afectando la disponibilidad del servicio.
2. Desfase en la Configuración del Modelo LLM: El código fuente (backend/main.py) estaba hardcodeado para usar el modelo llama3.1:8b, incumpliendo el requisito de usar smollm:360m. Nota: Este hallazgo fue subsanado durante la auditoría implementando la externalización de la configuración mediante variables de entorno.
    - Objetivo relacionado: O.E. 1 (Integridad y Disponibilidad) y O.E. 4 (Gestión de Configuración
    - Evidencia:
    - Criterio vulnerado:Gestión de Cambios y Configuración
    - Causa y efectoCausa: El modelo LLM no estaba externalizado a variables de entorno. Efecto: Falta de flexibilidad y dependencia de la reconstrucción del código para cambios de modelo.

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