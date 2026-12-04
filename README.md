# Pipeline de ingesta y calidad del dato · Movilidad en Madrid

Trabajo en grupo 1 de la asignatura **Extracción, Transformación y Carga (ETL)** · Máster Universitario en Ciencia de Datos e Inteligencia Artificial · CUNEF Universidad · Curso 2026-27.

El proyecto construye las capas **bronze** y **silver** de un lakehouse sobre tres fuentes reales de datos abiertos: el detalle de los accidentes de tráfico registrados por la Policía Municipal de Madrid, los usos diarios del servicio público de bicicleta BiciMAD y la meteorología diaria histórica de Madrid. El periodo de estudio es el año **2022 completo, del 1 de enero al 31 de diciembre** (365 días).

---

## 1. Dominio y preguntas analíticas

Queremos preparar datos fiables para poder responder después (en el Trabajo 2, con SQL):

1. ¿Hay más accidentes de tráfico los días de lluvia?
2. ¿Cómo influye la temperatura en el uso diario de BiciMAD?
3. ¿Baja el uso de BiciMAD los días de lluvia o de viento fuerte?
4. ¿Qué distritos y tipos de accidente concentran los casos de mayor lesividad?
5. ¿Los días con más uso de BiciMAD coinciden con más accidentes en los que hay una bicicleta implicada?

Las tres fuentes se cruzan por el **día**.

---

## 2. Fuentes de datos y licencias

