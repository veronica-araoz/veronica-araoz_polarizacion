## Análisis de sentimiento y polarización en tuits en español con RoBERTuito

Este repositorio contiene un pipeline reproducible en Python para el análisis de sentimiento y una aproximación exploratoria a la polarización en tuits en español, utilizando **RoBERTuito**, un modelo basado en RoBERTa entrenado específicamente para el idioma español.

El foco del repositorio es **metodológico y técnico**: documenta la implementación, los resultados intermedios y las estrategias de verificación de un flujo de trabajo de análisis automático de sentimientos, incluyendo la comparación entre **clasificación manual** y **clasificación automatizada**.

---

## Descripción general

El pipeline permite:

- clasificar automáticamente tuits según polaridad (POS / NEG / NEU)
- extraer probabilidades por clase y puntajes de confianza
- identificar predicciones ambiguas o de baja confianza
- comparar anotaciones manuales con las predicciones del modelo

El repositorio **no incluye los datasets utilizados** para ejecutar los scripts.

---

## Modelo utilizado

El análisis de sentimiento se realiza con **RoBERTuito**, accedido mediante la librería `pysentimiento`.

- Arquitectura: RoBERTa  
- Idioma: español  
- Dominio: redes sociales y texto informal  
- Tarea: análisis de sentimiento  

RoBERTuito está diseñado para superar a modelos multilingües en español, especialmente en textos breves e informales como los tuits.

**Referencias:**
- Repositorio y modelos de RoBERTuito disponibles en GitHub y Hugging Face  
- Pérez, J. M., Giudici, J. C. y Luque, F. (2021). *pysentimiento*

---

## Acceso a los datos y privacidad

- Los scripts cargan datasets desde rutas locales o desde Google Drive.
- Se admiten archivos `.csv` y `.xlsx`.
- Es necesaria una columna de texto (por ejemplo, `rawContent`).

> ⚠️ Los datasets **no son públicos** y **no se incluyen** en este repositorio.  
> El código se proporciona con fines de reproducibilidad y adaptación a otros conjuntos de datos.

---

## Estructura del pipeline

### 1. Carga de datos

- Carga datos a nivel de tuit desde archivos locales o montados en Drive
- Verifica la existencia de las columnas necesarias
- Soporta formatos `.csv` y `.xlsx`

---

### 2. Clasificación automática del sentimiento

Cada tuit se clasifica mediante RoBERTuito en:

- `POS` (positivo)
- `NEG` (negativo)
- `NEU` (neutral)

Para cada observación se almacenan:

- la etiqueta predicha
- la distribución completa de probabilidades
- el puntaje de confianza (probabilidad de la clase asignada)

Los resultados se guardan en un archivo intermedio para análisis posteriores.

---

### 3. Distribución descriptiva de sentimientos

El script calcula:

- conteos absolutos por clase de sentimiento
- porcentajes relativos
- ejemplos aleatorios de textos por categoría (opcional)

Este paso ofrece una primera exploración de la distribución de polaridad del corpus.

---

### 4. Análisis de confianza y ambigüedad

A partir de las probabilidades predichas, se construye una **clasificación según nivel de confianza**:

- `practicamente_al_azar` (confianza < 0.33)
- `sospechoso` (0.33 ≤ confianza < 0.40)
- `ambiguedad_moderada` (0.40 ≤ confianza < 0.60)
- `confiable` (confianza ≥ 0.60)

Esto permite identificar:

- predicciones de baja certeza
- tuits potencialmente ambiguos o contextuales
- límites del análisis automático de sentimiento

---

### 5. Comparación entre clasificación manual y automatizada

Para evaluar el comportamiento del sistema automático, se realiza una **clasificación manual** de un subconjunto de tuits.

Luego se comparan:

- las etiquetas manuales (`Manual`)
- las etiquetas generadas por RoBERTuito (`RoBERTuito`)

Se calculan:

- cantidad total de coincidencias
- cantidad de desacuerdos
- porcentaje de coincidencia
- ejemplos de casos no coincidentes

Esta comparación funciona como un **control de coherencia y funcionamiento** del proceso automatizado, no como una validación formal del modelo.

---

## Notas metodológicas

- La polarización se operacionaliza a través de la **polaridad del sentimiento**, no mediante la detección directa de posiciones ideológicas.
- Los resultados deben interpretarse como **indicadores exploratorios**, no como clasificaciones definitivas.
- El pipeline es sensible a:
  - ironía y sarcasmo
  - referencias contextuales implícitas
  - sentimientos mixtos o ambivalentes

---

## Reproducibilidad

- Todos los scripts son modulares y reutilizables.
- El pipeline puede aplicarse a cualquier dataset de tuits en español con adaptaciones mínimas.
- No existen dependencias rígidas con datasets específicos.

---

## Dependencias

Principales librerías utilizadas:

- `pysentimiento`
- `pandas`
- `openpyxl`
- `nltk`

---
