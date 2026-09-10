# Instrucciones para descargar los datos — data Aysen

## Enlace del informe

<https://datastudio.google.com/u/0/reporting/5a8d0e63-cfeb-4707-bd0e-ce093b1eacdd/page/p_xbr0ilpmid>

El informe contiene las páginas **INDOOR**, **OUTDOOR** y una página de resumen.

## Descargar todos los datos

Realiza estos pasos por separado en **INDOOR** y **OUTDOOR**:

1. Abre el enlace del informe en Chrome o Edge.
2. Espera a que el gráfico termine de cargar.
3. Pulsa **Restablecer** para eliminar filtros o selecciones anteriores.
4. En el menú izquierdo, selecciona **INDOOR** o **OUTDOOR**.
5. Coloca el cursor sobre el gráfico de serie temporal.
6. Pulsa el botón de tres puntos del gráfico, identificado como **Mostrar menú de gráfico**.
7. Selecciona **Exportar gráfico…**.
8. Selecciona **Exportar datos**.
9. En **Exportar como**, elige uno de estos formatos:
   - **CSV**: recomendado para Python, bases de datos y procesamiento automático.
   - **CSV (Excel)**: recomendado para abrir directamente en Excel con configuración regional.
10. Pulsa **Exportar**.
11. Repite el procedimiento en la otra página.

Los archivos exportados contienen estas columnas:

- `timeStamp (Fecha y hora)`
- `idSensor`
- `pm25`

## Importante sobre los filtros

La exportación respeta todos los filtros activos del informe.

- Para descargar el conjunto completo, pulsa **Restablecer** antes de exportar.
- Si seleccionas un sensor en `idSensor`, el CSV contendrá solamente ese sensor.
- Verifica que el gráfico no indique que hay un multifiltro aplicado.

## Páginas y sensores observados

- **INDOOR:** sensores 26, 27, 28, 29, 30, 31, 32 y 33.
- **OUTDOOR:** sensores 34, 35, 36, 37, 38, 39 y 40.
- **Página sin título:** muestra un resumen diario filtrado; no reemplaza las exportaciones completas de INDOOR y OUTDOOR.

## Combinar los dos CSV

Para crear un archivo único:

1. Añade una columna llamada `ambiente` al archivo INDOOR con el valor `INDOOR`.
2. Añade la misma columna al archivo OUTDOOR con el valor `OUTDOOR`.
3. Une todas las filas, conservando una sola cabecera.

El resultado debe tener las columnas:

```text
ambiente,timeStamp (Fecha y hora),idSensor,pm25
```

## Validación recomendada

Después de descargar:

1. Comprueba que el archivo tenga más de una fila.
2. Revisa que aparezcan las tres columnas esperadas.
3. Confirma el rango de fechas y los sensores incluidos.
4. Ordena por fecha y hora para identificar la última transmisión.
5. Conserva los CSV originales sin modificaciones y trabaja sobre una copia combinada.

## Archivos preparados el 1 de septiembre de 2026

En esta carpeta se encuentran:

- `INDOOR.csv`
- `OUTDOOR.csv`
- `data_Aysen_completo.csv`
- `Sensor_26_resumen_diario_visible.csv`
- `data_Aysen_csv.zip`

La extracción realizada contenía **58.571 registros** combinados.
