# Proyecto ML SDP – Inventario, flota y mantenimiento

## Objetivo
Integrar inventario de repuestos, flota y reportes de mantenimiento; analizar niveles de stock; comparar Random Forest y XGBoost; registrar experimentos con MLflow y exponer predicciones mediante Flask.

## Advertencia metodológica
Los archivos disponibles contienen un corte de inventario al 26/11/2026, la relación de flota y reportes de actividades. **No se recibió Kardex ni historial de salidas con fecha, código SKU y cantidad consumida.** Por ello, el modelo predice el número mensual de actividades por sistema como **proxy operativo**. No predice unidades de consumo por repuesto y no debe utilizarse directamente para emitir órdenes de compra. Para demanda real por SKU se necesita el Kardex.

## Instalación en Windows PowerShell
Abrir PowerShell dentro de la carpeta `Proyecto_ML_SDP`:
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```
Si PowerShell bloquea la activación:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## Ejecución en tres terminales
**Terminal 1 – MLflow, puerto 9090:**
```powershell
mlflow server --host 127.0.0.1 --port 9090 --backend-store-uri sqlite:///mlflow.db --default-artifact-root ./mlartifacts
```
Mantener la terminal abierta y visitar `http://127.0.0.1:9090`.

**Terminal 2 – entrenamiento:**
```powershell
python src/train.py --tracking-uri http://127.0.0.1:9090
```
Sin MLflow:
```powershell
python src/train.py --skip-mlflow
```

**Terminal 3 – API Flask, puerto 5000:**
```powershell
python src/app.py
```
Probar `http://127.0.0.1:5000/health` y `http://127.0.0.1:5000/forecast`.

## Prueba de POST /predict
En PowerShell, cree un objeto con `system`, `history` (tres conteos mensuales consecutivos) y `target_month`, conviértalo con `ConvertTo-Json` y envíelo con `Invoke-RestMethod` a `http://127.0.0.1:5000/predict`. Los valores de historial deben corresponder al sistema y meses reales; no use valores de ejemplo para decisiones operativas.

## Notebook
Desde la raíz:
```powershell
jupyter lab
```
Abrir `notebooks/Proyecto_ML_SDP_Analisis_y_ML.ipynb` y ejecutar todas las celdas.

## Interpretación
- **MAE:** error absoluto medio en número de eventos. Menor es mejor.
- **RMSE:** penaliza más los errores grandes. Menor es mejor.
- **R²:** variabilidad explicada; puede ser negativo.
- **WAPE:** error absoluto agregado dividido entre el total observado. Menor es mejor.
- **EVENTOS_ESTIMADOS_PROXY:** eventos de mantenimiento estimados, no piezas ni unidades.
- **STOCK_BAJO_MINIMO:** alerta si el stock de una fila es menor al mínimo configurado.
- **CANTIDAD_SUGERIDA_HASTA_MAX:** cálculo orientativo, no orden de compra. Revisar lead time, criticidad, política de almacén y stock consolidado.

## Estructura
`data/raw/` fuentes; `data/processed/` datos depurados; `data/operacion_sdp.sqlite` base SQLite; `notebooks/` notebook; `src/train.py` entrenamiento; `src/app.py` API; `artifacts/` modelo; `reports/` resultados, gráficos e informe; `sql/` consultas.
