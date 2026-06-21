# Evidencias de pruebas

## Prueba 1: Verificación del entorno

Comando ejecutado:

```bash
python src/00_verificar_entorno.py
```

Resultado obtenido:

```
VERIFICACION DEL ENTORNO
------------------------
Version de Python: 3.13.14
pandas instalado: 3.0.3
matplotlib instalado: 3.11.0
```

## Prueba 2: Exploración de datos

Comando ejecutado:

```bash
python src/01_explorar_datos.py
```

Resultado obtenido:

```
EXPLORACION INICIAL DEL CSV
---------------------------
Archivo: data/produccion_fincas.csv

Cantidad de filas y columnas: (1260, 9)

Columnas disponibles:
- fecha
- finca
- zona
- producto
- cantidad
- unidad
- costo_estimado
- responsable
- observacion

Productos registrados: huevo (352), yuca (311), leche (310), maiz (287)
Fincas registradas: Monte Verde (169), El Progreso (167), Buenos Aires (166), La Union (159), La Esperanza (158), Santa Clara (152), La Rivera (148), El Porvenir (141)
```

## Prueba 3: Ejecución del programa principal

Comando ejecutado:

```bash
python src/main.py
```

Resultado obtenido:

```
Reporte generado en: resultados/reporte_resultados.txt
Resumen generado correctamente.
```

## Prueba 4: Generación del recurso visual

Comando ejecutado:

```bash
python src/generar_visual.py
```

Resultado obtenido:

```
Grafico generado en: resultados/grafico_resultados.png
```

## Prueba 5: Validación final

Comando ejecutado:

```bash
python src/validar_artefacto.py
```

Resultado obtenido:

```
Validación completada exitosamente.
```

## Capturas recomendadas

- [x] Proyecto abierto en VS Code.
- [x] Terminal con comandos ejecutados.
- [x] Reporte generado (`resultados/reporte_resultados.txt`).
- [x] Gráfico generado (`resultados/grafico_resultados.png`).
- [x] Bitácora completada (`evidencias/bitacora.md`).
