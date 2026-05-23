# 🤖 Predicción de Precios con Machine Learning · Python Portfolio Project

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-3D4CB?style=flat-square&logo=plotly&logoColor=white)
![JupyterLab](https://img.shields.io/badge/JupyterLab-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

> Continuación del proyecto [Análisis Financiero de Mercados](https://github.com/srominatripodi-dev/financial-analysis-portfolio) — mismos activos, ahora con Machine Learning para predecir precios.

---

## 🎯 ¿De qué trata este proyecto?

Entrenamos y comparamos **3 modelos de Machine Learning** para predecir el precio del día siguiente de AAPL, usando features técnicas construidas a partir de datos históricos de precios.

---

## 📊 Modelos comparados

| Modelo | MAE | RMSE | R² |
|--------|-----|------|----|
| **Regresión Lineal** | 4.79 | 5.76 | 0.81 ✅ |
| Random Forest | 13.76 | 18.44 | -0.93 |
| Gradient Boosting | 13.91 | 18.69 | -0.98 |

**Conclusión:** La Regresión Lineal supera a los modelos más complejos — los precios financieros en horizontes cortos tienen alta correlación con el día anterior, y los modelos complejos sobreajustan al training set.

---

## 🔧 Features de entrada

```
retorno_1d / 5d / 20d   → Retornos en distintos horizontes
media_5d / 20d          → Medias móviles
std_5d / 20d            → Volatilidad rolling
momentum                → Diferencia de precio con hace 10 días
```

---

## 📈 Visualizaciones incluidas

| # | Gráfico |
|---|---------|
| 1 | Predicciones vs Precio Real (3 modelos) |
| 2 | Comparación de métricas MAE, RMSE, R² |
| 3 | Importancia de variables — Random Forest |
| 4 | Análisis de errores de predicción |

---

## 🛠️ Stack Tecnológico

```
scikit-learn  → modelos de ML y métricas
pandas        → manipulación de datos
numpy         → cálculos numéricos
plotly        → visualizaciones interactivas
jupyterlab    → entorno de desarrollo
```

---

## 🚀 Instalación y uso

```bash
git clone https://github.com/srominatripodi-dev/ml-prediccion-financiera.git
cd ml-prediccion-financiera
pip install pandas numpy plotly scikit-learn jupyterlab
jupyter lab
```

Abrir `ml_prediccion_financiera.ipynb` y ejecutar todas las celdas.

---

## 📁 Estructura del proyecto

```
📦 ml-prediccion-financiera
 ┣ 📓 ml_prediccion_financiera.ipynb   ← Notebook principal
 ┣ 📄 README.md                        ← Este archivo
 ┗ 📄 LICENSE
```

---

## 🔮 Próximos pasos

- Incorporar datos reales via `yfinance`
- Probar modelos de series temporales (LSTM, ARIMA)
- Agregar features macroeconómicas (VIX, tasas de interés)

---

## 👤 Autor

**Romina Tripodi**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/tu-perfil)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github)](https://github.com/srominatripodi-dev)

---

## 📝 Licencia

MIT © 2024

> ⚠️ Este análisis es con fines educativos. No constituye asesoramiento financiero.
