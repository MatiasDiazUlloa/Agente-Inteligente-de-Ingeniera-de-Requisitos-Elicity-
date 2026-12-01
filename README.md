# Elicity — agente consultor RAG para ingeniería de requisitos

Asistente conversacional educativo para la fase inicial de elicitación de requisitos. Ayuda a convertir ideas poco definidas en preguntas de descubrimiento y, cuando hay suficiente contexto, en una especificación inicial. El corpus bibliográfico se carga desde Google Drive; no es necesario mantener un archivo `reglas_arquitectura.txt`.

El proyecto se desarrolló como apoyo para trabajos de Ingeniería de Software. Su instrucción de sistema pide un tono cercano durante la elicitación y respuestas técnicas más formales al elaborar especificaciones.

## Arquitectura

El notebook contiene ocho celdas de código, precedidas por una celda introductoria:

```mermaid
flowchart TD
    A["PDF en Drive: Bibliografia_RAG"] --> B["pypdf: extracción por página"]
    B --> C["Limpieza y fragmentos<br/>1500 caracteres / 200 de solapamiento"]
    C --> D["BAAI/bge-m3<br/>embeddings locales"]
    D --> E[("ChromaDB persistente<br/>coseno, Google Drive")]
    F["Consulta del usuario"] --> G["Embedding de consulta"]
    G --> E
    E --> H["Hasta 5 fragmentos recuperados"]
    H --> I["Gemini: respuesta con referencias [n]"]
    I --> J["Validación de índices citados"]
    I --> K["gTTS: audio en español"]
```

| Componente | Implementación en el notebook |
|---|---|
| Modelo generativo | Gemini API, configurado como `gemini-3.8-flash` |
| Embeddings | `BAAI/bge-m3` con Sentence Transformers y PyTorch |
| Ingesta | Extracción de texto de PDF por página con `pypdf`; guarda archivo y número de página |
| Fragmentación | 1.500 caracteres por fragmento y 200 caracteres de solapamiento; intenta respetar oraciones |
| Ventana de embeddings | 512 tokens; el notebook informa si algún fragmento excede ese límite |
| Almacén vectorial | ChromaDB `PersistentClient`, colección `conocimiento_software`, métrica coseno |
| Recuperación | Vectores normalizados; hasta 5 fragmentos por consulta, sin umbral mínimo de relevancia |
| Historial | Conserva hasta 12 mensajes; la consulta de recuperación combina los últimos 3 mensajes del usuario |
| Citas | Numera fragmentos recuperados y muestra archivo y página del PDF. Comprueba que los números citados existan, pero no verifica que la afirmación esté realmente respaldada por la cita |
| Voz | gTTS en español, con `IPython.display.Audio` |

El notebook usa GPU CUDA si está disponible y cambia a FP16 en ese caso. Sin GPU puede ejecutarse en CPU, pero la indexación será más lenta. La GPU T4 es recomendable, no un requisito lógico del código.

## Bibliografía

El ZIP proporcionado contiene nueve PDF. El inventario se realizó a partir de los nombres de archivo, no de la lectura de su contenido o metadatos:

| Archivo o nombre identificable | Referencia indicada por el nombre |
|---|---|
| `writing-effective-use-cases-18-printnbsped-0201702258-9780201702255_compress.pdf` | *Writing Effective Use Cases* |
| `Software Engineering 9th ed (intro txt) - I_ Sommerville (Pearson, 2011).pdf` | Ian Sommerville, *Software Engineering*, 9.ª edición |
| `ingenieria-de-software-ian-sommerville-7a-edicion_compress.pdf` | Ian Sommerville, *Ingeniería del software*, 7.ª edición |
| `_OceanofPDF.com_User_Story_Mapping_-_Jeff_Patton_Peter_Economy_Editor.pdf` | Jeff Patton, *User Story Mapping* |
| `axel-requirements-engineering_compress.pdf` | Archivo titulado *Requirements Engineering* |
| `exploring-requirements-quality-before-design_compress.pdf` | *Exploring Requirements: Quality Before Design* |
| `IAASB-2023-2024-Handbook-Volume-1.pdf` | IAASB Handbook, volumen 1, 2023–2024 |
| Archivo titulado *La elicitación de requisitos en el contexto de un proyecto software* | Material sobre elicitación de requisitos |
| `01 - casos de uso.pdf` | Material sobre casos de uso |

Los nombres bibliográficos son orientativos cuando el archivo no identifica claramente autor o edición. El total de páginas no se ha verificado. El notebook conserva la página del PDF y usa alias configurados en `NOMBRES_LIBROS`; para archivos no mapeados, cita el nombre del archivo. Revisa las referencias antes de incorporarlas a un informe académico. El inventario no confirma que todas las fuentes sean pertinentes para cada proyecto: se indexan todos los PDF que se suban a la carpeta.

Los PDF y el ZIP no se guardan en este repositorio debido a su tamaño. Agrega únicamente los archivos que quieras consultar en la carpeta de Drive descrita a continuación.

## Requisitos

