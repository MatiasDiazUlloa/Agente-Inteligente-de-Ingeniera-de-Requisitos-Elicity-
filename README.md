🤖 Elicity — Agente Consultor RAG para Ingeniería de RequisitosAgente inteligente basado en arquitectura Retrieval-Augmented Generation (RAG) diseñado para liderar la fase inicial de elicitación de requisitos de software.Actúa como puente entre clientes no técnicos y equipos de desarrollo, transformando ideas vagas en especificaciones arquitectónicas fundamentadas en estándares internacionales (ISO/IEC/IEEE 29148) y literatura clásica de ingeniería de software, con trazabilidad exacta de citas bibliográficas y salida por voz.Desarrollado como apoyo metodológico para proyectos de Ingeniería de Software I en la carrera de Ingeniería Civil en Informática y Telecomunicaciones (Universidad Finis Terrae).📋 Tabla de ContenidosArquitectura y Flujo del SistemaStack TecnológicoBase de Conocimiento (Fuentes Indexadas)Estructura del Proyecto y Google DriveInstalación y UsoParámetros de ConfiguraciónEjemplo de InteracciónSolución de ProblemasEquipo y Contexto Académico🏗️ Arquitectura y Flujo del SistemaEl proyecto está estructurado como un pipeline autocontenido de 8 celdas en Google Colab con persistencia en Google Drive:flowchart TD
    subgraph Ingesta ["1. Pipeline de Indexación Offline (Celdas 4 - 6)"]
        A[("Google Drive\n/MyDrive/fuentes_pdf\n(9 documentos / 4.032 págs)")] -->|pypdf + Regex| B["1. Ingesta y Limpieza\n(por página)"]
        B -->|1500 chars / 200 overlap| C["2. Fragmentación Semántica\n(Respeta fin de oración)"]
        C -->|BAAI/bge-m3 en GPU FP16| D[("3-4. ChromaDB Persistente\n/MyDrive/chroma_db_v2")]
    end

    subgraph Inferencia ["2. Ciclo Conversacional Online (Celdas 7 - 8)"]
        E["Input del Cliente"] -->|Últimos 3 mensajes| F["Embedding de Consulta"]
        F -->|Similitud Coseno Top-5| D
        D -->|Fragmentos Numerados| G["5. Prompt Aumentado + Historial"]
        G -->|Gemini API + Backoff| H["Respuesta del Consultor"]
        H --> I["Auditoría Regex de Citas [n]"]
        H --> J["6. Síntesis de Voz (gTTS)"]
    end
