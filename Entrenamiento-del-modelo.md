# 🤖 Entrenamiento del modelo

Se utiliza un **Random Forest Classifier** optimizado.

## Pipeline
- Transformaciones de datos con `ColumnTransformer`.
- Entrenamiento del modelo.
- Validación con métricas estándar (accuracy, recall, precision, AUC).

## Serialización
El pipeline final se guarda en:
```
models/pipeline_final.pkl
```

## Hiperparámetros principales
- Número de árboles: 300
- Máxima profundidad: 15
- Random state: 42

➡️ Siguiente: [Aplicación Streamlit](Aplicación-Streamlit)  
⬅️ Anterior: [Preprocesamiento](Preprocesamiento) | [Home](Home)
