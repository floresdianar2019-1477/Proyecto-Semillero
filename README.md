# Proyecto Final 

# Asistente Virtual Corporativo - Patito S.A.
Sistema Multi-Agente RAG (Retrieval-Augmented Generation) desarrollado con LangChain, FAISS y Google Gemini para la gestión automatizada de documentación interna en Patito S.A.

## Descripción
Sistema multiagente desarrollado con LangChain y Google Gemini para responder consultas sobre infraestructura, seguridad e incidentes de TI. Además, incorpora un agente multimodal para analizar imágenes.


## Arquitectura
El sistema divide el conocimiento corporativo en tres dominios independientes, cada uno respaldado por su propio índice vectorial **FAISS**:
1. **Infraestructura:** Gestión de equipos, software autorizado y Mesa de Servicio (`PatitoDesk`).
2. **Seguridad:** Políticas de contraseñas (12+ caracteres), autenticación MFA y manejo de credenciales.
3. **Incidentes:** Definición de fallas, SLA y prioridades de P1 a P4.

## Archivos
- Proyecto_Final.ipynb
- doc_incidentes.txt
- doc_seguridad.txt
- doc_infraestructura.txt
- error.png
- Readme.md
  
## Tecnologías Utilizadas
- Python / JupyterLab
- LangChain / LangChain Community
- FAISS (Facebook AI Similarity Search)
- Google GenAI (Gemini 1.5 Flash & Embeddings)
- Ipywidgets (Interfaz gráfica interactiva)

## Agentes
- Infraestructura
- Seguridad
- Incidentes
- Multimodal

## Prueba del multimodal
Colocar una imagen (por ejemplo `error.png`) en la misma carpeta del notebook y realizar una consulta indicando el nombre del archivo.

## Uso del agente multimodal
Coloca las imágenes de prueba en la misma carpeta del notebook. Para analizarlas, escribir una consulta indicando el nombre del archivo, por ejemplo:

Analiza la captura, error.png

## mas especificado
# Asistente Inteligente Multiagente para la Mesa de Ayuda de TI - Patito S.A.

Prototipo de mesa de ayuda de TI desarrollado con **LangChain**, **Google Gemini** y **FAISS**, diseñado para enrutar y resolver consultas técnicas mediante agentes especializados y capacidades multimodales.

---

## Arquitectura del Sistema

La solución implementa una arquitectura **multiagente con orquestador central**, separando dominios para evitar solapamientos y asegurar respuestas precisas basadas estrictamente en documentos corporativos:

* **Agente Orquestador:** Analiza la intención de la consulta del usuario, decide si requiere consultar una o varias bases de conocimiento (permitiendo consultas mixtas) y filtra la información mediante un prompt de precisión láser.
* **Agente de Infraestructura y Servicios:** Consulta el índice vectorial de `doc_infraestructura.txt` para temas de software, hardware y canales de solicitud.
* **Agente de Seguridad y Accesos:** Consulta el índice vectorial de `doc_seguridad.txt` sobre contraseñas, credenciales y normativas de acceso.
* **Agente de Gestión de Incidentes:** Consulta el índice vectorial de `doc_incidentes.txt` para caídas de sistemas, prioridades y niveles de servicio (SLA).
* **Agente Multimodal de Imagen:** Utiliza las capacidades de visión nativas de Google Gemini (`ChatGoogleGenerativeAI`) para analizar capturas de pantalla de errores (ej. `error.png`).


## Flujo de Ejecución

1. El usuario ingresa una pregunta o adjunta una imagen mediante la interfaz web interactiva.
2. El orquestador evalúa la entrada:
   * Si incluye una imagen (separada por `|` o `,`), la deriva de inmediato al **Agente Multimodal**.
   * Si es texto, el modelo determina qué herramientas de lectura activar (una para consultas simples, o múltiples en paralelo para consultas mixtas).
