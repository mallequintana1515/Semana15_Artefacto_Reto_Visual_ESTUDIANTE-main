# Bitácora de errores y ajustes

| Nº | Archivo | Error encontrado | Mensaje o pista del error | Causa identificada | Ajuste aplicado | Resultado |
|---:|---|---|---|---|---|---|
| 1 | src/main.py | KeyError: 'cantidad_total' | La columna 'cantidad_total' no existe | El nombre real de la columna es "cantidad" | Se cambió "cantidad_total" por "cantidad" | El programa se ejecuta correctamente |
| 2 | src/main.py | KeyError: 'fincas' | La columna 'fincas' no existe | El nombre real de la columna es "finca" (singular) | Se cambió "fincas" por "finca" | El programa se ejecuta correctamente |
| 3 | src/generar_visual.py | KeyError: 'cantidades' | La columna 'cantidades' no existe | El nombre real de la columna es "cantidad" | Se cambió "cantidades" por "cantidad" | El gráfico se genera correctamente |
| 4 | src/generar_visual.py | NameError: name 'GRAPH_PATH' | La variable GRAPH_PATH no está definida | La variable correcta es GRAPH_FILE | Se cambió GRAPH_PATH por GRAPH_FILE | El gráfico se guarda correctamente |

## Reflexión técnica

**¿Qué aprendiste al corregir los errores?**
Aprendí a leer los mensajes de error de Python (KeyError, NameError) para identificar nombres mal escritos de columnas o variables. También aprendí a explorar el CSV con `01_explorar_datos.py` para conocer los nombres reales de las columnas antes de usarlas en el código.

**¿Qué comando te ayudó más a validar el proyecto?**
El comando `python src/validar_artefacto.py` fue el más útil porque verifica automáticamente que todos los archivos esperados existan y que el proyecto esté completo.

**¿Qué mejorarías si tuvieras más tiempo?**
Agregaría validaciones para detectar columnas faltantes antes de procesar datos y mejoraría el gráfico con colores personalizados para facilitar la comunicación visual.![alt text](image-12.png)