| Fuente | Formato | Enlace | Licencia |
|---|---|---|---|
| Accidentes de tráfico de la ciudad de Madrid (detalle, 2022) · Ayuntamiento de Madrid | CSV (`;`) | [datos.madrid.es/dataset/300228-0-accidentes-trafico-detalle](https://datos.madrid.es/dataset/300228-0-accidentes-trafico-detalle) | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| BiciMAD. Alta de usuarios y usos por día · Ayuntamiento de Madrid | XLS | [datos.madrid.es/dataset/213155-0-bicimad-usos-usuarios](https://datos.madrid.es/dataset/213155-0-bicimad-usos-usuarios) | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| Meteorología histórica diaria · Open-Meteo | API REST (JSON) | [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api) | CC BY 4.0 ([licencia](https://open-meteo.com/en/license)). El plan gratuito es solo para uso no comercial y limita a menos de 10.000 llamadas diarias |

El conjunto de accidentes es responsabilidad de la Dirección General de la Policía Municipal y el de BiciMAD de la Empresa Municipal de Transportes (EMT), ambos publicados en el portal de datos abiertos del Ayuntamiento de Madrid. Open-Meteo exige citar la fuente: *Weather data by Open-Meteo.com*.

**Datos personales.** El fichero de accidentes tiene una fila por persona implicada, pero solo con su rango de edad, su sexo y el tipo de persona (conductor, pasajero, peatón). No hay nombres, documentos, matrículas ni ningún identificador que permita saber quién es. BiciMAD son totales diarios y Open-Meteo son datos meteorológicos, así que ninguna de las tres fuentes contiene datos personales identificativos.

---

## 3. Requisitos

- **Databricks Free Edition** (cómputo *serverless*, solo Python y SQL).
- **Unity Catalog**: catálogo `workspace`. El notebook `00_config` crea el esquema y el volumen si no existen.
- **Librería `xlrd`**: el fichero de BiciMAD es un `.xls` antiguo y pandas solo sabe leerlo con esta librería, que no viene instalada. El notebook `01` la instala en su primera celda con `%pip install xlrd`. Esa celda tiene que ejecutarse **antes** de `%run ./00_config`, porque `%pip` reinicia el intérprete de Python y borraría las variables de configuración.
- **Salida a Internet** para la API de Open-Meteo. Si no está disponible, el pipeline funciona igualmente con el JSON de respaldo guardado en el volumen (ver §6).

---

## 4. Estructura del repositorio

```
.
├── README.md
├── .gitignore
├── notebooks/
│   ├── 00_config.ipynb              # catálogo, esquema, rutas y parámetros
│   ├── 01_extraccion_bronze.ipynb   # extracción de las 3 fuentes y tablas bronze
│   ├── 02_perfilado.ipynb           # perfilado y diagnóstico de calidad
│   ├── 03_transformacion_silver.ipynb
│   └── 04_metricas_calidad.ipynb
├── evidencias/                      # exportaciones HTML de los notebooks ejecutados
├── docs/                            # memoria, diagramas e informe de calidad
├── src/                             # funciones reutilizables
└── muestras/                        # muestras pequeñas de datos para pruebas
```

---

## 5. Cómo ejecutar el pipeline

1. **Preparar el volumen.** `00_config` crea el esquema `movilidad_madrid` y el volumen `raw`. Dentro del volumen hay que crear tres carpetas y dejar los ficheros de origen:

   ```
   /Volumes/workspace/movilidad_madrid/raw/
   ├── accidentes/     -> 300228-5-accidentes-trafico-detalle-csv.csv
   ├── bicimad/        -> 213155-1-bicimad-usos-usuarios-xls.xls
   └── meteorologia/   -> (vacía: la rellena el notebook 01)
   ```

   Los dos primeros ficheros se descargan de los enlaces de la §2 (en el conjunto de accidentes, el fichero de 2022). La carpeta `meteorologia/` la rellena el propio notebook `01` con la respuesta de la API, que guarda como `open_meteo_madrid_2022.json`.

2. **Ejecutar los notebooks en orden**, de principio a fin:

   | Orden | Notebook | Qué hace |
   |---|---|---|
   | 1 | `01_extraccion_bronze` | Lee las tres fuentes y crea las tablas bronze. Carga `00_config` con `%run` |
   | 2 | `02_perfilado` | Perfila las tablas bronze y diagnostica los problemas de calidad |
   | 3 | `03_transformacion_silver` | Limpieza, cuarentena y capa silver |
   | 4 | `04_metricas_calidad` | Métricas de calidad antes y después |

   `00_config` no se ejecuta por separado: lo invocan los demás con `%run ./00_config`.

3. **Repetir la ejecución no duplica datos.** Las tres escrituras bronze son `overwrite` y el notebook `01` lo comprueba por sí mismo: guarda una huella de cada tabla (filas y claves distintas), vuelve a escribir y verifica con `assert` que la huella no ha cambiado.

---

## 6. Parámetros (`00_config`)

| Parámetro | Valor por defecto | Para qué sirve |
|---|---|---|
| `CATALOG`, `SCHEMA`, `VOLUME` | `workspace`, `movilidad_madrid`, `raw` | Destino en Unity Catalog |
| `RUTA_ACCIDENTES`, `RUTA_BICIMAD` | fichero concreto dentro de cada carpeta | Se apunta al fichero y no a la carpeta, para no leer por error otros ficheros |
| `FECHA_INI`, `FECHA_FIN` | `2022-01-01`, `2022-12-31` | Periodo de estudio. De aquí sale `DIAS_ESPERADOS` (365), que se usa en los controles automáticos |
| `URL`, `VARS` | archivo histórico de Open-Meteo y 5 variables diarias | Petición a la API: temperatura máxima, mínima y media, precipitación total y viento máximo |
| `TIMEZONE` | `Europe/Madrid` | Zona en la que pedimos los días a Open-Meteo (ver §7) |
| `UBICACIONES` | Madrid (40.4168, -3.7038) | Puntos para los que se pide el tiempo. De aquí sale `TOTAL_METEO_ESPERADO` (365) |
| `MODO_EXTRACCION` | `cache` | Único punto de control de la extracción meteorológica |

### Modos de extracción

`MODO_EXTRACCION` decide si se llama a la API o se usa el respaldo:

- **`api`** — vuelve a pedir los datos a Open-Meteo y sobrescribe el JSON guardado.
- **`cache`** (por defecto) — usa el JSON ya guardado y solo llama a la API si no existe. Repetir el notebook no gasta llamadas.
- **`fallback`** — usa únicamente el JSON guardado, sin conectarse a Internet.

El respaldo solo se sobrescribe si la respuesta de la API trae todos los días y todas las variables pedidas, para no pisar una copia buena con una incompleta.

---

## 7. Decisiones de diseño y limitaciones

**Cruce por día y zona horaria.** Los accidentes y BiciMAD vienen por día local de Madrid. Por eso a Open-Meteo le pedimos datos **diarios** con `timezone=Europe/Madrid`: así cada día de la API es el mismo día natural que el de las otras dos fuentes y no hace falta convertir horas antes de cruzarlas.

**Un único punto meteorológico.** Pedimos el tiempo para el centro de Madrid. Open-Meteo no da la medida de una estación, sino una estimación para la celda de su cuadrícula que contiene ese punto (la API devuelve 40.3866, -3.6761). Es una aproximación razonable para toda la ciudad, pero un chaparrón en un solo barrio puede no aparecer. Queda documentado como limitación.

**Periodo 2022.** El fichero de accidentes que usamos es el de 2022, así que fijamos ese año como periodo de estudio.

**BiciMAD no cubre todo el periodo.** El Excel de BiciMAD empieza el 23 de junio de 2014 y termina el **31 de octubre de 2022**: noviembre y diciembre de 2022 (61 días) no tienen dato. No se inventan: se documentan y se tratan en silver.

**Formato del Excel de BiciMAD.** El `.xls` tiene varias hojas; los usos diarios están en la hoja `Tabla usos`. Se lee con pandas (`dtype=str`, `keep_default_na=False`) y se convierte a Spark, tal y como recomienda el enunciado para los ficheros Excel. Delta no admite espacios en los nombres de columna, así que se cambian por `_` (por ejemplo, `Usos bicis total día` pasa a `Usos_bicis_total_día`). La hoja arrastra columnas vacías de separación (`Unnamed_*`) y 946 filas sin fecha que el Excel guarda con año 1900.

**Una fila por persona, no por accidente.** En el fichero de accidentes un mismo expediente (`num_expediente`) se repite una vez por cada persona implicada, y no hay identificador de persona. Por eso la clave de negocio del perfilado es el expediente junto con el tipo de persona, el tipo de vehículo, el rango de edad y el sexo.

**Valores desconocidos.** La fuente de accidentes no deja las celdas vacías cuando no sabe un dato: escribe la palabra `NULL` como texto, o bien `Desconocido` o `Se desconoce`. Spark no los reconoce como nulos, así que el perfilado los cuenta aparte.

**Coordenadas.** Los accidentes traen la posición en coordenadas UTM (`coordenada_x_utm`, `coordenada_y_utm`), no en latitud y longitud. No se usan para cruzar fuentes.

**Días con cero usos en BiciMAD.** Entre el 16 de marzo y el 21 de abril de 2020 BiciMAD tiene 37 días con cero usos. Coinciden con el confinamiento, así que son datos reales y no errores; se marcan para revisarlos en silver.

---

## 8. Problemas de calidad detectados

Resumen de lo que encuentra el notebook `02_perfilado` en las tablas bronze:

| Tabla | Problema | Dimensión | Casos |
|---|---|---|---|
| accidentes | `lesividad` escrita como texto `NULL` | Completitud | 22.148 (47,1 %) |
| accidentes | `positiva_droga` escrita como texto `NULL` | Completitud | 46.913 (99,7 %) |
| accidentes | `estado_meteorológico` escrito como texto `NULL` | Completitud | 5.290 |
| bicimad | Días de 2022 sin dato (noviembre y diciembre) | Completitud | 61 |
| accidentes | `positiva_alcohol` distinto de `S` o `N` | Validez | 222 |
| bicimad | Filas sin fecha con año 1900 | Validez | 946 |
| accidentes | Registros duplicados exactos | Unicidad | 1.988 |
| accidentes | Claves de negocio repetidas | Unicidad | 1.678 |
| accidentes | Horas con un solo dígito (`1:30:00` en vez de `01:30:00`) | Consistencia | 11.010 |
| accidentes | Estado meteorológico mal escrito (`LLuvia intensa`) | Consistencia | 849 |
| accidentes | Dato desconocido escrito como `Desconocido` o `Se desconoce` | Consistencia | 5.434 |
| accidentes | Lluvia o nieve declarada en días sin precipitación según Open-Meteo | Exactitud | 93 |
| bicimad | Días con cero usos (a revisar) | Exactitud | 37 |
| bicimad | Días entre el último dato (31/10/2022) y el fin del periodo | Actualidad | 61 |

Los controles de integridad entre fuentes salen limpios: todos los días con accidentes tienen dato meteorológico y cada código de distrito corresponde a un único nombre.

---

## 9. Tablas que genera el pipeline

| Tabla | Capa | Contenido |
|---|---|---|
| `bronze_accidentes` | Bronze | CSV de accidentes tal cual llega, todo como texto (47.053 filas × 22 columnas) |
| `bronze_bicimad` | Bronze | Hoja `Tabla usos` del Excel de BiciMAD, todo como texto (3.999 × 24) |
| `bronze_meteorologia` | Bronze | Una fila por día de Open-Meteo (365 × 14) |
| `silver_*` | Silver | Tablas limpias, tipadas y conformes |
| `silver_*_cuarentena` | Silver | Registros que no se pueden corregir de forma fiable, con su motivo |
| `calidad_metricas` | — | Métricas de calidad antes y después de la limpieza |

Todas las tablas bronze llevan dos columnas de trazabilidad: `_ingest_ts` (momento de la carga) y `_source_file` (fichero de origen). La tabla de accidentes, que se lee con Spark, lleva además `_corrupt_record`, para no perder los registros que no se puedan interpretar. Los JSON de Open-Meteo también se leen en modo `PERMISSIVE` para detectar respuestas corruptas antes de construir la tabla.

---

## 10. Estado del proyecto

| Fase | Notebook | Estado |
|---|---|---|
| Configuración | `00_config` | Completado |
| Extracción y capa bronze | `01_extraccion_bronze` | Completado |
| Perfilado y diagnóstico | `02_perfilado` | Completado |
| Reglas de limpieza y capa silver | `03_transformacion_silver` | Pendiente |
| Métricas de calidad | `04_metricas_calidad` | Pendiente |
| Memoria e informe de calidad | `docs/` | Pendiente |
