# Análisis del sistema financiero ecuatoriano

Proyecto académico de **ingeniería, modelado y visualización de datos** enfocado en el análisis de los bancos privados del Ecuador. Integra información financiera cuantitativa y datos descriptivos de las entidades para explorar el comportamiento del crédito y comparar indicadores de solidez y eficiencia.

El trabajo se desarrolló en el marco de las asignaturas **Bases de Datos Relacionales y No Relacionales** y **Visualización de Datos** de la Pontificia Universidad Católica del Ecuador (PUCE).

## Objetivo

Construir una base de datos organizada que permita analizar información financiera de los bancos privados ecuatorianos y convertirla en visualizaciones útiles para comparar entidades, periodos y distribución del crédito.

## Resultados del proyecto

- Preparación y transformación de archivos financieros mediante Python.
- Modelado relacional en PostgreSQL para organizar indicadores y registros de crédito.
- Uso de MongoDB para complementar la información con documentos descriptivos de las entidades.
- Desarrollo de dos dashboards en Power BI:
  - **Solidez y eficiencia financiera:** comparación de indicadores de liquidez, patrimonio, eficiencia y estructura de activos.
  - **Volumen de crédito:** análisis por entidad, tipo de crédito, sector económico y provincia.
- Documentación del proceso, modelo de datos y resultados principales.

## Vista previa de los dashboards

### Solidez y eficiencia financiera

![Dashboard de solidez y eficiencia financiera](powerbi/Solidez_Eficiencia_Financiera.png)

### Información crediticia

![Dashboard de información crediticia](powerbi/Información_Crediticia.png)

Consulta [powerbi/README.md](powerbi/README.md) para conocer los dashboards y la configuración necesaria para abrir el archivo.

## Arquitectura general

```mermaid
flowchart LR
    A[Superintendencia de Bancos<br/>Boletines financieros y volumen de crédito]
    B[Python<br/>Limpieza y transformación]
    C[(PostgreSQL<br/>Datos estructurados)]
    D[(MongoDB<br/>Información documental)]
    E[Power BI<br/>Dashboards]
    A --> B
    B --> C
    B --> D
    C --> E
```

PostgreSQL se utiliza para organizar los indicadores financieros y el detalle del crédito; es la fuente de datos indicada para Power BI. MongoDB almacena información descriptiva de las entidades como parte complementaria del proyecto, pero el PBIX publicado se documenta como conectado a PostgreSQL.

## Fuente y alcance de los datos

La fuente descrita en el informe es el **Portal Estadístico del Sector Financiero de la Superintendencia de Bancos del Ecuador**.

- **Boletines financieros:** cortes trimestrales de marzo, junio, septiembre y diciembre; información trabajada principalmente desde 2023.
- **Volumen de crédito:** archivos anuales con información de operaciones, monto otorgado, tipo de crédito, sector económico y ubicación.
- **Alcance del análisis:** bancos privados del Ecuador.

La cobertura exacta depende de los archivos utilizados en cada parte del proyecto. El script de MongoDB incluido en este repositorio espera archivos de volumen de crédito de 2023, 2024 y 2025.

## Modelo de datos

El modelo relacional utilizado en Power BI incluye las tablas:

- `entidad`
- `periodo`
- `provincia`
- `indicadores`
- `volumen_credito`

Vista del modelo:

![Modelo de datos relacional](docs/Modelo_datos.png)

## Tecnologías

| Tecnología | Uso |
|---|---|
| Python | Limpieza, transformación y preparación de datos |
| pandas / openpyxl | Procesamiento de archivos Excel |
| PostgreSQL | Almacenamiento relacional |
| MongoDB / PyMongo | Almacenamiento documental |
| Power BI | Modelado y visualización |
| python-dotenv | Configuración local de la conexión a MongoDB |

## Contenido del repositorio