Ingesta y Limpieza (pypdf + Regex — Celda 4): Extrae texto página por página desde los 9 libros y guías de referencia en PDF (4.032 páginas en total), eliminando ruido tipográfico, caracteres nulos (\x00, \xa0) y uniendo palabras cortadas por guiones y saltos de línea.Fragmentación Semántica (Chunking — Celda 5): Divide el contenido en bloques de 1500 caracteres (~400 tokens) con solapamiento de 200 caracteres, respetando límites de oraciones (. ) y almacenando metadatos exactos de archivo y número de página.Vectorización local en GPU (BAAI/bge-m3 — Celda 6): Genera embeddings multilingües de ventana larga (512 tokens) acelerados por CUDA (FP16) en lotes de 16 y audita estadísticamente (mediana, p95 y máximo) que los fragmentos no sufran truncamiento.Almacenamiento vectorial persistente (ChromaDB — Celda 6): Guarda la colección (conocimiento_software) con similitud coseno en Google Drive junto a un archivo de control (indice_completo.json) para evitar volver a procesar los PDF en ejecuciones posteriores.Elicitación Guiada y Validación de Citas (Gemini API — Celdas 3, 7 y 8):Opera en dos fases estrictas: Descubrimiento de negocio (2 a 3 preguntas no técnicas enfocadas en Outcome, Stakeholders y proceso actual) y Traducción técnica (al menos dos propuestas de diseño arquitectónico fundamentadas).Mantiene una ventana deslizante de memoria limpia (MAX_MENSAJES_HISTORIAL = 12), inyecta los top-5 fragmentos recuperados y audita mediante expresiones regulares que el modelo cite únicamente fuentes reales ([1], [2], ...), mapeando cada índice al libro y página correspondiente.Feedback Multimodal (gTTS — Celda 8): Limpia el formato Markdown y las referencias numéricas de la respuesta y sintetiza audio en español directamente en la interfaz del notebook.🛠️ Stack TecnológicoLenguaje: Python 3LLM & Generación: Google Generative AI (gemini-3.8-flash / gemini-2.5-flash, temperature=0.2, top_p=0.95 con reintentos y retroceso exponencial ante errores 429 / 500 / 503)Embeddings: BAAI/bge-m3 (sentence-transformers, PyTorch con soporte CUDA FP16)Base de Datos Vectorial: ChromaDB (PersistentClient, espacio hnsw:space = cosine)Procesamiento de Documentos: pypdf + expresiones regulares (re)Texto a Voz (TTS): gTTS (lang="es", tld="com.mx") + IPython.display.AudioEntorno: Google Colab (GPU T4) + Google Drive📚 Base de Conocimiento (Fuentes Indexadas)El sistema indexa 9 documentos especializados (4.032 páginas) alojados en Google Drive (/MyDrive/fuentes_pdf). Por derechos de autor y límites de tamaño de GitHub, los archivos PDF no se incluyen en este repositorio, pero corresponden a la siguiente bibliografía exacta:#Archivo Fuente en Drive (.pdf)Obra / Referencia Bibliográfica1writing-effective-use-cases-18-printnbsped-0201702258-9780201702255_compress.pdfAlistair Cockburn — Writing Effective Use Cases (Addison-Wesley)2Software Engineering 9th ed (intro txt) - I_ Sommerville (Pearson, 2011).pdfIan Sommerville — Software Engineering (9.ª ed., Pearson, 2011)3ingenieria-de-software-ian-sommerville-7a-edicion_compress.pdfIan Sommerville — Ingeniería del Software (7.ª ed.)4_OceanofPDF.com_User_Story_Mapping_-_Jeff_Patton_Peter_Economy_Editor.pdfJeff Patton — User Story Mapping (O'Reilly)5axel-requirements-engineering_compress.pdfAxel van Lamsweerde — Requirements Engineering: From System Goals to UML Models to Software Specifications6exploring-requirements-quality-before-design_compress.pdfDonald C. Gause & Gerald M. Weinberg — Exploring Requirements: Quality Before Design7IAASB-2023-2024-Handbook-Volume-1.pdfIAASB — Handbook of International Quality Management, Auditing, Review, Other Assurance, and Related Services Pronouncements (2023–2024, Vol. 1)8La+elicitación+de+requisitos+en+el+contexto+de+un+proyecto+software.pdfApunte técnico: La elicitación de requisitos en el contexto de un proyecto software901 - casos de uso.pdfMaterial docente: Casos de usoNota técnica: En la Celda 2 (NOMBRES_LIBROS), los 6 libros principales tienen asignado un alias editorial limpio para las citas, mientras que los 3 restantes usan automáticamente el nombre del archivo sin la extensión .pdf.📂 Estructura del Proyecto y Google DriveEn este Repositorio (GitHub)├── Agente_RAG_corregido_equipo.ipynb   # Notebook principal (pipeline completo en 8 celdas)
└── README.md                           # Documentación del proyecto
En Google Drive (Requerido para ejecución)Mi unidad (MyDrive)/
├── fuentes_pdf/                  # Colocar aquí los 9 PDFs sueltos (descomprimidos)
│   ├── writing-effective-use-cases-18-printnbsped-0201702258-9780201702255_compress.pdf
│   ├── Software Engineering 9th ed (intro txt) - I_ Sommerville (Pearson, 2011).pdf
│   ├── ingenieria-de-software-ian-sommerville-7a-edicion_compress.pdf
│   ├── _OceanofPDF.com_User_Story_Mapping_-_Jeff_Patton_Peter_Economy_Editor.pdf
│   ├── axel-requirements-engineering_compress.pdf
│   ├── exploring-requirements-quality-before-design_compress.pdf
│   ├── IAASB-2023-2024-Handbook-Volume-1.pdf
│   ├── La+elicitación+de+requisitos+en+el+contexto+de+un+proyecto+software.pdf
│   └── 01 - casos de uso.pdf
└── chroma_db_v2/                 # Generada automáticamente tras la 1.ª indexación
    ├── chroma.sqlite3
    └── indice_completo.json      # Marca de integridad del modelo y chunks
