# Pipeline de datos y modelo dimensional · Movilidad en Madrid

Trabajos en grupo 1 y 2 de la asignatura **Extracción, Transformación y Carga (ETL)** · Máster Universitario en Ciencia de Datos e Inteligencia Artificial · CUNEF Universidad · Curso 2026-27.

El proyecto construye las capas **bronze**, **silver** (Trabajo 1) y **gold** (Trabajo 2) de un lakehouse sobre tres fuentes reales de datos abiertos: el detalle de los accidentes de tráfico registrados por la Policía Municipal de Madrid, los usos diarios del servicio público de bicicleta BiciMAD y la meteorología diaria histórica de Madrid. El periodo de estudio es el año **2022 completo, del 1 de enero al 31 de diciembre** (365 días).

---

## 1. Dominio y preguntas analíticas

Preguntas que se responden con SQL sobre la capa gold (`notebooks/08_preguntas_negocio`):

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
- **Unity Catalog**: catálogo `workspace` (parámetro `catalogo`). El notebook `00_config` crea el esquema y el volumen si no existen.
- **Librería `xlrd`**: el fichero de BiciMAD es un `.xls` antiguo y pandas solo sabe leerlo con esta librería, que no viene instalada. El notebook `01` la instala en su primera celda con `%pip install xlrd`. Esa celda tiene que ejecutarse **antes** de `%run ./00_config`, porque `%pip` reinicia el intérprete de Python y borraría las variables de configuración.
- **Salida a Internet** para la API de Open-Meteo. Si no está disponible, el pipeline funciona igualmente con el JSON de respaldo guardado en el volumen (ver §6).

---

## 4. Estructura del repositorio

```
.
├── README.md
├── .gitignore
├── notebooks/
│   ├── 00_config.ipynb              # catálogo, esquema, rutas y parámetros (widgets)
│   ├── 01_extraccion_bronze.ipynb   # extracción de las 3 fuentes y tablas bronze
│   ├── 02_perfilado.ipynb           # perfilado y diagnóstico de calidad
│   ├── 03_transformacion_silver.ipynb
│   ├── 04_metricas_calidad.ipynb
│   ├── 05_gold_dimensiones.ipynb    # dimensiones (una SCD2)
│   ├── 06_gold_hechos.ipynb         # hechos con MERGE y tabla resumen
│   ├── 07_gold_calidad.ipynb        # reglas de calidad de gold
│   └── 08_preguntas_negocio.ipynb   # las 5 preguntas en SQL
├── evidencias/                      # exportaciones HTML de los notebooks ejecutados
├── docs/
│   ├── T1_Grupo_Memoria_AlbertoDeMingo_RobertoPascua.pdf
│   ├── arquitectura.png             # diagrama de arquitectura
│   ├── job_pipeline.yml             # definición del Job
│   ├── job_grafo.png
│   └── job_ejecucion.png
└── respaldo/
    └── open_meteo_madrid_2022.json  # copia de la respuesta de Open-Meteo
```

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
   | 1 | `01_extraccion_bronze` | Lee las tres fuentes y crea las tablas bronze |
   | 2 | `02_perfilado` | Perfila bronze (no forma parte del Job) |
   | 3 | `03_transformacion_silver` | Limpieza, cuarentena y capa silver |
   | 4 | `04_metricas_calidad` | Métricas de calidad antes y después |
   | 5 | `05_gold_dimensiones` | Dimensiones de gold |
   | 6 | `06_gold_hechos` | Tablas de hechos y resumen diario |
   | 7 | `07_gold_calidad` | Comprobaciones de gold; se detiene si alguna falla |
   | 8 | `08_preguntas_negocio` | Consultas SQL sobre gold |

   `00_config` no se ejecuta por separado: lo invocan los demás con `%run ./00_config`.

3. **Repetir la ejecución no duplica datos.** Bronze, silver y las dimensiones SCD1 se reescriben con `overwrite`; `dim_distrito` se actualiza con `MERGE` (SCD2) y los hechos con `MERGE` por la clave del grano.

### Job de Databricks

El Job `pipeline_movilidad_madrid` (definición en `docs/job_pipeline.yml`) tiene seis tareas con cómputo *serverless*:

```
bronze → silver → gold_dimensiones → gold_hechos → gold_calidad
                └→ metricas_calidad
```

