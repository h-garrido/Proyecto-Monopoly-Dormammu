# Proyecto Monopoly-Dormammu - Análisis de Machine Learning

## Descripción del Proyecto

El banco Monopoly, con una larga trayectoria en el mercado chileno, ha sido recientemente adquirido por la entidad financiera internacional Dormammu. Este proyecto consiste en el análisis exhaustivo de la base de clientes de Monopoly para comprender los hábitos financieros de esta nueva clientela y diseñar estrategias personalizadas que permitan una integración exitosa al ecosistema de Dormammu.

## Objetivos

- Analizar datos transaccionales de una muestra representativa de clientes de Monopoly
- Identificar patrones de consumo, preferencias y necesidades financieras
- Predecir comportamientos financieros en clientes que utilizan productos de crédito
- Generar insights valiosos para diseñar ofertas de productos y servicios a medida

## Estructura del Proyecto

### Notebooks de Análisis
- **[EV1 - Machine Learning.ipynb]** - Análisis exploratorio inicial y preparación de datos
- **[EV1 - Machine Learning.pdf]** - Documento con el Notebook ejecutado en su totalidad
- **[EV2 - Machine Learning.ipynb]** - Desarrollo y entrenamiento de modelos de machine learning
- **[EV3 - Machine Learning.ipynb]** - Evaluación avanzada de modelos y optimización

### Modelos Entrenados
- **best_random_forest_regressor.pkl** - Modelo de Random Forest para regresión (predicción de gastos)
- **best_xgboost_classifier.pkl** - Modelo XGBoost para clasificación (predicción de cantidad de tarjetas)

### Aplicación Web
- **Entorno Virtual/app.py** - Aplicación Streamlit para predicciones interactivas
- **Entorno Virtual/README.txt** - Instrucciones de instalación y ejecución

### Dataset
- **Link Dataset Monopoly - Kaggle.txt** - Enlace al dataset original en Kaggle
- Dataset: [Base Clientes Monopoly](https://www.kaggle.com/datasets/sebgallardog/base-clientes-monopoly)

## Variables Analizadas

El análisis se enfoca en variables como:
- Número de tarjetas de crédito (TC)
- Facturación mensual en compras nacionales (FacCN_mensual)
- Facturación mensual en compras internacionales (FacCI_mensual)
- Uso del cupo de crédito (CUPO_L1, CUPO_MX)
- Variables demográficas (edad, región, sexo, renta)

## Instalación y Uso

### Requisitos
- Python 3.x
- Jupyter Notebook
- Streamlit (para la aplicación web)

### Ejecución de la Aplicación Web
1. Instalar Streamlit: `pip install streamlit`
2. Verificar instalación: `streamlit hello`
3. Ejecutar la aplicación: `streamlit run "Entorno Virtual/app.py"`

### Notebooks
Los notebooks están listos para ejecutar y contienen todo el análisis de datos, desde la exploración inicial hasta la implementación de modelos avanzados de machine learning.

## Resultados

El proyecto incluye modelos entrenados capaces de:
- Predecir gastos mensuales de clientes con tarjetas de crédito
- Clasificar clientes según la cantidad de tarjetas de crédito que pueden manejar
- Proporcionar insights para estrategias de negocio personalizadas
