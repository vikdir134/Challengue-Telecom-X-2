# Challengue-Telecom-X-2

# Telecom X2 — Predicción de Churn (Machine Learning)

## Descripción
Este proyecto desarrolla un pipeline de **Machine Learning** para predecir la **cancelación de clientes (Churn)** en una empresa de telecomunicaciones.  
Incluye preprocesamiento, codificación de variables categóricas, manejo de desbalance de clases (opcional), entrenamiento de modelos y evaluación con métricas.

---

## Objetivo
Construir modelos predictivos que permitan identificar clientes con mayor probabilidad de churn para **anticipar acciones de retención**.

---

## Dataset
El archivo de trabajo es un dataset ya tratado previamente:

- `datos_tratados.csv` (7032 registros)
- Variable objetivo: `churn` (0 = permanece, 1 = cancela)
- Variables demográficas, de servicios, contrato, método de pago y cargos (`cargo_mensual`, `cargo_total`, etc.)

---

## Estructura del repositorio (sugerida)
```

.
├── README.md
├── Challengue Telecom X - 2.ipynb
├── datos_tratados.csv
└── images/
    ├── corr_heatmap.png
    ├── boxplot_antiguedad_churn.png
    ├── importancia_lr.png
    └── importancia_rf.png


````

---

## Proceso (pipeline)
1. **Carga del dataset** (`datos_tratados.csv`)
2. **Eliminación de columnas irrelevantes** (ej. `id_cliente`) y columnas redundantes si aplica
3. **Encoding (One-Hot Encoding)** de variables categóricas (`object`)
4. **Verificación del desbalance de clases**
   - churn=1 ≈ 26.6%, churn=0 ≈ 73.4% (desbalance moderado)
5. **Balanceo opcional**
   - `class_weight="balanced"` (sin alterar datos)
   - SMOTE aplicado **solo en train** (opcional)
6. **Normalización / estandarización**
   - Para modelos sensibles a escala (Regresión Logística)
   - No necesaria en modelos tipo árbol (Random Forest)
7. **Modelado**
   - Regresión Logística (con escalado)
   - Random Forest (sin escalado)
8. **Evaluación**
   - Accuracy, Precision, Recall, F1-score
   - Matriz de confusión
9. **Interpretación**
   - Coeficientes en Regresión Logística
   - Importancia de variables en Random Forest

---

## Resultados principales
Se compararon dos modelos:

| Modelo | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Regresión Logística | 0.745 | 0.513 | **0.794** | **0.623** |
| Random Forest | **0.790** | **0.644** | 0.465 | 0.540 |

**Conclusión:** se selecciona **Regresión Logística** como modelo principal por su **Recall y F1 más altos**, lo cual es más adecuado para retención (identificar la mayor cantidad posible de clientes en riesgo).

---

## Variables más influyentes (resumen)
Los factores más asociados al churn según EDA + modelos:
- **Tipo de contrato** (month-to-month ↑ churn; contratos 1–2 años ↓ churn)
- **Antigüedad del cliente** (más antigüedad ↓ churn)
- **Método de pago** (cheque electrónico ↑ churn; pagos automáticos ↓ churn)
- **Cargos** (`cargo_mensual`, `cargo_total`)
- **Tipo de internet** (Fiber optic asociado a mayor churn en el modelo)
- Servicios adicionales (soporte técnico / seguridad online influyen en retención)

---

## Visualizaciones
- Matriz de correlación  
  ![Heatmap](images/corr_heatmap.png)

- Boxplot de antigüedad vs churn  
  ![Antiguedad vs churn](images/boxplot_antiguedad_churn.png)

- Importancia de variables (LR / RF)  
  ![Importancia LR](images/importancia_lr.png)  
  ![Importancia RF](images/imagesimportancia_rf.png)

---

## Cómo ejecutar
### Opción A: Google Colab
1. Abre el notebook: `notebook/TelecomX2_Churn_Prediccion.ipynb`
2. Sube `data/datos_tratados.csv` o monta Drive
3. Ejecuta las celdas en orden

### Opción B: Local (opcional)
```bash
pip install pandas numpy matplotlib scikit-learn imbalanced-learn
````

---

## Dependencias

* pandas
* numpy
* matplotlib
* scikit-learn
* imbalanced-learn (solo si usas SMOTE)

---

## Autor

**Víctor Antonio Abrahan Camargo Chuchon**

* Email: [victorcamargoch133@gmail.com](mailto:victorcamargoch133@gmail.com)
* GitHub: [https://github.com/vikdir134](https://github.com/vikdir134)
* LinkedIn: [https://www.linkedin.com/in/victorcamargoch](https://www.linkedin.com/in/victorcamargoch)

---

## Agradecimientos

Agradezco al programa **ONE (Oracle Next Education)** y a **Alura Latam** por la formación y recursos que hicieron posible este proyecto.

---

```

Si quieres, te lo adapto para que quede más “reclutador” (más corto y con bullets) o más “técnico” (con detalles del pipeline y parámetros).
```
