# Pipeline de ingesta y calidad del dato · Calidad del aire de Madrid

Trabajo en grupo 1 de la asignatura **Extracción, Transformación y Carga (ETL)** · Máster Universitario en Ciencia de Datos e Inteligencia Artificial · CUNEF Universidad · Curso 2026-27.

El proyecto construye las capas **bronze** y **silver** de un lakehouse sobre tres fuentes reales de datos abiertos: las mediciones horarias de contaminación atmosférica de Madrid, el maestro de estaciones de medición y la meteorología histórica de esas mismas estaciones. El periodo de estudio es del **1 de enero de 2025 al 31 de octubre de 2026** (669 días).

---

## 1. Dominio y preguntas analíticas

Queremos preparar datos fiables para poder responder después (en el Trabajo 2, con SQL):

1. ¿Existe una relación entre las precipitaciones y los niveles de contaminación?
2. ¿Cómo varían los niveles de NO₂ según la velocidad del viento?
3. ¿Qué estaciones presentan los mayores niveles medios de contaminación para cada contaminante?
4. ¿En qué horas del día se registran los mayores niveles de contaminación?
5. ¿Existe una relación entre la temperatura y la concentración de ozono?

Las tres fuentes se cruzan por el **identificador de estación** y por la **referencia temporal**.

---

## 2. Fuentes de datos y licencias