Para crearlo, añadir en **Jobs & Pipelines** una tarea de tipo Notebook por cada paso, con esas dependencias, y los cuatro parámetros de la §6 como *Job parameters*. Las rutas de `job_pipeline.yml` apuntan a la carpeta de un usuario: hay que cambiarlas por la propia. Después, **Run now**.

---

## 6. Parámetros (`00_config`)

| Parámetro | Valor por defecto | Para qué sirve |
|---|---|---|
| `catalogo`, `esquema` (widgets) | `workspace`, `movilidad_madrid` | Destino en Unity Catalog |
| `VOLUME` | `raw` | Volumen de los ficheros de origen |
| `RUTA_ACCIDENTES`, `RUTA_BICIMAD` | fichero concreto dentro de cada carpeta | Se apunta al fichero y no a la carpeta, para no leer por error otros ficheros |
| `fecha_inicio`, `fecha_fin` (widgets) | `2022-01-01`, `2022-12-31` | Periodo de estudio. De aquí sale `DIAS_ESPERADOS` (365), que se usa en los controles automáticos |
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

**Ejecutar sin conexión en un workspace limpio.** El volumen empieza vacío: antes de lanzar el `01` hay que subir `respaldo/open_meteo_madrid_2022.json` a la carpeta `meteorologia/` del volumen.

**Cambiar el periodo.** El pipeline se ha ejecutado y comprobado con el periodo por defecto (todo 2022). El JSON guardado se identifica por el año: si se acorta el periodo dentro de 2022, en modo `cache` se reutiliza el fichero de 365 días y el control del `01` falla.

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

**Orden de las transformaciones.** En `03` la meteorología se procesa **antes** que los accidentes, porque `silver_accidentes` la necesita para comprobar la integridad referencial del día.

**Duplicados exactos.** Las 1.988 filas duplicadas se retiran y no van a cuarentena, porque no hay nada que revisar en ellas. Es una decisión discutible y se deja escrita: al no haber identificador de persona, dos personas con el mismo perfil en el mismo expediente son indistinguibles de un error de carga (1.063 de esas filas están en accidentes de un solo vehículo).

**Lo que no se corrige, se marca.** Dos columnas booleanas señalan casos dudosos sin tocar el dato: `lluvia_no_confirmada` en accidentes (91 filas en las que el parte declara lluvia, granizo o nieve y Open-Meteo da 0 mm ese día) y `sin_servicio` en BiciMAD (los 37 días de cero usos de 2020). No sabemos cuál de las dos fuentes se equivoca, así que no se decide por ellas.

**Acumulados de BiciMAD.** `silver_bicimad` no conserva los acumulados de la fuente (del mes, del año y desde el inicio): son recalculables a partir de los usos diarios. `anio` y `mes` sí se conservan, porque vienen como columnas propias del Excel.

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

## 9. Reglas de limpieza y cuarentena

El notebook `03_transformacion_silver` aplica **18 reglas** (`R01`–`R18`), en este orden: `R01`–`R05` sobre meteorología, `R06`–`R15` sobre accidentes y `R16`–`R18` sobre BiciMAD. El catálogo completo, con la dimensión y la acción de cada una, está en el **apartado 7 de la memoria** (`docs/`). Resumen de lo que hacen:

| Acción | Reglas | Qué pasa con la fila |
|---|---|---|
| Corregir | `R01`, `R06`–`R13`, `R16` | Tipado, deduplicación, nulos reales, erratas y booleanos. La fila se queda en silver |
| Cuarentena | `R02`–`R05`, `R14`, `R17` | La fila original de bronze se copia a `silver_<entidad>_cuarentena` con el `motivo` y la `fecha_ingesta`, y no entra en silver |
| Marcar | `R15`, `R18` | La fila entra en silver con una columna booleana que señala el caso dudoso |

**Ninguna fila se pierde.** El motivo de cuarentena es el primero que se cumple, en el orden del catálogo, y en las tres fuentes un `assert` comprueba que `silver + cuarentena (+ duplicados) = bronze`:

| Fuente | Bronze | Silver | Cuarentena | Duplicados retirados | Motivos de cuarentena |
|---|---|---|---|---|---|
| Accidentes | 47.053 | 45.065 | 0 | 1.988 | registro corrupto · fecha o `fecha_hora` no válidas · distrito fuera de 1-21 · día sin meteorología |
| BiciMAD | 3.999 | 3.053 | 946 | 0 | fila sin fecha (año 1900) · usos no numéricos · `usos_total` ≠ anual + ocasional |
| Meteorología | 365 | 365 | 0 | 0 | fecha no válida · valor no numérico · lluvia negativa · temperaturas incoherentes |

