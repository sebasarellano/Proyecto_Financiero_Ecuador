# Datos del proyecto

Esta carpeta está destinada a los archivos de datos originales necesarios para ejecutar el script de carga a MongoDB. Los archivos de datos no se incluyen en el repositorio; deben obtenerse desde el **Portal Estadístico del Sector Financiero de la Superintendencia de Bancos del Ecuador**, de acuerdo con el periodo y la información utilizada en el proyecto.

## Archivos esperados

Coloca en esta carpeta los siguientes archivos Excel:

- `VOLUMEN_CREDITO_2023.xlsx`
- `VOLUMEN_CREDITO_2024.xlsx`
- `VOLUMEN_CREDITO_2025.xlsx`

El script `Carga_MongoDB_Financiero_Adaptado.py` espera que cada archivo contenga la hoja `Volumen de Crédito` y las columnas que se validan en el código.

## Uso

1. Descarga los archivos oficiales correspondientes.
2. Verifica que sus nombres coincidan con los indicados arriba.
3. Guárdalos en esta carpeta local `data/`.
4. Ejecuta el script desde la raíz del repositorio siguiendo las instrucciones del [README principal](../README.md).

## Nota sobre el repositorio

Los archivos Excel originales no se versionan porque son datos fuente externos y pueden tener un tamaño considerable. La carpeta contiene únicamente esta guía; los archivos locales se mantienen fuera del control de versiones mediante `.gitignore`.

Este README documenta los archivos que requiere el script de MongoDB. No sustituye los datos ni los scripts originales de preparación utilizados para construir la base PostgreSQL.
