# Semana 15 - Artefacto del entorno
## Reto colaborativo con comunicación visual de resultados

Este proyecto base forma parte de la actividad **Semana 15: Artefacto del entorno**.
La finalidad es que el equipo convierta una práctica guiada en un producto ejecutable, organizado y documentado.

## Contexto del reto

Una comunidad rural necesita comprender los resultados de producción de varias fincas. El equipo debe crear una mini-solución que:

1. lea datos desde un archivo CSV;
2. calcule resultados principales;
3. genere un reporte técnico en texto;
4. produzca un recurso visual para comunicar los resultados;
5. documente las pruebas realizadas;
6. registre los roles del equipo y los aportes de cada integrante.

## Importante

Los archivos `src/main.py` y `src/generar_visual.py` contienen **errores intencionales**. No están dañados por accidente: el reto consiste en abrirlos, leerlos, ejecutar los comandos, interpretar los mensajes de error, corregirlos y documentar el proceso.

## Estructura del proyecto

```text
Semana15_Artefacto_Reto_Visual_ESTUDIANTE/
├── README.md
├── requirements.txt
├── data/
│   └── produccion_fincas.csv
├── src/
│   ├── 00_verificar_entorno.py
│   ├── 01_explorar_datos.py
│   ├── main.py
│   ├── generar_visual.py
│   └── validar_artefacto.py
├── resultados/
├── evidencias/
│   ├── bitacora.md
│   ├── pruebas.md
│   └── roles_equipo.md
├── presentacion/
│   └── resumen_visual.md
├── plantillas/
│   └── README_FINAL_PLANTILLA.md
└── docs/
    ├── GUIA_ESTUDIANTE.md
    ├── explicacion_bloque_a_bloque.md
    ├── guia_depuracion.md
    ├── guia_recursos_visuales.md
    ├── checklist_entrega.md
    ├── rubrica.md
    └── descripcion_moodle.txt
```

## Instalación recomendada

Abre esta carpeta en Visual Studio Code. Luego abre la terminal integrada y ejecuta:

```bash
python --version
```

Si Python está instalado, instala las dependencias:

```bash
pip install -r requirements.txt
```

## Comandos del laboratorio

Ejecuta en orden:

```bash
python src/00_verificar_entorno.py
python src/01_explorar_datos.py
python src/main.py
python src/generar_visual.py
python src/validar_artefacto.py
```

Si algún comando falla, lee el mensaje de error, identifica la causa y registra el ajuste en `evidencias/bitacora.md`.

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

## Producto final esperado

El equipo debe entregar un ZIP final que incluya:

- proyecto ejecutable;
- README final claro;
- reporte generado en `resultados/reporte_resultados.txt`;
- gráfico generado en `resultados/grafico_resultados.png`;
- evidencias de pruebas;
- registro de roles;
- resumen visual de resultados;
- bitácora de errores y ajustes.