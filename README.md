# Implementación de Regresión Lineal Simple desde Cero

Este repositorio contiene una implementación analítica de un modelo de Regresión Lineal Simple programado puramente en Python (utilizando `pandas`, `numpy` y `matplotlib`). A diferencia de utilizar librerías preconstruidas, este proyecto resuelve el ajuste de la recta calculando los coeficientes matemáticos a través del método de Mínimos Cuadrados Ordinarios.

## 📌 Descripción del Proyecto

El script procesa un conjunto de datos (por defecto `dataset_consumo_kwh_vs_m2.csv`), e interactúa con el usuario para definir dinámicamente la partición de los datos de entrenamiento y prueba. Además, permite seleccionar por consola cuál será la variable predictora (independiente) y cuál la variable objetivo (dependiente).

Una vez definidos los parámetros, el algoritmo calcula el intercepto y la pendiente de la recta, evalúa la precisión del modelo mediante el coeficiente de determinación ($R^2$), despliega una gráfica comparativa y genera una tabla con el margen de error entre los valores reales y los estimados.

## 🎯 ¿Por qué se hizo?

Este algoritmo fue desarrollado con el objetivo de:
* **Exploración algorítmica profunda ("Caja Blanca"):** Para dominar las bases del machine learning, es vital entender las matemáticas subyacentes antes de abstraerlas. Este proyecto desglosa el cálculo de varianzas y covarianzas paso a paso.
* **Interactividad:** El código está diseñado para ser flexible, permitiendo decidir en tiempo de ejecución cómo se divide el modelo y qué variables analizar.
* **Validación estadística directa:** Calcula manualmente la variación total explicada por el modelo (SST y SSE) para obtener un $R^2$ real sin depender del submódulo de métricas de paquetes externos.

## ⚙️ Cómo Funciona

El código sigue un flujo de 5 etapas principales:

1. **Preprocesamiento Interactivo (`read_file_split_data`):** Carga los datos y a través de un ciclo solicita el porcentaje de partición para entrenamiento (ej. 80%) y la selección de variables `X` e `Y` según las columnas disponibles.
2. **Cálculo de Coeficientes (`calculate_intersect_slope`):** Utiliza las sumatorias de las desviaciones respecto a la media para encontrar la pendiente ($b$) y el intercepto ($a$) que minimizan el error cuadrático.
3. **Evaluación Estadística (`r_square`):** Calcula el coeficiente $R^2$ sumando los cuadrados totales (SST) frente a la suma de los cuadrados de los errores (SSE).
4. **Visualización (`plot_data`):** Emplea `matplotlib` para renderizar un diagrama de dispersión superponiendo la recta de regresión calculada sobre el conjunto de datos reales.
5. **Inferencia y Resultados (`evaluate_data`):** Aplica el modelo generado a los datos de prueba (`x_test`) y tabula los resultados en consola comparando `Y_estimada` frente a `Y_esperada`.

## ⚖️ Pros y Contras

### ✅ Pros
* **Transparencia Matemática:** Excelente para la auditoría y fines educativos; cada paso del cálculo de Mínimos Cuadrados es visible y trazable.
* **Libre de Dependencias Centrales:** La lógica central de entrenamiento y cálculo de métricas no requiere `scikit-learn` (solo se utiliza para el particionamiento de datos), lo que hace que el núcleo matemático sea muy ligero y fácil de portar al desarrollo de arquitecturas de firmware.
* **Validación Visual Inmediata:** La integración gráfica nativa facilita la interpretación de la tendencia general y los valores atípicos.

### ❌ Contras
* **Limitado a Regresión Simple:** La arquitectura actual solo soporta una variable predictora. No es escalable a Regresión Lineal Múltiple sin reescribir la lógica hacia operaciones con álgebra matricial.
* **Eficiencia de Iteración:** El cálculo iterativo de las sumatorias (mediante el ciclo `for` a través de los índices de la serie) no aprovecha el procesamiento altamente paralelizado de las operaciones vectorizadas de NumPy, lo cual incrementa el tiempo de ejecución en conjuntos de datos muy pesados.

## 🚀 Uso y Ejecución

**Requisitos:**
* Python 3.x
* `numpy`, `pandas`, `matplotlib`, `scikit-learn` (solo para partición)

**Pasos:**
1. Asegúrate de que el dataset CSV (ej. `dataset_consumo_kwh_vs_m2.csv`) esté en la ruta referenciada por el script.
2. Ejecuta el archivo principal.
3. Introduce el porcentaje numérico de entrenamiento cuando se te solicite (ej. `80`).
4. Selecciona la variable predictora (ej. `1` o `2` dependiendo de las opciones de las columnas impresas).
5. Se abrirá la gráfica de resultados. Al cerrar la ventana, el programa desplegará la tabla de evaluación final en la consola.

---
*Desarrollado por Leonel León-Gutiérrez como parte del portafolio analítico para el modelado matemático en Ciencias en Bioingeniería y Cómputo Inteligente.*