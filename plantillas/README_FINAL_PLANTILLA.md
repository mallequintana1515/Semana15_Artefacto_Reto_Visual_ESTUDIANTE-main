# Artefacto Semana 15 - README final

## Nombre del proyecto

Semana 15 - Artefacto del entorno: Reto colaborativo con comunicación visual de resultados

## Problema contextual

Una comunidad rural necesita comprender los resultados de producción de varias fincas para tomar decisiones informadas sobre la distribución de recursos, identificación de productos más rentables y planificación de la producción futura.

## Solución propuesta

Se desarrolló un proyecto ejecutable en Python que:
1. Lee datos de producción desde un archivo CSV con 1260 registros
2. Calcula totales por producto, por finca y promedios por zona
3. Genera un reporte de resultados en texto
4. Produce un gráfico de barras para comunicación visual
5. Documenta las pruebas realizadas y los errores corregidos

## Integrantes y roles

| Rol | Integrante | Aporte realizado |
|---|---|---|
| Coordinador/a | Mallerli Quintana | Coordinó la ejecución de los scripts y la organización del proyecto |
| Programador/a | Oralba Franco | Corrigió los errores en `main.py` y `generar_visual.py` |
| Tester o verificador/a | Yesica Velez | Ejecutó las pruebas y documentó los resultados |
| Documentador/a | Mallerli Quintana | Completó la bitácora, el resumen visual y el README |
| Diseñador/a visual | Oralba Franco | Revisó el gráfico generado y propuso mejoras visuales |
| Vocero/a | Yesica Velez | Preparó la interpretación de resultados para la presentación |

## Entorno utilizado

- Python 3.13.14
- pandas 3.0.3
- matplotlib 3.11.0
- Visual Studio Code

## Requisitos

```
pandas>=2.0
matplotlib>=3.7
```

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

Ejecutar en orden:

```bash
python src/00_verificar_entorno.py
python src/01_explorar_datos.py
python src/main.py
python src/generar_visual.py
python src/validar_artefacto.py
```

## Pasos realizados

A continuación se documentan todos los pasos ejecutados durante el desarrollo del reto, incluyendo los errores encontrados y las correcciones aplicadas.

### Paso 1: Verificar el entorno

Se ejecutó el script de verificación para confirmar que Python y las librerías necesarias estuvieran instaladas.

```bash
python src/00_verificar_entorno.py
```

**Resultado:** ✅ Éxito. Python 3.13.14, pandas 3.0.3 y matplotlib 3.11.0 detectados correctamente.

### Paso 2: Explorar los datos

Se ejecutó el script de exploración para conocer la estructura del archivo CSV.

```bash
python src/01_explorar_datos.py
```

**Resultado:** ✅ Éxito. Se identificaron 1260 filas y 9 columnas. Las columnas disponibles son: `fecha`, `finca`, `zona`, `producto`, `cantidad`, `unidad`, `costo_estimado`, `responsable`, `observacion`. Se registraron 4 productos (huevo, yuca, leche, maiz) y 8 fincas (Monte Verde, El Progreso, Buenos Aires, La Union, La Esperanza, Santa Clara, La Rivera, El Porvenir).

### Paso 3: Ejecutar el programa principal — ERRORES ENCONTRADOS

```bash
python src/main.py
```

#### Error 1: KeyError: 'cantidad_total'

| Detalle | Descripción |
|---|---|
| **Mensaje de error** | `KeyError: 'cantidad_total'` |
| **Causa** | La columna `cantidad_total` no existe en el CSV. El nombre real de la columna es `cantidad` (sin el sufijo `_total`). |
| **Ajuste aplicado** | Se reemplazó `"cantidad_total"` por `"cantidad"` en `src/main.py`. |
| **Resultado** | El error KeyError se resolvió. |

#### Error 2: KeyError: 'fincas'

| Detalle | Descripción |
|---|---|
| **Mensaje de error** | `KeyError: 'fincas'` |
| **Causa** | La columna `fincas` (en plural) no existe. El nombre real es `finca` (en singular). |
| **Ajuste aplicado** | Se reemplazó `"fincas"` por `"finca"` en `src/main.py`. |
| **Resultado** | El programa se ejecutó correctamente generando el reporte. |

