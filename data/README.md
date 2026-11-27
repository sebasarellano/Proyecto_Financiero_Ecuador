# Datos del proyecto

Esta carpeta está destinada a los archivos fuente utilizados en el proyecto de análisis del sistema financiero ecuatoriano. La información se obtuvo del **Portal Estadístico del Sector Financiero de la Superintendencia de Bancos del Ecuador**.

Los archivos Excel no se incluyen en el repositorio. Deben descargarse desde el portal oficial y conservarse localmente, respetando los periodos y la información que se utilizaron en el análisis.

## 1. Boletines financieros

Los boletines financieros se utilizaron para preparar los indicadores de solidez y eficiencia financiera que se organizaron en PostgreSQL y se visualizaron en Power BI.

- Se trabajó con información de cortes trimestrales (marzo, junio, septiembre y diciembre), principalmente desde 2023, según el alcance descrito en el informe.
- Descarga los boletines correspondientes a los periodos incluidos en el análisis.
- Conserva los archivos originales descargados o utiliza una convención de nombres propia del equipo para organizarlos.

**Importante:** los nombres de los archivos que se descargan del portal pueden diferir de los nombres internos que el equipo haya utilizado. En este README no se especifican nombres originales de los boletines porque no se cuenta con una verificación de esos nombres. Además, los archivos y scripts originales de preparación de PostgreSQL no están incluidos íntegramente en este repositorio; por tanto, esta guía no define una ejecución automatizada para los boletines.

## 2. Volumen de crédito

Los archivos anuales de volumen de crédito se utilizaron para analizar la distribución del crédito por entidad, tipo, sector económico y provincia. El script `Carga_MongoDB_Financiero_Adaptado.py` espera los siguientes nombres internos, definidos por el equipo:

- `VOLUMEN_CREDITO_2023.xlsx`
- `VOLUMEN_CREDITO_2024.xlsx`
- `VOLUMEN_CREDITO_2025.xlsx`

Estos nombres **no necesariamente coinciden con los nombres originales del portal**. Después de descargar los archivos oficiales de los años correspondientes, renómbralos con la convención indicada y guárdalos directamente en esta carpeta `data/`.

El script requiere que cada archivo tenga la hoja `Volumen de Crédito` y las columnas que valida en el código. Lee los datos con encabezado en la fila indicada por el propio script y filtra el subsistema de bancos privados.

## 3. Organización y uso

Mantén en esta carpeta los archivos fuente utilizados para el proyecto. Para facilitar su organización, puedes separar localmente los boletines financieros y los archivos de volumen de crédito en subcarpetas; sin embargo, los tres archivos de volumen requeridos por el script de MongoDB deben permanecer directamente en `data/`, ya que el script busca allí sus nombres específicos.

Para ejecutar la carga de MongoDB:

1. Descarga los archivos de volumen de crédito oficiales de 2023, 2024 y 2025.
2. Renómbralos con los nombres internos indicados en la sección anterior.
3. Guárdalos directamente en `data/`.
4. Sigue los pasos de instalación y ejecución del [README principal](../README.md).

## Nota sobre el repositorio

Los archivos fuente no se versionan en GitHub. Esta carpeta contiene únicamente la guía; los archivos Excel se mantienen localmente y están excluidos del control de versiones mediante `.gitignore`.