- Cuenta de Google con acceso a Colab y Drive.
- Clave de Gemini API agregada a los secretos de Colab como `GEMINI_API_KEY`, con acceso habilitado para el notebook. No incluyas claves en el código ni en Git.
- Espacio disponible en Drive para los PDF, el modelo de embeddings descargado y el índice de ChromaDB.
- Dependencias de `requirements.txt`: `google-generativeai`, `gTTS`, `chromadb`, `pypdf` y `sentence-transformers`. El notebook las instala al inicio.

El notebook usa `google-generativeai`, que está descontinuado por Google y puede mostrar un aviso. Se conserva para corresponder con el código entregado; migrar a `google-genai` requiere cambiar y probar la integración. Si Gemini devuelve `404` para `gemini-3.8-flash`, cambia `MODELO_LLM` en la celda 2 por un identificador disponible para tu clave y región.

## Instalación y ejecución en Google Colab

1. Abre `Agente_inteligente_(_IA).ipynb` en Google Colab.
2. En **Secretos** de Colab, crea `GEMINI_API_KEY` y habilita **Acceso al notebook**.
3. En Google Drive, crea `Mi unidad/Bibliografia_RAG`.
4. Extrae el ZIP en tu computador y sube a esa carpeta los PDF que quieras incluir; no subas el ZIP comprimido. El notebook lee todos los archivos `.pdf` de la carpeta. Si la carpeta no existe, la celda de carga intenta crearla.
5. Si es posible, selecciona una GPU T4 en **Entorno de ejecución → Cambiar tipo de entorno de ejecución**.
6. Ejecuta las celdas en orden. La primera indexación descarga `BAAI/bge-m3`, procesa los PDF y guarda el índice en `Mi unidad/chroma_db_v2`.
7. Escribe la idea del sistema cuando el agente la solicite. Escribe `salir` para terminar.

Rutas predeterminadas:

```text
/content/drive/MyDrive/Bibliografia_RAG  # PDF de entrada
/content/drive/MyDrive/chroma_db_v2      # índice vectorial persistente
```

El índice requiere que los documentos tengan texto que `pypdf` pueda extraer. Los PDF escaneados sin capa de texto no se procesan con OCR y pueden no generar fragmentos.

## Configuración e indexación

Los valores principales se encuentran en la celda 2:

| Parámetro | Valor inicial | Uso |
|---|---:|---|
| `MODELO_LLM` | `gemini-3.8-flash` | Modelo generativo; cámbialo si no está disponible para tu cuenta |
| `EMBEDDING_MODEL` | `BAAI/bge-m3` | Modelo local de embeddings |
| `MAX_SEQ_TOKENS` | `512` | Longitud máxima configurada para los embeddings |
| `DIRECTORIO_PDF` | `/content/drive/MyDrive/Bibliografia_RAG` | Carpeta de Drive desde la que se leen los PDF |
| `RUTA_DB` | `/content/drive/MyDrive/chroma_db_v2` | Directorio de ChromaDB |
| `TAM_CHUNK` / `SOLAPAMIENTO` | `1500` / `200` | Caracteres por fragmento y solapamiento |
| `K_FINAL` | `5` | Máximo de fragmentos recuperados por consulta |
| `TAM_LOTE_GPU` | `16` | Lote para embeddings; redúcelo si CUDA se queda sin memoria |
| `MAX_MENSAJES_HISTORIAL` | `12` | Mensajes de conversación conservados |
| `REINDEXAR` | `False` | Actívalo para reconstruir el índice desde los PDF |

El archivo de marca `indice_completo.json` evita reconstruir el índice cuando detecta el mismo modelo de embeddings. No detecta automáticamente cambios en la carpeta de PDF ni en todos los parámetros. Cada vez que agregues, quites o reemplaces PDF, o cambies los parámetros de fragmentación, configura `REINDEXAR = True` y ejecuta el notebook desde arriba. Al terminar la reconstrucción, puedes dejarlo en `False`.

## Solución de problemas

| Síntoma | Acción |
|---|---|
| `No hay fragmentos` o no se encuentran PDF | Confirma que los PDF estén descomprimidos dentro de `Mi unidad/Bibliografia_RAG` y vuelve a ejecutar desde la celda 4 |
| Error al leer un archivo | Comprueba que sea un PDF legible y que contenga una capa de texto; el notebook no aplica OCR |
| Error `404` de Gemini | Configura en `MODELO_LLM` un modelo permitido para tu clave y región; ejecuta de nuevo las celdas 2, 3 y 8 |
| `CUDA out of memory` | Reduce `TAM_LOTE_GPU` a `8`; si es necesario, cambia a CPU desactivando el runtime GPU |
| Se agregaron fuentes pero no aparecen en la búsqueda | Establece `REINDEXAR = True` y reconstruye el índice |
| No se genera audio | Comprueba la conexión a internet; la respuesta de texto no depende de gTTS |

## Estructura del repositorio

```text
.
├── Agente_inteligente_(_IA).ipynb
├── README.md
└── requirements.txt
```

El código y la documentación están en este repositorio; la carpeta de bibliografía y el índice vectorial se crean y mantienen en Google Drive.