**Resultado final:** ✅ El reporte se generó en `resultados/reporte_resultados.txt`.

### Paso 4: Generar el recurso visual — ERRORES ENCONTRADOS

```bash
python src/generar_visual.py
```

#### Error 3: KeyError: 'cantidades'

| Detalle | Descripción |
|---|---|
| **Mensaje de error** | `KeyError: 'cantidades'` |
| **Causa** | La columna `cantidades` (en plural) no existe en el CSV. El nombre real es `cantidad` (en singular). |
| **Ajuste aplicado** | Se reemplazó `"cantidades"` por `"cantidad"` en `src/generar_visual.py`. |
| **Resultado** | El error KeyError se resolvió. |

#### Error 4: NameError: name 'GRAPH_PATH'

| Detalle | Descripción |
|---|---|
| **Mensaje de error** | `NameError: name 'GRAPH_PATH' is not defined` |
| **Causa** | La variable `GRAPH_PATH` no está definida en el código. La variable correcta que sí está definida es `GRAPH_FILE`. |
| **Ajuste aplicado** | Se reemplazó `GRAPH_PATH` por `GRAPH_FILE` en `src/generar_visual.py`. |
| **Resultado** | El gráfico se guardó correctamente. |

**Resultado final:** ✅ El gráfico se generó en `resultados/grafico_resultados.png`.

### Paso 5: Validar el artefacto final

Se ejecutó el script de validación para confirmar que todos los archivos esperados existieran.

```bash
python src/validar_artefacto.py
```

**Resultado:** ✅ Validación completada exitosamente.

## Resumen de errores corregidos

| Nº | Archivo | Error | Causa | Corrección |
|---|---|---|---|---|
| 1 | `src/main.py` | `KeyError: 'cantidad_total'` | La columna se llama `cantidad`, no `cantidad_total` | Cambiar `"cantidad_total"` por `"cantidad"` |
| 2 | `src/main.py` | `KeyError: 'fincas'` | La columna se llama `finca` (singular), no `fincas` (plural) | Cambiar `"fincas"` por `"finca"` |
| 3 | `src/generar_visual.py` | `KeyError: 'cantidades'` | La columna se llama `cantidad` (singular), no `cantidades` (plural) | Cambiar `"cantidades"` por `"cantidad"` |
| 4 | `src/generar_visual.py` | `NameError: name 'GRAPH_PATH'` | La variable definida es `GRAPH_FILE`, no `GRAPH_PATH` | Cambiar `GRAPH_PATH` por `GRAPH_FILE` |

## Lecciones aprendidas

1. **Leer los mensajes de error de Python:** Los errores `KeyError` indican nombres de columnas mal escritos y los `NameError` indican variables no definidas. Ambos son fáciles de diagnosticar leyendo el mensaje completo.
2. **Explorar los datos primero:** Ejecutar `01_explorar_datos.py` antes de trabajar con el CSV permite conocer los nombres reales de las columnas y evitar errores por nombres incorrectos.
3. **Validar al final:** El script `validar_artefacto.py` verifica automáticamente que todos los archivos esperados estén presentes, lo que da confianza sobre la integridad del proyecto.

## Resultados generados

- `resultados/reporte_resultados.txt` - Reporte con totales por producto, finca y zona
- `resultados/grafico_resultados.png` - Gráfico de barras de producción por producto

### Hallazgos principales:
- **Producto con mayor producción**: Maíz (47,962.50 unidades)
- **Finca con mayor producción**: El Progreso (18,641.33 unidades)
- **Zona con mayor promedio**: Norte (115.10 unidades promedio por registro)

## Evidencias

Las pruebas están documentadas en `evidencias/pruebas.md`.
Los errores corregidos están documentados en `evidencias/bitacora.md`.
Los roles del equipo están en `evidencias/roles_equipo.md`.
El resumen visual está en `presentacion/resumen_visual.md`.

## Conclusión

El proyecto permitió aplicar conceptos de programación en Python para resolver un problema real de una comunidad rural. Se corrigieron errores intencionales en el código, se generó un reporte de resultados y un gráfico de barras para comunicación visual. La combinación de reporte técnico y recurso visual facilita la comprensión de los datos y apoya la toma de decisiones informadas.