🚀 Instalación y Uso1. Requisitos PreviosCuenta de Google con acceso a Google Colab (entorno con GPU T4).Una clave API activa de Google AI Studio (Gemini).Los 9 archivos .pdf de referencia alojados directamente (sin comprimir) en /MyDrive/fuentes_pdf.2. Configuración de CredencialesAbre el cuaderno en Google Colab.Ve al panel izquierdo Secretos (ícono de llave 🔑).Crea un secreto llamado GEMINI_API_KEY con tu clave y activa el interruptor Acceso al notebook (Notebook access).3. EjecuciónActiva la aceleración por hardware: Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU T4.Ejecuta las celdas secuencialmente de arriba hacia abajo (Celda 1 a Celda 8):Primera ejecución: Montará Drive, leerá los 9 PDFs (4.032 páginas), calculará los embeddings en GPU (~2 GB de descarga inicial del modelo bge-m3) y guardará el índice en /MyDrive/chroma_db_v2.Ejecuciones siguientes: Detectará indice_completo.json, omitirá las Celdas 4 y 5 y cargará la base vectorial al instante.Reindexación: Si agregas nuevos PDF o cambias el modelo de embeddings, cambia REINDEXAR = True en la Celda 2.🔧 Parámetros de Configuración (Celda 2)ParámetroValor por DefectoDescripciónMODELO_LLM"gemini-3.8-flash"Modelo generativo de Gemini (usar "gemini-2.5-flash" si la API retorna 404).EMBEDDING_MODEL"BAAI/bge-m3"Modelo multilingüe de embeddings (ventana configurada a MAX_SEQ_TOKENS = 512).TAM_CHUNK1500Tamaño máximo de cada fragmento en caracteres (~400 tokens).SOLAPAMIENTO200Caracteres de solapamiento entre fragmentos consecutivos.K_FINAL5Número de fragmentos (Top-K) recuperados e inyectados por turno.TAM_LOTE_GPU16Tamaño de lote para vectorización en GPU (reducir a 8 en caso de OOM).MAX_MENSAJES_HISTORIAL12Límite de mensajes conservados en el historial conversacional limpio.REINDEXARFalseCambiar a True para reconstruir desde cero la base vectorial en Drive.💬 Ejemplo de Interacción📝 Ingresa la idea del cliente: Quiero una app para que mis clientes reserven horas en mi barbería porque por WhatsApp me desordeno mucho.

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

🔊 Generando feedback por voz...
[Reproductor de Audio: respuesta_consultor.mp3]
⏱ Turno completo: 3.4s
🛠️ Solución de ProblemasError / SíntomaCausa ProbableSoluciónAssertionError: No hay fragmentos... (Celda 6)La carpeta /MyDrive/fuentes_pdf está vacía o contiene un archivo .zip.Descomprime los .pdf directamente dentro de fuentes_pdf y ejecuta desde la Celda 4.Errno 2: No such file or directory (Celda 4)Latencia de sincronización FUSE de Google Drive tras subir archivos pesados.Espera 1 minuto, ve a Entorno de ejecución → Reiniciar sesión y ejecuta desde la Celda 1.404 Not Found en Celda 8El identificador en MODELO_LLM no está habilitado en tu cuenta/región.Cambia MODELO_LLM = "gemini-2.5-flash" en la Celda 2 y re-ejecuta Celdas 2, 3 y 8.CUDA out of memory (Celda 6)Saturación de VRAM en la GPU asignada.Reduce TAM_LOTE_GPU = 8 en la Celda 2 y vuelve a ejecutar la Celda 6.👥 Equipo y Contexto AcadémicoInstitución: Universidad Finis Terrae — Facultad de IngenieríaCarrera: Ingeniería Civil en Informática y TelecomunicacionesAsignatura: Ingeniería de Software IAutores:Integrante 1Integrante 2Integrante 3