---

## 10. Capa silver y restricciones Delta

Las tres tablas silver van tipadas, en `snake_case`, con comentario en la tabla y en las columnas clave, etiqueta `capa` (`silver` / `cuarentena`) y etiqueta `pii = true` en `rango_edad`, `sexo` y `lesividad`.

| Tabla | Filas | Periodo | Columnas añadidas |
|---|---|---|---|
| `silver_accidentes` | 45.065 | 01/01/2022 00:25 – 31/12/2022 23:45 | `fecha_hora` (timestamp), booleanos de alcohol y droga, `lluvia_no_confirmada` |
| `silver_bicimad` | 3.053 | 23/06/2014 – 31/10/2022 | `sin_servicio` |
| `silver_meteorologia` | 365 | 01/01/2022 – 31/12/2022 | — |

Seis restricciones Delta protegen las tablas:

| Tabla | Restricción | Tipo |
|---|---|---|
| `silver_accidentes` | `fecha_hora` | `NOT NULL` |
| `silver_accidentes` | `distrito_valido` — `cod_distrito` entre 1 y 21 | `CHECK` |
| `silver_bicimad` | `fecha` | `NOT NULL` |
| `silver_bicimad` | `usos_no_negativos` — `usos_total >= 0` | `CHECK` |
| `silver_meteorologia` | `lluvia_no_negativa` — `precipitacion_mm >= 0` | `CHECK` |
| `silver_meteorologia` | `temperaturas_coherentes` — `temp_min_c <= temp_max_c` | `CHECK` |

El notebook `03` incluye la **prueba de rechazo**: un `INSERT` con `usos_total = -1` en `silver_bicimad` es rechazado por Delta y la tabla sigue con 3.053 filas antes y después.

---

## 11. Métricas de calidad antes y después

El notebook `04_metricas_calidad` guarda diez métricas en la tabla Delta `calidad_metricas`, con las columnas `tabla`, `columna`, `dimension`, `metrica`, `valor_antes`, `valor_despues` y `fecha_calculo`. «Antes» se mide sobre bronze y «después» sobre silver.

| Tabla | Columna | Dimensión | Métrica | Antes | Después |
|---|---|---|---|---|---|
| accidentes | (fila) | Unicidad | % de filas no duplicadas | 95,77 | 100,00 |
| accidentes | `hora` / `fecha_hora` | Consistencia | % de filas con fecha y hora interpretables | 100,00 | 100,00 |
| accidentes | `estado_meteorologico` | Consistencia | % de valores en el catálogo o sin dato | 98,20 | 100,00 |
| accidentes | `positiva_alcohol` | Validez | % de valores sí/no o sin dato | 100,00 | 100,00 |
| accidentes | `lesividad` | Completitud | % con dato real | 52,93 | 54,51 |
| accidentes | `rango_edad` | Completitud | % con dato real | 89,00 | 91,31 |
| accidentes | `fecha` | Integridad referencial | % de accidentes cuyo día está en meteorología | 100,00 | 100,00 |
| accidentes | `fecha` | Integridad referencial | % de accidentes cuyo día tiene dato de BiciMAD | 81,15 | 81,10 |
| bicimad | `fecha` | Validez | % de filas con fecha válida | 76,34 | 100,00 |
| meteorologia | `precipitacion_mm` | Validez | % de días con precipitación ≥ 0 | 100,00 | 100,00 |

Antes y después se miden con la misma regla. Cada ejecución se añade a la tabla con su fecha.

**«Dato real» no cuenta `NULL`, `Desconocido`, `Se desconoce` ni `Sin especificar`**, tampoco en bronze. Si se contaran como valores presentes, bronze parecería completo al 100 % y la métrica no diría nada.

**Controles automáticos.** El notebook se detiene con un `assert` si falta alguna de las cuatro dimensiones que exige el enunciado, si una métrica crítica (unicidad, validez o consistencia) empeora, o si alguna de ellas no llega al 100 % en silver.

**Lo que no mejora, y por qué.** La completitud de `lesividad` sube del 52,93 % al 54,51 % y la de `rango_edad` del 89,00 % al 91,31 %: casi nada, porque limpiar no crea información. La integridad con BiciMAD incluso baja una décima (81,15 → 81,10), ya que los 61 días que faltan en la fuente siguen faltando y al retirar los duplicados cambia el denominador. No se rellenan días para que la métrica luzca mejor.