3. Cada agente recupera los fragmentos de texto (**RAG**) desde su base vectorial independiente construida con `GoogleGenerativeAIEmbeddings` y **FAISS**.
4. El sistema consolidarqa los datos y entrega una respuesta estructurada y limpia.


## Stack Tecnológico

* **Lenguaje:** Python 3.10+
* **Orquestación y Agentes:** LangChain (`langchain-google-genai`, `ChatGoogleGenerativeAI`)
* **Modelo LLM y Embeddings:** Google Gemini (`gemini-2.0-flash` o `gemini-1.5-pro`, `GoogleGenerativeAIEmbeddings`)
* **Base Vectorial (Vector Store):** FAISS (índices dedicados por cada dominio)
* **Interfaz de Gráfica:** `ipywidgets` (JupyterLab) con estilos personalizados.

---

## Instrucciones de Instalación y Ejecución

### Prerrequisitos para este proyecto
* Python 3.10 o superior instalado.
* Una cuenta en Google AI Studio para obtener tu `GOOGLE_API_KEY`.

### Pasos de configuración:
1. Clona el repositorio e ingresa a la carpeta del proyecto.
2. Instala las dependencias necesarias:
   ```bash
   pip install langchain langchain-google-genai faiss-cpu ipywidgets

## Extensibilidad, Monitoreo y Costos

## Escalabilidad y Extensibilidad del Sistema
La arquitectura está diseñada bajo un principio modular, lo que permite integrar nuevos dominios corporativos sin modificar el núcleo del orquestador:
1. **Nuevo Documento:** Agregar un archivo `.txt` con la nueva base de conocimiento en la carpeta del proyecto.
2. **Nuevo Agente y Vector Store:** Crear un índice FAISS independiente utilizando `GoogleGenerativeAIEmbeddings` para el nuevo dominio.
3. **Registro en el Orquestador:** Incorporar la herramienta de recuperación (`retriever`) del nuevo agente dentro de la lista de herramientas permitidas del modelo `llm_with_tools`. El orquestador detectará automáticamente la nueva intención sin alterar los agentes existentes.

### 📊 Propuesta de Monitoreo, Latencia y Costos
Para llevar el prototipo a un entorno de producción corporativo, se propone la siguiente estrategia de observabilidad:
* **Control de Costos (Tokens de Gemini):** Implementar callbacks de LangChain (como `LangChainTracer` o integración con *LangSmith*) para rastrear el consumo exacto de tokens de entrada y salida por cada llamada a `ChatGoogleGenerativeAI` y optimizar el uso de modelos como `gemini-2.0-flash`.
* **Monitoreo de Latencia y Errores:** Medir el tiempo de respuesta total del orquestador y de las consultas vectoriales independientes para detectar cuellos de botella en la recuperación (**RAG**). Configurar un sistema de logging estructurado que capture excepciones de la API sin registrar información sensible.
* **Feedback de Usuarios:** Incorporar métricas de satisfacción en la interfaz gráfica (botones de calificación de respuesta útil/no útil) para evaluar la precisión del orquestador de forma continua.

## Preguntas y Respuestas Esperadas

## A. Consulta Simple (Agente de Infraestructura)
* **Pregunta:** `¿Cuál es el procedimiento para solicitar la instalación de software nuevo?`
* **Respuesta Esperada:** El sistema consulta el documento de infraestructura y detalla la creación del ticket a través de PatitoDesk, especificando que requiere aprobación del jefe directo y validación del área de TI.

## B. Consulta Simple (Agente de Seguridad)
* **Pregunta:** `¿Cuáles son las políticas para crear contraseñas y almacenarlas?`
* **Respuesta Esperada:** El asistente indica la obligatoriedad de usar mínimo 12 caracteres (combinando mayúsculas, minúsculas, números y símbolos), la prohibición estricta de compartir credenciales o guardarlas en hojas de cálculo no seguras, las credenciales deben guardarse únicamente en el gestor de contraseñas corporativo (bóveda autorizada por TI).
no compartir credenciales entre personas; cada acceso es personal e intransferible.

## C. Consulta Mixta (Multiagente)
* *Pregunta:** `El sistema de facturación está caído P1 y necesito configurar la VPN corporativa para revisarlo, ¿qué normas aplican?`
* **Respuesta Esperada:** El orquestador activa simultáneamente el agente de incidentes (explicando el SLA de 15 minutos de respuesta para caídas críticas P1) y el agente de seguridad (detallando los controles de acceso y uso corporativo de la VPN).

## D. Consulta Multimodal (Agente de Imagen)
* **Pregunta:** Analiza este error, error.png 
* **Respuesta Esperada:** El agente multimodal procesa la captura de pantalla adjunta (Pantalla Azul de Windows), describe el fallo técnico e indica las acciones correctivas iniciales.

---

## Listado de Riesgos Identificados

1. **Alucinaciones por Ambigüedad:** Si el usuario realiza una pregunta vaga que no menciona explícitamente el contexto técnico, el orquestador podría invocar un agente incorrecto.
2. **Límites de Cuota (Rate Limits):** Consultas concurrentes masivas a la API de Google Gemini en un entorno de producción podrían saturar los límites de tokens por minuto (TPM) de la capa gratuita de Google AI Studio.
3. **Disponibilidad del Vector Store en Memoria:** Al utilizar FAISS en memoria local (RAM), el índice vectorial se pierde si el kernel de JupyterLab se reinicia, requiriendo re-ejecutar la celda de embeddings.

---

## Mejoras Futuras

1. **Persistencia de Vectores:** Migrar de FAISS en memoria a una base de datos vectorial persistente (como ChromaDB o PostgreSQL con pgvector) para almacenar los embeddings en disco.
2. **Interfaz Web Independiente:** Reemplazar los widgets de JupyterLab por una API REST ligera utilizando **FastAPI** conectada a un frontend web moderno.

---

## Descripción Textual de la Arquitectura (Diagrama de Flujo)

```text
       [ Usuario ] 
           │
           ▼  (Entrada de texto o imagen)
