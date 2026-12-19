# Siniestros viales en Buenos Aires

[English](README.md) · [Abrir el notebook de exploración](3.%20EDA.ipynb) · [Archivo de Power BI](Dashboard.pbix)

**La Comuna 1 tuvo el mayor conteo entre las comunas en la tabla de hechos con lesiones de 2019 a 2021, con 2.526 registros.** Le siguió la Comuna 15 con 1.908. Son conteos de hechos en el conjunto analizado. Para comparar el riesgo entre comunas haría falta una medida de exposición al tránsito.

![Cinco comunas con más registros en la tabla de hechos con lesiones. La Comuna 1 tuvo 2.526 registros, la 15 tuvo 1.908, la 4 tuvo 1.729, la 3 tuvo 1.718 y la 9 tuvo 1.674.](assets/borough-counts.png)

La gráfica usa el resultado guardado de `lesiones_h['COMUNA'].value_counts()` en el [notebook de limpieza de lesiones](1.%20ETL%20Lesiones.ipynb). Se muestran las cinco comunas identificadas con más registros. El proyecto usa las bases de lesiones y siniestros fatales publicadas en [Buenos Aires Data](https://data.buenosaires.gob.ar/dataset/victimas-siniestros-viales).

## Entregable, resultado y aplicación

- **Entregable.** Un informe en Power BI para explorar indicadores de seguridad vial y notebooks en Python que muestran cómo se prepararon las tablas de hechos y víctimas.
- **Resultado del análisis.** La tabla de hechos con lesiones tenía 2.526 registros en la Comuna 1 y 1.908 en la Comuna 15. Es un punto de partida para revisar con más detalle las zonas con mayor número de registros.
- **Aplicación.** Un analista de movilidad podría ubicar los hechos en un mapa y revisar los tipos de vía en esas comunas. Para decidir dónde conviene intervenir, podría combinar los conteos con la gravedad de las lesiones y el volumen de tránsito.

## Recorrido por el proyecto

1. Los notebooks de [lesiones](1.%20ETL%20Lesiones.ipynb) y [siniestros fatales](2.%20ETL%20Homicidios.ipynb) limpian las hojas de origen y preparan las tablas de hechos y víctimas.
2. El [análisis exploratorio](3.%20EDA.ipynb) revisa valores faltantes y explora la distribución de hechos por comuna, tipo de vía y otras variables. GitHub muestra las salidas guardadas.
3. El [tablero de Power BI](Dashboard.pbix) reúne las visualizaciones y las medidas DAX sobre siniestros fatales, siniestros fatales de motociclistas, hechos con más de una víctima y siniestros graves. Abre el archivo con Power BI Desktop para explorar el informe.

Para ejecutar los notebooks en local, usa Python con Jupyter, pandas, openpyxl, seaborn y matplotlib. Ubica `lesiones.xlsx` y `homicidios.xlsx` en `Datasets/`, crea `CSV/` si hace falta y ejecuta los dos notebooks de limpieza antes del EDA. Los notebooks usan rutas relativas de Windows. En macOS o Linux, cambia las barras invertidas por barras normales.
