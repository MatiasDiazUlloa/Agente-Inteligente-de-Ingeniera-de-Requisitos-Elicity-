# Elicity — Agente Consultor RAG para Ingeniería de Requisitos

Agente inteligente basado en arquitectura **Retrieval-Augmented Generation (RAG)** diseñado para liderar la fase inicial de elicitación de requisitos de software. Actúa como puente entre clientes no técnicos y equipos de desarrollo, transformando ideas vagas en especificaciones arquitectónicas fundamentadas en estándares internacionales (ISO 29148 / IEEE) y literatura clásica de ingeniería de software, con trazabilidad exacta de citas bibliográficas y salida por voz.

---

## Arquitectura y Flujo del Sistema

El proyecto está estructurado como un pipeline autocontenido en **Google Colab** con persistencia en Google Drive:

1. **Ingesta y Limpieza (`pypdf` + Regex):** Extrae texto página por página desde libros de referencia en PDF, eliminando ruido tipográfico, caracteres nulos y uniendo palabras cortadas por saltos de línea.
2. **Fragmentación Semántica (`Chunking`):** Divide el contenido en bloques de `1500` caracteres con solapamiento de `200` caracteres, respetando límites de oraciones y almacenando metadatos exactos de archivo y número de página.
3. **Vectorización Local en GPU (`BAAI/bge-m3`):** Genera embeddings multilingües de ventana larga (`512` tokens) acelerados por CUDA (`FP16`) y verifica que los fragmentos no sufran truncamiento.
4. **Almacenamiento Vectorial Persistente (`ChromaDB`):** Guarda la colección (`conocimiento_software`) con similitud coseno en Google Drive junto a un archivo de control (`indice_completo.json`) para evitar re-procesar los PDFs en ejecuciones posteriores.
5. **Elicitación Guiada y Validación de Citas (`Gemini API`):**
   - Opera en dos fases: **Descubrimiento de negocio** (preguntas no técnicas enfocadas en *Outcome*, *Stakeholders* y proceso actual) y **Traducción técnica** (propuestas de diseño arquitectónico).
   - Inyecta los `top-5` fragmentos recuperados y audita mediante expresiones regulares que el modelo cite únicamente fuentes reales (`[1]`, `[2]`, ...), mapeando cada índice al libro y página correspondiente.
6. **Feedback Multimodal (`gTTS`):** Limpia el formato Markdown de la respuesta y sintetiza audio en español directamente en la interfaz del notebook.

---

## Stack Tecnológico

* **Lenguaje:** Python 3
* **LLM & Generación:** Google Generative AI (`gemini-3.8-flash`, temperatura `0.2` con *exponential backoff* ante errores `429`/`503`)
* **Embeddings:** `BAAI/bge-m3` (`sentence-transformers`, PyTorch con soporte CUDA)
* **Base de Datos Vectorial:** ChromaDB (`PersistentClient`, espacio coseno)
* **Procesamiento de Documentos:** `pypdf`
* **Text-to-Speech:** `gTTS` + `IPython.display`
* **Entorno:** Google Colab (GPU T4) + Google Drive

---

## Base de Conocimiento (Fuentes Indexadas)

El sistema está configurado para indexar y citar literatura especializada ubicada en Google Drive (`/MyDrive/fuentes_pdf`), incluyendo:

* *Ingeniería del Software (7.ª ed.)* — Ian Sommerville
* *User Story Mapping* — Jeff Patton
* *Requirements Engineering* — Axel van Lamsweerde
* *Exploring Requirements: Quality Before Design* — Donald C. Gause & Gerald M. Weinberg
* Documentación de Casos de Uso y estándares de auditoría (`IAASB Handbook`)

---

## Instalación y Uso

### 1. Requisitos previos
* Cuenta de Google con acceso a **Google Colab** (se recomienda entorno con **GPU T4**).
* Una API Key activa de **Google AI Studio (Gemini)**.
* Los archivos PDF de referencia alojados en tu Google Drive dentro de la carpeta `/MyDrive/fuentes_pdf`.

### 2. Configuración de credenciales
1. Abre el notebook en Google Colab.
2. Ve al panel izquierdo **Secrets** (ícono de llave 🔑).
3. Crea un secreto llamado `GEMINI_API_KEY` con tu clave y activa el interruptor **Notebook access**.

### 3. Ejecución
1. Activa la aceleración por hardware: `Entorno de ejecución` → `Cambiar tipo de entorno de ejecución` → **GPU T4**.
2. Ejecuta las celdas secuencialmente de arriba hacia abajo:
   * **Primera ejecución:** Leerá los PDFs, calculará los embeddings en GPU y guardará el índice en `/MyDrive/chroma_db_v2`.
   * **Ejecuciones siguientes:** Detectará `indice_completo.json` y cargará la base vectorial al instante.
   * **Para re-indexar** (si agregas nuevos PDFs o cambias el modelo de embeddings): cambia `REINDEXAR = True` en la **Celda 2**.

---

## Ejemplo de Interacción

```text
📝 Ingresa la idea del cliente: Quiero una app para que mis clientes reserven horas en mi barbería porque por WhatsApp me desordeno mucho.

Buscando en los libros (Retrieval)... 🔎
Analizando solicitud... ⏳

==================================================
👨‍💼 RESPUESTA DEL CONSULTOR:
==================================================
¡Hola! Qué buen proyecto tienes en mente. Mi objetivo en esta primera sesión es entender 
a fondo cómo funciona tu negocio hoy para asegurarnos de que el software realmente te ahorre 
tiempo y mejore la experiencia de tus clientes [1].

Antes de pensar en pantallas o botones, me gustaría hacerte tres preguntas clave:
1. ¿Cuál es el mayor problema que te genera hoy agendar por WhatsApp (por ejemplo, cruces 
   de horario, clientes que no asisten o tiempo perdido respondiendo mensajes)? [2]
2. Además de ti y tus clientes, ¿hay otros barberos o un recepcionista que necesiten gestionar 
   su propia agenda dentro del sistema? [1]
3. ¿Cómo manejas hoy los cambios o cancelaciones de última hora?
==================================================
📚 Fuentes citadas:
  [1] Patton, User Story Mapping, p. 42
  [2] Sommerville, Ingeniería del Software (7.ª ed.), p. 118
