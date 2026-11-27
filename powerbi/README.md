# Dashboards de Power BI

En esta carpeta se encuentra el archivo de Power BI del proyecto y capturas de sus páginas principales:

- [PROYECTO.pbix](PROYECTO.pbix)

## Solidez y eficiencia financiera

Dashboard para comparar indicadores relacionados con liquidez, patrimonio, eficiencia y estructura de activos.

![Dashboard de solidez y eficiencia financiera](Solidez_Eficiencia_Financiera.png)

## Información crediticia

Dashboard para analizar el volumen de crédito por entidad financiera, tipo de crédito, sector económico y provincia.

![Dashboard de información crediticia](Información_Crediticia.png)

## Conexión a datos

El archivo utiliza una conexión a PostgreSQL configurada para una instancia local. Para abrirlo en otro equipo:

1. Instala Power BI Desktop y PostgreSQL.
2. Configura una base de datos con las tablas y estructura esperadas por el modelo.
3. Abre `PROYECTO.pbix`.
4. En Power BI Desktop, revisa **Configuración de origen de datos** y cambia el servidor y la base de datos a los de tu entorno.
5. Si Power BI solicita credenciales, configura las correspondientes a tu instancia.
6. Actualiza los datos y revisa que las relaciones y visualizaciones se mantengan correctamente.

## Modelo relacional

El modelo incluye las tablas:

- `entidad`
- `periodo`
- `provincia`
- `indicadores`
- `volumen_credito`

La imagen del modelo se encuentra en [docs/Modelo_datos.png](../docs/Modelo_datos.png).

## Importante

El repositorio incluye el PBIX, las capturas y la imagen del modelo, pero no distribuye una copia de la base PostgreSQL ni todos los scripts originales de preparación y carga. Por ello, el archivo no es autónomo: la actualización completa requiere reconstruir o proporcionar una base compatible con el modelo.

Consulta también el [informe del proyecto](../docs/Informe_Proyecto_Financiero.pdf) para conocer las fuentes, el proceso y el alcance del análisis.