| Fuente | Formato | Enlace | Licencia |
|---|---|---|---|
| Calidad del aire. Datos horarios · Ayuntamiento de Madrid | CSV (`;`) | [datos.madrid.es/dataset/201200-0-calidad-aire-horario](https://datos.madrid.es/dataset/201200-0-calidad-aire-horario) | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| Estaciones de control de calidad del aire · Ayuntamiento de Madrid | XLS | [datos.madrid.es/dataset/212629-0-estaciones-control-aire](https://datos.madrid.es/dataset/212629-0-estaciones-control-aire) | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| Meteorología histórica · Open-Meteo | API REST (JSON) | [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api) | CC BY 4.0 ([licencia](https://open-meteo.com/en/license)). El plan gratuito es solo para uso no comercial y limita a menos de 10.000 llamadas diarias |

Los dos conjuntos municipales son responsabilidad de la Dirección General de Sostenibilidad y Control Ambiental del Ayuntamiento de Madrid. Open-Meteo exige citar la fuente: *Weather data by Open-Meteo.com*.

Ninguna de las tres fuentes contiene datos personales.

---

## 3. Requisitos

- **Databricks Free Edition** (cómputo *serverless*, solo Python y SQL).
- **Unity Catalog**: catálogo `workspace`. El notebook `00_config` crea el esquema y el volumen si no existen.
- **Librería `xlrd`**: el maestro de estaciones es un `.xls` antiguo y pandas solo sabe leerlo con esta librería, que no viene instalada. El notebook `01` la instala en su primera celda con `%pip install xlrd`. Esa celda tiene que ejecutarse **antes** de `%run ./00_config`, porque `%pip` reinicia el intérprete de Python y borraría las variables de configuración.
- **Salida a Internet** para la API de Open-Meteo. Si no está disponible, el pipeline funciona igualmente con los JSON de respaldo guardados en el volumen (ver §6).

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

1. **Preparar el volumen.** `00_config` crea el esquema `calidad_aire` y el volumen `raw`. Dentro del volumen hay que crear tres carpetas y dejar los ficheros de origen:

   ```
   /Volumes/workspace/calidad_aire/raw/
   ├── contaminacion/   -> 201200-1-calidad-aire-horario-csv.csv
   ├── estaciones/      -> 212629-1-estaciones-control-aire-xls.xls
   └── meteorologia/    -> (vacía: la rellena el notebook 01)
   ```

   Los dos primeros ficheros se descargan de los enlaces de la §2. La carpeta `meteorologia/` la rellena el propio notebook `01` con un JSON por estación.

2. **Ejecutar los notebooks en orden**, de principio a fin:

   | Orden | Notebook | Qué hace |
   |---|---|---|
   | 1 | `01_extraccion_bronze` | Lee las tres fuentes y crea las tablas bronze. Carga `00_config` con `%run` |
   | 2 | `02_perfilado` | Perfila las tablas bronze y diagnostica los problemas de calidad |
   | 3 | `03_transformacion_silver` | Limpieza, cuarentena y capa silver |
   | 4 | `04_metricas_calidad` | Métricas de calidad antes y después |

   `00_config` no se ejecuta por separado: lo invocan los demás con `%run ./00_config`.

3. **Repetir la ejecución no duplica datos.** Las tres escrituras bronze son `overwrite` y el notebook `01` lo comprueba por sí mismo: guarda una huella de cada tabla (filas y claves de negocio distintas), vuelve a escribir y verifica con `assert` que la huella no ha cambiado.

---

## 6. Parámetros (`00_config`)

| Parámetro | Valor por defecto | Para qué sirve |
|---|---|---|
| `CATALOG`, `SCHEMA`, `VOLUME` | `workspace`, `calidad_aire`, `raw` | Destino en Unity Catalog |
| `FECHA_INI`, `FECHA_FIN` | `2025-01-01`, `2026-10-31` | Periodo de estudio. De aquí salen `DIAS_ESPERADOS` (669), `HORAS_ESPERADAS` (16.056) y `TOTAL_METEO_ESPERADO` (385.344), que se usan en los controles automáticos |
| `N_ESTACIONES` | `24` | Estaciones esperadas en el maestro |
| `URL`, `VARS` | archivo de Open-Meteo y 5 variables horarias | Petición a la API |
| `TIMEZONE` | `GMT` | Zona en la que pedimos los datos meteorológicos (ver §7) |
| `MODELO` | `auto` | No fijamos el parámetro `models` de la API: usamos el modelo histórico por defecto |
| `MODO_EXTRACCION` | `cache` | Único punto de control de la extracción meteorológica |

### Modos de extracción

`MODO_EXTRACCION` decide si se llama a la API o se usan los respaldos:

- **`api`** — pide todas las estaciones a Open-Meteo y sobrescribe los JSON guardados.
- **`cache`** (por defecto) — usa los JSON ya guardados y solo pide a la API los que falten. Repetir el notebook no gasta llamadas.
- **`fallback`** — usa únicamente los JSON guardados, sin conectarse a Internet.

El respaldo solo se sobrescribe si la respuesta de la API trae todas las horas y todas las variables pedidas, para no pisar una copia buena con una incompleta.

---

## 7. Decisiones de diseño y limitaciones

**Zona horaria.** Es la decisión más delicada del proyecto. El intérprete oficial de ficheros del Ayuntamiento indica que *"los datos horarios publicados se expresan en hora local de Madrid (UTC+2 o UTC+1 dependiendo de la época del año)"*. Open-Meteo, en cambio, se pide en **GMT (UTC)**. La conversión de `Europe/Madrid` a UTC se hace en la capa silver, antes de cruzar las dos fuentes.

**Cambios de hora.** El mismo documento advierte de que, en el día en que se adelanta el reloj, el dato diario se calcula con 23 valores; y en el día en que se atrasa, se elimina el dato de la hora repetida. Es decir, dos días al año tienen 23 horas en lugar de 24 **por diseño de la fuente**, no por un fallo.

**Convención horaria de las columnas.** `H01` es el dato de la 1 de la mañana y `H24` el de la última hora del día (media de los valores diezminutales entre las 23 h y las 24 h), siempre en hora local.

**Códigos de validación.** Cada medición `H01..H24` viene acompañada de un código `V01..V24`. El intérprete oficial de ficheros menciona que existe el código de validación pero **no documenta el significado de cada letra**. En los datos del periodo aparecen tres valores: `V` (1.975.002), `N` (44.883, todos con valor cero) y `M` (3 casos). Tratamos como válido únicamente el código `V`; el resto va a cuarentena.

**Modelo meteorológico.** No fijamos el parámetro `models` de Open-Meteo, así que la API elige su modelo de reanálisis histórico por defecto. Queda documentado como limitación.

**Formato del maestro.** El fichero de estaciones es un `.xls` antiguo. Se lee con pandas (`dtype=str`, `keep_default_na=False`) y se convierte a Spark, tal y como recomienda el enunciado para los ficheros Excel.

**Cobertura.** Una de las 24 estaciones del maestro (la 55, *Urb. Embajada*) no tiene mediciones de contaminación en el periodo. No se elimina del maestro: se documenta.

---

## 8. Diccionario de magnitudes

Las 11 magnitudes presentes en los datos del periodo, según el Anexo II del intérprete oficial de ficheros:

| Código | Magnitud | Abrev. | Unidad |
|---|---|---|---|
| 01 | Dióxido de azufre | SO₂ | µg/m³ |
| 06 | Monóxido de carbono | CO | mg/m³ |
| 07 | Monóxido de nitrógeno | NO | µg/m³ |
| 08 | Dióxido de nitrógeno | NO₂ | µg/m³ |
| 09 | Partículas < 2,5 µm | PM2.5 | µg/m³ |
| 10 | Partículas < 10 µm | PM10 | µg/m³ |
| 12 | Óxidos de nitrógeno | NOx | µg/m³ |
| 14 | Ozono | O₃ | µg/m³ |
| 20 | Tolueno | TOL | µg/m³ |
| 30 | Benceno | BEN | µg/m³ |
| 35 | Etilbenceno | EBE | µg/m³ |

Atención a las unidades: el CO se expresa en **mg/m³** y el resto en **µg/m³**. Los rangos válidos por magnitud no son comparables entre sí.

---

## 9. Tablas que genera el pipeline

| Tabla | Capa | Contenido |
|---|---|---|
| `bronze_contaminacion` | Bronze | CSV horario tal cual llega, todo como texto (84.162 filas × 59 columnas) |
| `bronze_estaciones` | Bronze | Maestro de estaciones (24 × 27) |
| `bronze_meteorologia` | Bronze | Una fila por estación y hora (385.344 × 18) |
| `silver_*` | Silver | Tablas limpias, tipadas y conformes |
| `silver_*_cuarentena` | Silver | Registros que no se pueden corregir de forma fiable, con su motivo |
| `calidad_metricas` | — | Métricas de calidad antes y después de la limpieza |

Todas las tablas bronze llevan dos columnas de trazabilidad: `_ingest_ts` (momento de la carga) y `_source_file` (fichero de origen). Las fuentes que se leen con Spark llevan además `_corrupt_record`, para no perder los registros que no se puedan interpretar.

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
