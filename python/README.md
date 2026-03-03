# 📊 Retail Sales EDA — Python

Análisis exploratorio de datos (EDA) sobre un dataset de ventas retail con 1,000 registros usando Python.

## 🛠️ Herramientas
- Python 3.11
- Pandas
- Matplotlib
- Seaborn

## 📁 Archivos
| Archivo | Descripción |
|--------|-------------|
| `Sales Dataset.csv` | Dataset original — Kaggle |
| `.py` | Script principal del análisis |
| `1_revenue_by_category.png` | Ingresos por categoría |
| `2_revenue_by_gender.png` | Distribución por género |
| `3_monthly_trend.png` | Tendencia mensual de ventas |
| `4_age_by_category.png` | Distribución de edad por categoría |
| `5_correlation_matrix.png` | Matriz de correlación |

## 🔍 Hallazgos principales
- **Electronics** lidera en ingresos con $156,905
- **Female** genera el 51.1% de los ingresos totales
- **Mayo** es el mes con más ventas ($53K) y **Septiembre** el más bajo ($24K)
- **Price per Unit** y **Total Amount** tienen correlación de 0.85 — el precio es el factor más determinante en los ingresos
- Las tres categorías tienen un perfil de edad similar (18-65 años)

## 🚀 Cómo ejecutar
1. Instala las dependencias: `pip install pandas matplotlib seaborn`
2. Coloca `Sales Dataset.csv` en la misma carpeta
3. Ejecuta el script: `python .py`

## 👤 Autor
**Kevin Arrieta**
Analista de Datos | SQL · Power BI · Python