| Ruta | Descripción |
|---|---|
| [docs/Informe_Proyecto_Financiero.pdf](docs/Informe_Proyecto_Financiero.pdf) | Informe del proyecto y metodología |
| [docs/Presentacion_Proyecto_Financiero.pdf](docs/Presentacion_Proyecto_Financiero.pdf) | Presentación de resultados |
| [docs/Modelo_datos.png](docs/Modelo_datos.png) | Imagen del modelo relacional |
| [powerbi/PROYECTO.pbix](powerbi/PROYECTO.pbix) | Archivo de Power BI |
| [powerbi/](powerbi/) | Dashboards y capturas de visualización |
| [data/README.md](data/README.md) | Instrucciones sobre los archivos de datos requeridos |
| [Carga_MongoDB_Financiero_Adaptado.py](Carga_MongoDB_Financiero_Adaptado.py) | Script de carga de datos a MongoDB |
| [requirements.txt](requirements.txt) | Dependencias de Python |
| [.env.example](.env.example) | Plantilla de configuración de MongoDB |

## Ejecutar el script de MongoDB

Este repositorio incluye el script de carga a MongoDB. **No contiene todos los scripts originales de limpieza ni el esquema SQL utilizado para construir la base PostgreSQL**, por lo que el proyecto completo no se reproduce únicamente con una clonación.

### Requisitos

- Python y pip.
- Una instancia de MongoDB local o MongoDB Atlas.
- Los archivos Excel de volumen de crédito requeridos por el script.

### Instalación

Clona el repositorio y accede a su carpeta:

```bash
git clone https://github.com/sebasarellano/Proyecto_Financiero_Ecuador.git
cd Proyecto_Financiero_Ecuador
python -m venv .venv
```

Activa el entorno virtual en Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Instala las dependencias:

```bash
pip install -r requirements.txt
```

Crea un archivo local `.env` a partir de `.env.example` y configura tu propia variable `MONGO_URI`. No subas el archivo `.env` al repositorio.

Coloca en la carpeta `data/` los archivos anuales de volumen de crédito de 2023, 2024 y 2025. Antes de ejecutar el script, renómbralos con esta convención interna del equipo:

- `VOLUMEN_CREDITO_2023.xlsx`
- `VOLUMEN_CREDITO_2024.xlsx`
- `VOLUMEN_CREDITO_2025.xlsx`

Estos nombres son los que espera el script y pueden diferir de los nombres originales con los que se descargan los archivos desde el portal. La guía de [data/README.md](data/README.md) también documenta los boletines financieros utilizados para los indicadores de solidez y eficiencia. El script espera una hoja llamada `Volumen de Crédito` y las columnas que valida en el código. Ejecuta desde la raíz:

```bash
python Carga_MongoDB_Financiero_Adaptado.py
```

La carga se realiza en la base `sector_financiero_ec` y utiliza las colecciones `perfiles_entidad`, `volumen_credito_granular` y `eventos_supervision`.

### Consideraciones sobre los datos de MongoDB

- Los perfiles de entidades y los eventos de supervisión están definidos como registros estáticos dentro del script y su procedencia fue revisada durante la preparación de la carga.
- El script utiliza operaciones de actualización/inserción (*upsert*) y no elimina automáticamente documentos antiguos que ya no estén presentes en los archivos de entrada.
- El informe describe una colección de perfiles con el nombre `perfil_bancos`; el script actualmente publicado utiliza `perfiles_entidad`. Revisa esta diferencia al comparar el informe con la implementación.

## Abrir el archivo de Power BI

Consulta [powerbi/README.md](powerbi/README.md) antes de abrir el archivo. El PBIX utiliza una conexión a PostgreSQL local, por lo que debes configurar una instancia y una base compatible con el modelo del proyecto.

## Documentación

- [Informe completo](docs/Informe_Proyecto_Financiero.pdf)
- [Presentación](docs/Presentacion_Proyecto_Financiero.pdf)
- [Notas sobre los documentos](docs/README.md)
- [Notas de configuración y dashboards de Power BI](powerbi/README.md)

## Equipo

- Martín Andrade
- Karen Valverde
- Sebastián Arellano
- Gabriel Vera

---

Proyecto académico desarrollado en la PUCE. La información y los resultados deben interpretarse dentro del alcance, los periodos y las fuentes descritos en el informe.
