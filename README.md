# Proyecto de Predicción de Churn en Telecomunicaciones

## Descripción
Este proyecto utiliza datos de clientes de telecomunicaciones para predecir qué clientes podrían cancelar su servicio (churn). Incluye análisis de datos, modelos de machine learning y recomendaciones para retener clientes.

## Tecnologías usadas
- Python
- Pandas y NumPy para datos
- Scikit-learn para modelos
- Matplotlib y Seaborn para gráficos

## Resultados principales

### Rendimiento de modelos
| Modelo          | Exactitud | Recall | F1-Score |
|-----------------|-----------|--------|----------|
| Regresión Logística | 0.75      | 0.81   | 0.63     |
| Random Forest   | 0.78      | 0.60   | 0.59     |
| KNN             | 0.72      | 0.69   | 0.56     |
| SVM             | 0.75      | 0.59   | 0.55     |

### Factores que aumentan el churn
1. Contratos mensuales
2. Ser cliente nuevo (menos de 6 meses)
3. Pagar con cheque electrónico
4. Tener facturas mensuales altas

## Cómo usar
1. Instalar Python 3.9+ y las librerías necesarias
2. Ejecutar los notebooks en este orden:
   - Análisis de datos
   - Modelos de machine learning
   - Resultados y conclusiones

## Recomendaciones
- Ofrecer descuentos por contratos anuales
- Programas de fidelidad para clientes nuevos
- Incentivos por pagos automáticos
- Paquetes combinados para reducir costos

## Licencia
MIT