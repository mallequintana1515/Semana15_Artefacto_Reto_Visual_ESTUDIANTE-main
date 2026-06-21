# Explicación bloque a bloque

## Bloque 1: Importaciones

Los scripts usan `Path` (de `pathlib`) para trabajar con rutas de archivos de forma compatible en cualquier sistema operativo, `pandas` para leer el CSV y agrupar datos, `matplotlib.pyplot` para crear gráficos, y `subprocess` en la validación para ejecutar scripts automáticamente.

```python
from pathlib import Path
import pandas as pd
import matplotlib.pyplot as plt
import subprocess
import sys
```

## Bloque 2: Rutas del proyecto

La variable `BASE_DIR` identifica la carpeta principal del proyecto usando `Path(__file__).resolve().parent.parent`. Desde ahí se construyen rutas hacia `data/`, `resultados/` y otros archivos.

```python
BASE_DIR = Path(__file__).resolve().parent.parent
DATA_FILE = BASE_DIR / "data" / "produccion_fincas.csv"
REPORT_FILE = BASE_DIR / "resultados" / "reporte_resultados.txt"
GRAPH_FILE = BASE_DIR / "resultados" / "grafico_resultados.png"
```

Trabajar con rutas bien definidas evita errores cuando el proyecto se abre desde otro equipo.

## Bloque 3: Carga de datos

El archivo CSV está en `data/produccion_fincas.csv` con 1260 registros y 9 columnas: `fecha`, `finca`, `zona`, `producto`, `cantidad`, `unidad`, `costo_estimado`, `responsable`, `observacion`.

El script debe leerlo con `pd.read_csv(DATA_FILE)`. **Error común:** usar nombres de columna incorrectos. Antes de agrupar, se recomienda ejecutar `01_explorar_datos.py` para listar las columnas reales.

```python
df = pd.read_csv(DATA_FILE)
```

## Bloque 4: Agrupación de datos

`groupby()` permite agrupar los registros por producto, finca o zona. Después se usa `sum()` o `mean()` para calcular totales o promedios.

**Errores corregidos en este bloque:**
- `df.groupby("producto")["cantidad_total"]` → **Error:** la columna se llama "cantidad", no "cantidad_total"
- `df.groupby("fincas")` → **Error:** la columna se llama "finca" (singular), no "fincas"

Ejemplo correcto:

```python
total_por_producto = df.groupby("producto")["cantidad"].sum().sort_values(ascending=False)
total_por_finca = df.groupby("finca")["cantidad"].sum().sort_values(ascending=False)
promedio_por_zona = df.groupby("zona")["cantidad"].mean().sort_values(ascending=False)
```

## Bloque 5: Reporte de texto

La función `construir_reporte()` convierte los resultados en texto legible combinando líneas con `"\n".join(lineas)`. El reporte incluye:

1. Total producido por producto
2. Total producido por finca (top 8)
3. Promedio de cantidad por zona
4. Interpretación para la presentación

Se guarda en `resultados/reporte_resultados.txt` usando `write_text(encoding="utf-8")`.

```python
OUTPUT_DIR.mkdir(exist_ok=True)
REPORT_FILE.write_text(reporte, encoding="utf-8")
```

## Bloque 6: Gráfico

El gráfico ayuda a comunicar resultados. En esta actividad se usó un gráfico de barras para comparar producción total por producto.

**Errores corregidos en este bloque:**
- `df.groupby("producto")["cantidades"]` → **Error:** la columna se llama "cantidad", no "cantidades"
- `plt.savefig(GRAPH_PATH)` → **Error:** la variable correcta es `GRAPH_FILE`, no `GRAPH_PATH`

Código corregido:

```python
resumen = df.groupby("producto")["cantidad"].sum().sort_values(ascending=False)
plt.figure(figsize=(10, 6))
resumen.plot(kind="bar")
plt.title("Produccion total por producto")
plt.xlabel("Producto")
plt.ylabel("Cantidad total")
plt.tight_layout()
plt.savefig(GRAPH_FILE)
```

## Bloque 7: Verificación del entorno (`00_verificar_entorno.py`)

Este script verifica que Python, pandas y matplotlib estén instalados correctamente. Es el primer paso antes de ejecutar cualquier otro script.

```python
import pandas as pd
print("pandas instalado:", pd.__version__)
import matplotlib
print("matplotlib instalado:", matplotlib.__version__)
```

## Bloque 8: Exploración del CSV (`01_explorar_datos.py`)

Este script lee el archivo CSV y muestra información útil: primeras filas, cantidad de registros, nombres de columnas, productos registrados y fincas registradas. Es fundamental para identificar los nombres correctos de las columnas antes de trabajar con los datos.

## Bloque 9: Validación (`validar_artefacto.py`)

Revisa si los scripts `main.py` y `generar_visual.py` ejecutan sin errores usando `subprocess.run()`, y si existen los archivos finales (`reporte_resultados.txt` y `grafico_resultados.png`). Es una prueba rápida antes de entregar.

```python
result = subprocess.run([sys.executable, str(main_script)], capture_output=True, text=True, timeout=20)
checks.append(("main.py ejecuta sin errores", result.returncode == 0, result.stderr.strip()))
checks.append(("Existe reporte_resultados.txt", REPORT_FILE.exists(), str(REPORT_FILE)))