---

## 12. Tablas que genera el pipeline

| Tabla | Capa | Contenido |
|---|---|---|
| `bronze_accidentes` | Bronze | CSV de accidentes tal cual llega, todo como texto (47.053 filas × 22 columnas) |
| `bronze_bicimad` | Bronze | Hoja `Tabla usos` del Excel de BiciMAD, todo como texto (3.999 × 24) |
| `bronze_meteorologia` | Bronze | Una fila por día de Open-Meteo (365 × 14) |
| `silver_accidentes` | Silver | Accidentes limpios y tipados (45.065) |
| `silver_bicimad` | Silver | Usos diarios limpios y tipados (3.053) |
| `silver_meteorologia` | Silver | Meteorología diaria limpia y tipada (365) |
| `silver_accidentes_cuarentena` | Silver | Filas no corregibles con su `motivo` (0) |
| `silver_bicimad_cuarentena` | Silver | Filas no corregibles con su `motivo` (946) |
| `silver_meteorologia_cuarentena` | Silver | Filas no corregibles con su `motivo` (0) |
| `calidad_metricas` | — | Las diez métricas antes y después (10 filas por ejecución) |

Todas las tablas bronze llevan dos columnas de trazabilidad: `_ingest_ts` (momento de la carga) y `_source_file` (fichero de origen). La tabla de accidentes, que se lee con Spark, lleva además `_corrupt_record`, para no perder los registros que no se puedan interpretar. Los JSON de Open-Meteo también se leen en modo `PERMISSIVE` para detectar respuestas corruptas antes de construir la tabla.

El listado de las tablas de bronze, silver y métricas, con la salida de `SHOW TABLES` y de `DESCRIBE DETAIL` sobre cada una, está al final del notebook `04_metricas_calidad`.

---

## 13. Capa gold (Trabajo 2)

Modelo en constelación: dos tablas de hechos que comparten `dim_fecha` y `dim_meteorologia`.

| Tabla | Grano (una fila por…) | Filas |
|---|---|---|
| `fact_accidente_persona` | persona implicada en un accidente de 2022 | 45.065 |
| `fact_uso_bicimad_dia` | día de 2022 con datos de BiciMAD | 304 |
| `gold_movilidad_diaria` | día de 2022 (tabla de consumo) | 365 |

| Dimensión | Tipo |
|---|---|
| `dim_fecha` | Generada, compartida |
| `dim_meteorologia` | SCD1, compartida |
| `dim_distrito` | **SCD2**: `nivel_siniestralidad` guarda historial; `nombre_distrito` se sobrescribe |
| `dim_hora`, `dim_tipo_accidente`, `dim_vehiculo`, `dim_perfil_persona`, `dim_lesividad` | SCD1 |
| `dim_condiciones` | Dimensión basura |

Las claves subrogadas se calculan con `xxhash64` (la de `dim_fecha` es `yyyyMMdd` y la de `dim_hora`, la hora). El nivel de siniestralidad se recalcula cada trimestre con los accidentes del trimestre anterior.

**Carga incremental.** Los hechos tienen una carga inicial y un lote posterior con `MERGE` que repite la última semana ya cargada. Al relanzar el mismo lote no se inserta ni actualiza nada.

**Calidad.** `07_gold_calidad` comprueba 32 reglas (unicidad, integridad referencial, completitud, exactitud de la SCD2 y sumas de control) y guarda el resultado en `calidad_gold`.

**Limitaciones.** BiciMAD no tiene noviembre ni diciembre; no publica datos por distrito ni por hora; solo se marcan los festivos nacionales; enero a marzo aparece como «sin clasificar» porque no hay datos de 2021.

La entrega del Trabajo 2 corresponde a la etiqueta **`entrega-t2`**.

---

## 14. Equipo

| Integrante | Trabajo 1 | Trabajo 2 |
|---|---|---|
| Alberto de Mingo Martín | `00_config`, `01_extraccion_bronze`, `02_perfilado` · README | Correcciones de silver y métricas, `05`–`07` y parámetros |
| Roberto Pascua | `03_transformacion_silver`, `04_metricas_calidad` | Job, `08_preguntas_negocio`, arquitectura · README |

La declaración de uso de IA está en el apartado 13 de la memoria.
