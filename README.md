# 📊 Proyecto 7: Explorando Drivers de Comportamiento en NovaRetail+

## Descripción del proyecto

NovaRetail+ es una plataforma de comercio electrónico en Latinoamérica que busca comprender qué factores del comportamiento de sus clientes están más asociados con el ingreso anual generado para la empresa.

El objetivo de este proyecto es realizar un análisis exploratorio y correlacional para identificar relaciones entre variables de comportamiento del cliente e ingreso anual, proporcionando hallazgos que sirvan como apoyo para la toma de decisiones del equipo de Crecimiento y Retención.

> ⚠️ Este análisis es correlacional y no causal. Los resultados identifican asociaciones estadísticas, pero no demuestran relaciones de causa y efecto.

---

## Objetivos

- Analizar la calidad y estructura del dataset.
- Explorar la distribución de variables numéricas, categóricas y binarias.
- Identificar asociaciones entre variables de comportamiento e ingreso anual.
- Aplicar métodos de correlación adecuados según el tipo de variables.
- Generar visualizaciones que faciliten la interpretación de los resultados.
- Traducir los hallazgos estadísticos en implicaciones de negocio.

---

## Dataset utilizado

**Archivo:** `novaretail_comportamiento_clientes_2024.csv`

### Características generales

- 15,000 registros
- 12 variables
- Sin valores nulos
- Información de comportamiento, satisfacción, membresías y generación de ingresos de clientes.

### Variables principales

| Variable | Descripción |
|-----------|-------------|
| id_cliente | Identificador único del cliente |
| edad | Edad del cliente |
| nivel_ingreso | Ingreso anual estimado del cliente |
| visitas_mes | Número de visitas mensuales |
| compras_mes | Número de compras mensuales |
| gasto_publicidad_dirigida | Inversión publicitaria asignada |
| satisfaccion | Nivel de satisfacción (1-5) |
| miembro_premium | Cliente premium (0/1) |
| abandono | Indicador de abandono (0/1) |
| tipo_dispositivo | Dispositivo utilizado |
| region | Región geográfica |
| ingreso_anual | Ingreso anual generado para la empresa (variable objetivo) |

---

## Herramientas utilizadas

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

---

## Metodología

El análisis se desarrolló en las siguientes etapas:

### 1. Exploración inicial

- Revisión de dimensiones del dataset.
- Validación de tipos de datos.
- Estadísticas descriptivas.
- Identificación de variables numéricas, categóricas y binarias.

### 2. Calidad de datos

- Verificación de valores faltantes.
- Análisis de valores únicos.
- Validación de rangos razonables.

### 3. Análisis exploratorio (EDA)

- Distribuciones de variables numéricas.
- Análisis de variables categóricas.
- Detección visual de patrones y posibles outliers.

### 4. Análisis correlacional

Se aplicaron distintas métricas dependiendo del tipo de variables:

| Tipo de variables | Método |
|------------------|---------|
| Numérica vs Numérica | Pearson y Spearman |
| Binaria vs Numérica | Correlación Punto-Biserial |
| Categórica vs Categórica | V de Cramér |

### 5. Visualización de resultados

- Heatmaps de correlación.
- Scatterplots.
- Matrices de asociación.
- Análisis visual de pares de variables relevantes.

### 6. Interpretación de hallazgos

- Evaluación de asociaciones fuertes, moderadas y débiles.
- Discusión de limitaciones.
- Implicaciones de negocio.

---

## Principales hallazgos

- **compras_mes** presenta la asociación positiva más fuerte con **ingreso_anual**.
- **visitas_mes** muestra una relación positiva moderada con la generación de ingresos.
- Variables como satisfacción, membresía premium y publicidad presentan asociaciones de menor magnitud.
- El comportamiento transaccional del cliente parece ser un mejor indicador del ingreso generado que las variables demográficas.

---

## Estructura del repositorio

```text
Proyecto-7-Explorando-drivers-de-comportamiento-en-NovaRetail-/
│
├── S8 Student Version-Project-NovaRetail.ipynb
├── novaretail_comportamiento_clientes_2024.csv
├── README.md
└── images/
