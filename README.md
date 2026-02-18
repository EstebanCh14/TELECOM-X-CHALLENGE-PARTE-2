# 📊 Predicción de Cancelación de Clientes (Churn Prediction)

## 📌 Descripción del Proyecto

Este proyecto tiene como objetivo analizar y predecir la cancelación de clientes (*churn*) utilizando técnicas de Machine Learning. A través del análisis exploratorio, modelado predictivo y evaluación de métricas, se identifican los factores más relevantes que influyen en la decisión de abandono del servicio.

El enfoque combina interpretación estadística y rendimiento predictivo para transformar datos históricos en información accionable que permita diseñar estrategias de retención.

---

## 🎯 Objetivos

* Analizar las variables que influyen en la cancelación de clientes.
* Construir modelos predictivos para identificar clientes en riesgo.
* Evaluar el rendimiento de distintos algoritmos.
* Identificar las variables más importantes en la predicción.
* Proponer estrategias de retención basadas en evidencia cuantitativa.

---

## 🧠 Metodología

### 1️⃣ Preparación de Datos

* Eliminación de variables irrelevantes (ej. `customerID`)
* Codificación de variables categóricas (One-Hot Encoding)
* Análisis de balance de clases
* División del dataset:

  * 80% entrenamiento
  * 20% prueba

---

### 2️⃣ Análisis Exploratorio

Se analizaron patrones entre variables clave y la cancelación mediante:

* Matriz de correlación (heatmap)
* Boxplots
* Scatter plots

Principales hallazgos preliminares:

* Clientes con bajo *tenure* presentan mayor probabilidad de cancelación.
* Contratos mensuales están altamente asociados al churn.
* Menor gasto acumulado se relaciona con mayor abandono.

---

### 3️⃣ Modelos Implementados

Se seleccionaron modelos que no requieren normalización:

* 🌳 Decision Tree
* 🌲 Random Forest

---

## 📊 Métricas de Evaluación

Los modelos fueron evaluados utilizando:

* Exactitud (Accuracy)
* Precisión (Precision)
* Recall
* F1-Score
* Matriz de Confusión

En problemas de churn se prioriza especialmente:

* **Recall** → para detectar clientes que realmente cancelarán.
* **F1-Score** → equilibrio entre precisión y recall.

---

## 🏆 Resultados

* **Random Forest** presentó mejor desempeño general.
* Decision Tree mostró mayor riesgo de overfitting.
* Random Forest logró mejor equilibrio entre precisión y capacidad de generalización.

---

## 🔎 Variables Más Relevantes

Según la importancia de variables del modelo:

1. Tipo de contrato (Month-to-Month)
2. Tiempo de permanencia (Tenure)
3. Cargos mensuales
4. Gasto total acumulado
5. Tipo de servicio de internet

Estos factores explican gran parte del comportamiento de cancelación.

---

## 💡 Estrategias de Retención Propuestas

* Incentivar contratos a largo plazo.
* Programas de fidelización para clientes nuevos.
* Seguimiento temprano de clientes con bajo tenure.
* Ofertas personalizadas según nivel de gasto.
* Intervenciones proactivas en segmentos de alto riesgo.

---

## ⚙️ Tecnologías Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📌 Conclusión

El proyecto demuestra que la cancelación de clientes puede predecirse con alto grado de precisión mediante modelos basados en árboles. Además de ofrecer capacidad predictiva, el análisis permite comprender los factores que impulsan el churn, facilitando decisiones estratégicas orientadas a la retención y maximización del valor del cliente.
