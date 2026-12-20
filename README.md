# Predicción de renuncia de empleados con aprendizaje supervisado

Actividad complementaria de Aprendizaje Supervisado, Unidad 3: Máquinas que aprenden.
Base de Conocimiento, Software 7.º semestre, Paralelo 1, ESPOCH.

**Autor:** Sebastián Josué Yambay Chonillo (7432)
**Docente:** Ing. Isaac Torres

## Contenido

| Archivo | Descripción |
|---|---|
| `Tarea1_Prediccion_Renuncias.ipynb` | Notebook con la generación del dataset, el análisis exploratorio, el entrenamiento y la comparación de modelos, y la optimización con GridSearchCV |
| `dataset_renuncias.csv` | Dataset simulado de 1 500 empleados (semilla 42) |
| `figuras/` | Gráficos usados en el informe |

## Resumen

Se simuló una empresa de 1 500 empleados siguiendo una cadena causal
(edad → antigüedad → puesto → salario → condiciones de trabajo → satisfacción → renuncia).
Se compararon Regresión Logística, Random Forest y Gradient Boosting con validación cruzada.
El modelo recomendado es **Gradient Boosting optimizado** con GridSearchCV
(F1 = 0.635 y AUC = 0.857 en el conjunto de prueba).

## Cómo ejecutar

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook Tarea1_Prediccion_Renuncias.ipynb
```

También se puede abrir en Google Colab.

## Video demostrativo

[Ver video](https://liveespochedu-my.sharepoint.com/:v:/g/personal/sebastian_yambay_espoch_edu_ec/IQCdISfCR1-aTr2qKqTmE0zcAVKSyx5zIwKKPMhUGsQVwh8?e=V9OdQO)