┌───────────────────────────────────────┐
│         Agente Orquestador            │
│   (Análisis de intención y enrutamiento)│
└─────┬───────────────────┬─────────────┘
      │                   │
      ▼ (Texto)           ▼ (Imagen | o ,)
┌─────────────┐     ┌──────────────────────┐
│  RAG Tools  │     │   Agente Multimodal  │
│ (FAISS +    │     │   (Google Gemini     │
│   Gemini)   │     │      Vision)         │
└─────┬───────┘     └──────────┬───────────┘
      │                        │
      └───────────┬────────────┘
                  │
                  ▼
┌───────────────────────────────────────┐
│      Respuesta Consolidada Final      │
│  (Interfaz )   
└───────────────────────────────────────┘

## Configuración de la API de Gemini

1. Crear un archivo .env basado en .env.example

2. Agregar la clave de Gemini:

GOOGLE_API_KEY=tu_clave_personal

3. Ejecutar el proyecto.

# Proyecto Gemini

## Requisitos

- Python 3.x
- Jupyter Notebook / Jupyter Lab
- Librerías necesarias del proyecto

## Instalación

1. Clonar el repositorio:

git clone LINK_DEL_REPOSITORIO

2. Instalar las dependencias:

pip install -r requirements.txt


## Configuración de la API de Gemini

1. Crear una copia del archivo `.env.example`.

2. Renombrarla como:

.env

3. Abrir el archivo `.env` y agregar la clave de Gemini:

GOOGLE_API_KEY=TU_CLAVE_API


## Ejecución

1. Abrir Jupyter Lab:

jupyter lab

2. Ejecutar el archivo:

Proyecto_Final.ipynb

3. Ejecutar las celdas en orden.
