# 🔥 Predicción de Incendios Forestales en San Martín, Perú

[![Python](https://img.shields.io/badge/Python-3.x-blue)](https://www.python.org/)

Proyecto de *machine learning* para predecir la ocurrencia de incendios forestales en la
región **San Martín (Perú)** entre **2000 y 2024**. Combina focos de calor satelitales
(NASA FIRMS), puntos de control de no incendio generados en Google Earth Engine,
temperatura de superficie y vegetación (MODIS) y variables meteorológicas de reanálisis
(NASA POWER).

Se comparan cuatro clasificadores (XGBoost, Random Forest, Árbol de Decisión y
Regresión Logística) y se evalúa la capacidad de generalización del mejor modelo con
validación temporal y espacial independiente.

> **Advertencia:** si tu modelo predice que tu café está a punto de incendiarse,
> probablemente sea solo vapor.

---

## 🗺️ Área de estudio

El área de estudio es el **límite administrativo de la región San Martín** según
FAO GAUL 2015 (nivel 1), no un rectángulo de coordenadas. Así se excluyen las zonas
vecinas de Amazonas, Loreto, La Libertad y Huánuco.

- Archivo del límite: `NoIncendios/limite_san_martin.geojson`
- *Bounding box* del polígono: lon −77,773 a −75,496 · lat −8,797 a −5,385

Tanto los incendios (clase 1) como los no incendios (clase 0) se filtran con el mismo
polígono, de modo que ambas clases cubren exactamente la misma zona.

---

## 🔄 Flujo de trabajo

```
1. Google Earth Engine      →  NoIncendios/            (puntos de no incendio, clase 0)
2. unificacion-de-datos     →  Coordenadas/            (puntos balanceados por año)
   (hasta la celda de coordenadas)
3. descargar_appeears.py    →  MOD11A1/, MOD13Q1/      (temperatura y vegetación MODIS)
4. unificacion-de-datos     →  dataset_rutaA_completo.csv, dataset_rutaB_power_amplio.csv
   (completo; descarga NASA POWER con caché en power_cache/)
5. Notebooks de modelos     →  modelos entrenados (.json / .joblib) y tablas de resultados
6. validacion-temporal-espacial → validacion_independiente.csv
```

### 1. Puntos de no incendio (Google Earth Engine)

Script en Earth Engine (proyecto `mapa-de-deteccion-de-incedios`) que, para cada año:

- Toma el polígono de San Martín de `FAO/GAUL_SIMPLIFIED_500m/2015/level1`.
- Genera 2000 puntos aleatorios dentro del polígono.
- Descarta los que están a menos de **1 km** de un foco de calor del mismo año.
- Asigna a cada punto una fecha aleatoria dentro del año.
- Exporta `puntos_sin_incendio_sanmartin_<AÑO>.csv` y `limite_san_martin.geojson` a Drive.

Los archivos exportados van en `NoIncendios/`.

### 2. Unificación, filtro y balanceo

`unificacion-de-datos.ipynb` une los focos de calor (`Incendios/`) con los no incendios,
elimina duplicados, filtra con el polígono y balancea las clases por submuestreo de la
mayoritaria (semilla 42). Con el conjunto balanceado genera
`Coordenadas/Coordenadas_SanMartin_<AÑO>.csv`, que se usan para pedir los datos MODIS.

### 3. Descarga MODIS (AppEEARS)

AppEEARS acepta como máximo 1000 coordenadas por solicitud, por lo que la descarga se
automatiza con la API:

```bash
pip install requests pandas
python descargar_appeears.py
```

- Pide usuario y contraseña de NASA Earthdata (o `EARTHDATA_USER` / `EARTHDATA_PASS`).
- Divide cada año en partes de hasta 1000 puntos y envía una solicitud por parte y producto.
- Productos: **MOD11A1.061** (`LST_Day_1km`) y **MOD13Q1.061** (`NDVI`, `EVI`).
- Rango de fechas por año: del 15 de noviembre del año anterior al 31 de diciembre
  (cubre la ventana de 45 días previa a cada punto).
- Guarda el avance en `appeears_tareas.json`: si se interrumpe, se vuelve a ejecutar y
  continúa sin reenviar solicitudes.
- Deja los `*-results.csv` en `MOD11A1/` y `MOD13Q1/`.

### 4. Fusión MODIS + NASA POWER

- **MODIS**: unión por coordenada redondeada a 0,01° con la observación más reciente
  **estrictamente anterior** a la fecha del evento, dentro de una ventana de 45 días
  (`allow_exact_matches=False`). Así se evita que la temperatura capte el calor del propio
  incendio. Se descartan los píxeles con LST < 5 °C (contaminación por nubes). No se
  imputan valores faltantes.
- **NASA POWER** (MERRA-2): descarga diaria por celda de 0,5° × 0,625°, con caché en
  `power_cache/`. Las ventanas de 30 y 7 días excluyen el día del evento (sin *data leakage*).

Resultado:

| Conjunto | Registros | Variables | Clase 1 | Archivo |
|---|---|---|---|---|
| **Ruta A** – completa (MODIS + POWER) | 86 278 | 18 | 51,8 % | `dataset_rutaA_completo.csv` |
| **Ruta B** – amplia (solo POWER) | 89 687 | 15 | 50,0 % | `dataset_rutaB_power_amplio.csv` |

La cobertura MODIS tras la fusión es del 96,2 %. Los modelos usan la Ruta A por defecto
(variable `RUTA` al inicio de cada notebook).

---

## ⚙️ Variables

| Grupo | Variables |
|---|---|
| Geográficas y temporales | `latitude`, `longitude`, `year`, `month`, `day`, `day_of_year`, `Is_dry_season` (junio–septiembre) |
| Ópticas (MODIS) | `Temp_max` (LST diurna, °C), `NDVI`, `EVI` |
| Meteorológicas (NASA POWER, 30 días previos) | `Temp_max_avg`, `Temp_max_max`, `Humidity_avg`, `Humidity_min`, `Precip_total`, `Wind_avg`, `Wind_max` |
| Meteorológicas (7 días previos) | `Days_no_rain` (días con precipitación < 1 mm) |

`Distance_to_equator` se calcula pero se excluye de los modelos: en el hemisferio sur es
una transformación lineal exacta de la latitud.

---

## 🤖 Modelos

Partición estratificada 85/15 con semilla 42.

| Notebook | Algoritmo | Configuración |
|---|---|---|
| `XGBoost-Model.ipynb` | XGBoost | 500 árboles, profundidad 8, `learning_rate` 0,05, `subsample` y `colsample_bytree` 0,9 |
| `Random-Forest-Model.ipynb` | Random Forest | 200 árboles, profundidad 5, `class_weight='balanced'` |
| `Arbol-de-Decision-Model.ipynb` | Árbol de Decisión | profundidad 8, `class_weight='balanced'` |
| `Regresion-Logistica-Model.ipynb` | Regresión Logística | `StandardScaler`, `class_weight='balanced'`; incluye análisis VIF |

### Resultados (Ruta A, conjunto de prueba)

| Modelo | Accuracy | F1 | AUC-ROC | MCC |
|---|---|---|---|---|
| **XGBoost** | **0,901** | **0,906** | **0,966** | **0,803** |
| Árbol de Decisión | 0,840 | 0,845 | 0,913 | 0,681 |
| Random Forest | 0,833 | 0,835 | 0,908 | 0,666 |
| Regresión Logística | 0,825 | 0,834 | 0,894 | 0,650 |

### Ablación (XGBoost, media de 10 semillas)

| Configuración | Variables | F1 | AUC-ROC | MCC |
|---|---|---|---|---|
| Todas las variables | 18 | 0,908 | 0,966 | 0,807 |
| Sin meteorológicas (POWER) | 10 | 0,910 | 0,968 | 0,810 |
| Sin ópticas (MODIS) | 15 | 0,912 | 0,968 | 0,816 |
| Solo NDVI (sin EVI) | 17 | 0,909 | 0,966 | 0,809 |

En XGBoost, la estacionalidad (`Is_dry_season`) y la ubicación concentran la mayor parte
de la importancia, y las variables MODIS y POWER aportan información redundante entre sí.
En los modelos más simples, `Temp_max` es la variable más influyente.

### Validación independiente (XGBoost)

`validacion-temporal-espacial.ipynb`:

| Esquema | Accuracy | F1 | AUC-ROC | MCC |
|---|---|---|---|---|
| Partición aleatoria 85/15 | 0,902 | 0,907 | 0,965 | 0,804 |
| Holdout temporal 2000–2019 → 2020–2024 (sin `year`) | 0,851 | 0,849 | 0,932 | 0,702 |
| Origen móvil 2015–2024 | 0,862 ± 0,016 | 0,851 ± 0,037 | 0,939 ± 0,012 | 0,719 ± 0,037 |
| Bloques espaciales 4×4 (sin coordenadas) | 0,859 ± 0,032 | 0,858 ± 0,048 | 0,928 ± 0,029 | 0,711 ± 0,072 |
| Bloques espaciales 4×4 (con coordenadas) | 0,834 ± 0,053 | 0,814 ± 0,112 | 0,910 ± 0,059 | 0,663 ± 0,121 |

El modelo mantiene un AUC superior a 0,91 en años y zonas no vistas. Generaliza mejor
sin coordenadas, lo que indica que no depende de memorizar ubicaciones.

---

## 📁 Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `Incendios/` | Focos de calor MODIS de NASA FIRMS por año (`modis_AAAA_Peru.csv`), clase 1 |
| `NoIncendios/` | Puntos de no incendio de GEE por año y `limite_san_martin.geojson`, clase 0 |
| `Coordenadas/` | Puntos balanceados por año enviados a AppEEARS |
| `MOD11A1/`, `MOD13Q1/` | Resultados de AppEEARS (temperatura de superficie, NDVI y EVI) |
| `power_cache/` | Caché de NASA POWER |
| `unificacion-de-datos.ipynb` | Preparación de datos completa (CRISP-DM: *Data Preparation*) |
| `descargar_appeears.py` | Descarga automatizada de MODIS desde AppEEARS |
| `*-Model.ipynb` | Entrenamiento y evaluación de los cuatro modelos |
| `validacion-temporal-espacial.ipynb` | Validación temporal y espacial independiente |
| `dataset_ruta*.csv`, `resumen_datasets.csv` | Conjuntos finales |
| `*_rutaA.joblib`, `xgboost_rutaA.json` | Modelos entrenados |
| `ablacion_rutaA.csv`, `vif_rutaA.csv`, `coeficientes_regresion_logistica_rutaA.csv`, `comparacion_meteorologica_clases.csv`, `validacion_independiente.csv` | Tablas de resultados |
| `Artículo Empírico.docx` | Artículo del proyecto |

---

## 🚀 Instalación y uso

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter joblib geopandas requests statsmodels shap
```

**Para reproducir los resultados con los datos incluidos en el repositorio:**

1. Ejecutar `unificacion-de-datos.ipynb` completo.
2. Ejecutar los cuatro notebooks de modelos.
3. Ejecutar `validacion-temporal-espacial.ipynb`.

**Para regenerar los datos desde cero:** seguir los pasos 1 a 6 del
[flujo de trabajo](#-flujo-de-trabajo). La descarga de AppEEARS requiere una cuenta de
[NASA Earthdata](https://urs.earthdata.nasa.gov/) y puede tardar varias horas.

---

## ⚠️ Limitaciones

- La clase 0 se muestrea en todo el polígono, incluida la zona andina occidental donde
  los incendios son poco frecuentes; parte de la señal aprendida es dónde puede haber fuego.
- Los no incendios tienen fecha aleatoria dentro del año, no una ausencia de fuego
  verificada en esa fecha.
- La nubosidad de la Amazonía limita las observaciones MODIS (solo el 16,8 % de las
  lecturas diarias de LST son válidas), lo que se compensa con la ventana de 45 días.

---

## 📚 Fuentes de datos

- NASA FIRMS – focos de calor MODIS (Terra y Aqua), archivo histórico de Perú.
- MODIS MOD11A1.061 y MOD13Q1.061, vía [AppEEARS](https://appeears.earthdatacloud.nasa.gov/).
- [NASA POWER](https://power.larc.nasa.gov/) – reanálisis MERRA-2, diario.
- FAO GAUL 2015, vía Google Earth Engine.