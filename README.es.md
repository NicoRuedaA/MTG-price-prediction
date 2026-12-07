![Logo del Proyecto](images/title.png)

# 🧙‍♂️ Magic: The Gathering - Predicción de Precios y Análisis de Mercado

🌍 _Lee en otros idiomas: [English](README.md) | [Español](README.es.md)_

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange.svg)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)](https://github.com/NicoRuedaA/MTG-price-prediction)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📌 Visión General

Este proyecto aplica técnicas de Machine Learning y Análisis Exploratorio de Datos (EDA) para comprobar hasta qué punto se puede predecir el precio de una carta de **Magic: The Gathering** a partir de sus estadísticas de juego. Utilizando la API Bulk Data oficial de Scryfall, el cuaderno extrae, limpia y analiza **112.632 cartas** (filtradas a **19.952 criaturas**) para medir cómo influyen atributos como coste de maná, fuerza, resistencia, rareza y longitud del texto en el valor de mercado.

## 🎯 Objetivos del Proyecto

1. **Predicción de Precios:** Entrenar un modelo de Bosque Aleatorio (`RandomForestRegressor`) para estimar el precio de cartas a partir de sus características.
2. **Tratamiento de Outliers:** Demostrar cómo el mercado de coleccionismo (cartas > 30 $) distorsiona la regresión y evaluar el recorte de dominio.
3. **Reducción de Dimensionalidad:** Utilizar **PCA** y **t-SNE** para visualizar el mercado en 2D y 3D, descubriendo nichos y agrupaciones de cartas.

## 📊 Resultados Clave

Separar las cartas de coleccionista (ruido) de las cartas jugables estándar reduce notablemente el error, a la vez que deja ver el límite real de predecir precios solo con estadísticas:

- **Modelo Base (Todo el mercado):** Incapaz de generalizar debido a los valores atípicos de coleccionismo (**MAE: 3,65 $**).
- **Modelo Recortado (Cartas ≤ 30 $):** Reduce el Error Absoluto Medio a **1,11 $** (**R²: 0,22**). Las estadísticas aportan señal en el mercado estándar, aunque la mayor parte del precio sigue dependiendo de la escasez, el arte, las reediciones y la demanda competitiva.

![Comparativa de Modelos](images/comparativa_filtrado.png)

## 🧠 Arquitectura y Flujo de Datos

1. **Extracción:** Conexión directa a la API Bulk Data de Scryfall (sin necesidad de incluir datasets pesados en el repositorio).
2. **Feature Engineering:** Codificación de arrays de colores, cálculo de longitud de `oracle_text` y mapeo numérico de rarezas.
3. **Modelado:** `RandomForestRegressor` con `SimpleImputer` y `StandardScaler`.
4. **Interpretabilidad:** Análisis de componentes principales (mapa de calor de PCA Loadings) y agrupación no lineal con t-SNE.

![Visualización PCA / t-SNE](images/t-sne.png)

## 📁 Estructura del Repositorio

```text
MTG-price-prediction/
├── images/                                         # Gráficos generados en el EDA y evaluación
├── notebook/
│   └── Scikit_learn_Magic_The_Gathering.ipynb      # Cuaderno principal con código y análisis
├── .gitignore                                      # Archivos ignorados por Git
├── LICENSE                                         # Licencia MIT
├── requirements.txt                                # Dependencias de Python
├── README.md                                       # Documentación del proyecto (Inglés)
└── README.es.md                                    # Documentación del proyecto (Español)
```

## 🚀 Cómo Ejecutar este Proyecto

1. Clona el repositorio:

   ```bash
   git clone https://github.com/NicoRuedaA/MTG-price-prediction.git
   cd MTG-price-prediction
   ```

2. Instala las dependencias necesarias:

   ```bash
   pip install -r requirements.txt
   ```

3. Abre el Jupyter Notebook:

   ```bash
   jupyter notebook notebook/Scikit_learn_Magic_The_Gathering.ipynb
   ```

> **Nota:** En la primera ejecución, el cuaderno se conecta directamente a la API de Scryfall para trabajar con datos actualizados del mercado.

## 🛠️ Tecnologías Utilizadas

- **Manipulación de Datos:** `pandas`, `numpy`, `requests`
- **Machine Learning:** `scikit-learn` (`RandomForestRegressor`, `PCA`, `TSNE`, `SimpleImputer`, `StandardScaler`)
- **Visualización:** `matplotlib`, `seaborn`, `plotly` (gráficos interactivos en 3D)

## 📄 Licencia

Este proyecto está distribuido bajo la [Licencia MIT](LICENSE).

---

**Desarrollado por Nicolás Rueda** — [Portfolio](https://nicorueda.dev/#herramientas)
