# Road crashes in Buenos Aires

[Español](README.es.md) · [Open the exploratory notebook](3.%20EDA.ipynb) · [Power BI file](Dashboard.pbix)

**Comuna 1 had the most records of any borough in the 2019–2021 injury incidents table, with 2,526.** Comuna 15 followed with 1,908. These are counts of incident records in the analyzed dataset. Comparing risk across boroughs would also require a measure of traffic exposure.

![Five boroughs with the highest counts in the injury incidents table. Comuna 1 had 2,526 records, 15 had 1,908, 4 had 1,729, 3 had 1,718, and 9 had 1,674.](assets/borough-counts.png)

The chart uses the saved result of `lesiones_h['COMUNA'].value_counts()` in the [injury ETL notebook](1.%20ETL%20Lesiones.ipynb). It shows the five highest counts among named boroughs. The project uses the injury and fatal crash data published by [Buenos Aires Data](https://data.buenosaires.gob.ar/dataset/victimas-siniestros-viales).

## Deliverable, result and practical use

- **Deliverable.** A Power BI report for exploring road safety indicators and Python notebooks that show how the incident and victim tables were prepared.
- **Result in the data.** The injury incidents table had 2,526 records in Comuna 1 and 1,908 in Comuna 15. This gives a starting point for deeper review of the places with the most recorded incidents.
- **Practical use.** A city mobility analyst could start by mapping locations and reviewing road types in those boroughs. To decide where an intervention is warranted, the analyst could combine those counts with injury severity and traffic exposure.

## Follow the work

1. [Injury ETL](1.%20ETL%20Lesiones.ipynb) and [fatal crash ETL](2.%20ETL%20Homicidios.ipynb) clean the source worksheets and prepare the incidents and victims tables.
2. [Exploratory analysis](3.%20EDA.ipynb) checks missing values and explores the distribution of incidents by borough, road type and other attributes. GitHub displays the saved outputs.
3. [Power BI dashboard](Dashboard.pbix) brings together the charts and DAX indicators for fatal crashes, fatal motorcycle crashes, incidents with more than one victim and severe crashes. Open the file in Power BI Desktop to explore the report.

To rerun the notebooks locally, use Python with Jupyter, pandas, openpyxl, seaborn and matplotlib. Put `lesiones.xlsx` and `homicidios.xlsx` in `Datasets/`, create `CSV/` if needed, then run the two ETL notebooks before the EDA. The notebooks use Windows-style relative paths, which can be changed to forward slashes on macOS or Linux.
