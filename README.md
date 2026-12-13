# Proyecto final de Modelación y Simulación: Sopocachi

Simulación basada en agentes de la movilidad residencial y los alquileres en Sopocachi (La Paz), con experimentos de regulación entre enero de 2011 y diciembre de 2023. El proyecto combina un modelo NetLogo, datos de entrada, salidas del Analizador de Comportamiento, análisis en Python y un informe.

## Entregables

| Entregable | Ubicación |
| --- | --- |
| Informe final en PDF | [`informe/informe_final.pdf`](informe/informe_final.pdf) |
| Informe editable | [Google Docs](https://docs.google.com/document/d/1AhM-nSwxGxbPXAscimnxZT86BDToWyxQ9NvtlGILX4M/edit) |
| Modelo NetLogo | [`modelo/gentrificacion_sopocachi.nlogox`](modelo/gentrificacion_sopocachi.nlogox) |
| Análisis Python | [`analisis/analisis_sopocachi.ipynb`](analisis/analisis_sopocachi.ipynb) |
| Presentación editable | [Canva, 11 diapositivas](https://www.canva.com/design/DAHdeq0rC04/LWWDxSjvC9yxVY9D-Z0T_w/edit) |
| Video con audio | [Grabación en Drive, 4 min 56 s](https://drive.google.com/file/d/1bXqsbOYs94NjfMkp2h2orkXFVdGtA57-/view) |
| Carpeta de trabajo editable | [Drive del proyecto](https://drive.google.com/drive/folders/1P5X0VX3tYRG6UomDfNRXIAU92v9T98ni) |

El archivo de Canva se mantiene en Canva para conservar los elementos editables de la presentación. El video se enlaza desde Drive por su tamaño (45 MB); se puede ver y descargar desde el enlace.

## Archivos de datos

- `datos/ipc_bolivia.csv`: tasas históricas de IPC usadas como entrada de inflación.
- `datos/datos_observados_alquiler.csv` y `datos/tabla_datos_fuentes.csv`: referencias y trazabilidad de fuentes; el contrato de 2600 Bs de julio de 2011 es un caso individual, no una media barrial.
- `datos/gentrificacion_sopocachi (3) 01-sin-regulacion-table.csv.gz`, `gentrificacion_sopocachi (3) 02-contratos-vigentes-table.csv.gz` y `gentrificacion_sopocachi (3) 03-todas-las-viviendas-table.csv.gz`: tablas mensuales de BehaviorSpace comprimidas con gzip, 30 réplicas por combinación de crecimiento de ingresos. Pandas las lee directamente como CSV; para abrirlas en Excel, descomprimir primero.
- `datos/resultados_complementarios.csv`: corridas adicionales de sensibilidad y referencia exploratoria.

## Cómo reproducir

1. Abrir `modelo/gentrificacion_sopocachi.nlogox` en NetLogo. El modelo incluye la serie de IPC y puede funcionar sin un archivo externo. Para cotejar el CSV, copiar `datos/ipc_bolivia.csv` junto al modelo antes de ejecutar `setup`.
2. Ejecutar `setup` y luego `go`. Un tick equivale a un mes. Con 155 meses transcurridos, la fecha llega a diciembre de 2023.
3. Para repetir las comparaciones, abrir el Analizador de Comportamiento del modelo y ejecutar `01-sin-regulacion`, `02-contratos-vigentes` y `03-todas-las-viviendas`, exportando las tablas. Los CSV de esta carpeta conservan las salidas ya usadas en el informe.
4. Ejecutar `analisis/analisis_sopocachi.ipynb` con el directorio raíz de este repositorio como carpeta de trabajo. El notebook lee `datos/...` y utiliza pandas, matplotlib y scipy. En Colab, primero clonar o subir el repositorio para que exista la carpeta `datos` junto al notebook.

## Alcance de los resultados

El IPC nacional es una entrada histórica cotejada. La llegada de hogares, la evolución de ingresos y la política de tope son escenarios del modelo. Las diferencias entre políticas se basan en réplicas de simulación y no constituyen una medición real del desplazamiento de Sopocachi. El contraste histórico disponible es limitado por falta de una serie comparable de alquileres del barrio.
