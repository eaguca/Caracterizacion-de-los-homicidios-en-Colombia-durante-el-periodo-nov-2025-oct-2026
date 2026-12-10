# Changelog (Bitácora del proyecto)
En esta bitácora se incluirán todos los cambios que se le realicen al repositorio. Los cambios más recientes van primero.

## Formato
El formato de cada entrada debe ser el siguiente:
>### Fecha (en formato AAAA-MM-DD)
>
> #### Agregado
> - Descripción de lo que nuevo que fue añadido.
>
> #### Cambiado
> - Cambios en los elementos existentes.
>
> #### En desuso
> - Funcionalidades que se eliminarán en futuras versiones.
>
> #### Eliminado
> - Funcionalidades eliminadas en esta versión.
>
> #### Fijo
> - Corrección de errores.
>
> Si una categoría no aplica se puede omitir.

## Inicio de changelog

### 2026-12-03

#### Agregado
- Se adjunta el archivo `03_indicadores.ipynb` al directorio `notebooks`.
- Se agrega la tabla de indicadores al `README.md` principal.
- En la elaboración de los indicacores se le pedió ayuda a Gemini para ajustar el código.


### 2026-11-26

#### Agregado
- Se adjunta la bases de datos limpia `datos/limpios/HOMICIDIOS_limpio.csv`.
- Se agrega el archivo `datos/limpios/README.md` con el registro y la descripción de los cambios realizados en el proceso de limpieza.

### 2026-11-25

#### Agregado
- Se agrega el archivo `consultas/03_calidad.sql`. Se usa la ayuda de de la IA Gemini para ajustar el formato de tiempo de las consultas.

### 2026-11-23

#### Agregado
- Se agrega el archivo `HOMICIDIO_20261123.csv` a `datos/originales`.

#### Cambiado
- Se realizan cambios en el `README.md` general teniendo en cuenta las observaciones del profesor: se ajusta el periodo a estudiar, se corrigen errores tipográficos, se actualizan los enlaces al `CHANGELOG.md`.
- Se actualiza el `datos/originales/README.md` con la fecha de descarga del archivo, los filtros aplicados y el número total de filas.

#### Eliminado
- Se elimina el archivo `HOMICIDIO_20261117.xlsx` ya que no es el archivo correcto.

### 2026-11-22

#### Agregado
- Se crea la bitácora del proyecto `CHANGELOG.md`

  
### 2026-11-19

#### Agregado
Se realizan cambios en `README.md` y se actualiza el `diccionario.md`.

#### Cambiado
Se actualiza el formato de las fórmulas matemáticas con la ayuda de DeepSeek para que su visualización sea mejor y concuerde con la edición de fórmulas en markdown.
