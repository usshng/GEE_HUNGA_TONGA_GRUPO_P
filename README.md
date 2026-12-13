# GEE_HUNGA_TONGA_GRUPO_P

**APAIT 2026 · Grupo P · Shuhang Pan y Haoyu Dai**

Proyecto de Google Earth Engine sobre la erupción del volcán Hunga Tonga–Hunga Ha'apai (15 de enero de 2022).

## Objetivo

1. ¿Cuánta superficie emergida perdió la isla Hunga Tonga–Hunga Ha'apai con la explosión?
2. ¿Qué superficie de vegetación de Tongatapu quedó cubierta de ceniza?

## Cómo reproducir los resultados

Los dos scripts son independientes. Cada uno lleva sus puntos de validación escritos al principio, así que no hace falta crear Imports ni Assets.

1. Abrir [code.earthengine.google.com](https://code.earthengine.google.com) y crear un script vacío.
2. Copiar todo el contenido de `P1_isla_hunga_tonga.js`, pegarlo y pulsar **Run**.
3. Repetir en otro script vacío con `P2_tongatapu_ceniza.js`.

Las cifras salen en la pestaña **Console** y los mapas en el panel de capas (**Layers**).

## Script 1 · `P1_isla_hunga_tonga.js` (superficie emergida de la isla)

| Parámetro | Valor |
|---|---|
| AOI | rectángulo de -175,415 a -175,365 (longitud) y de -20,570 a -20,525 (latitud) |
| Datos | Sentinel-2 L1C (`COPERNICUS/S2_HARMONIZED`) + Cloud Score+ (cs_cdf ≥ 0,60) |
| PRE | 2021-07-01 a 2021-12-19 (25 imágenes) |
| POST | 2022-02-01 a 2022-12-31 (47 imágenes) |
| Índice | MNDWI = (B3 − B11) / (B3 + B11) |
| Umbral | Otsu (usado) comparado con el umbral 0 de la bibliografía |
| Limpieza | manchas de menos de 25 píxeles (1 ha) eliminadas |
| Escala y proyección | 20 m, EPSG:32701 |

| Qué genera | Sección del script | Resultado |
|---|---|---|
| Composiciones PRE y POST en color real | 1 (capas 1a, 1b) | mapas |
| Mapas de MNDWI | 2 (capas 2a, 2b) | mapas |
| Umbrales de Otsu | 3 | PRE 0,185 · POST 0,324 |
| Histogramas de MNDWI PRE y POST | 3 (gráficos 3a, 3b) | figuras |
| Mapa de cambio (tierra desaparecida, nueva, estable) | 4 (capa 4c) | mapa |
| Superficie emergida PRE, con error de ±1 píxel | 5 | 2,23 km² (1,90 – 2,57) |
| Superficie emergida POST, con error de ±1 píxel | 5 | 0,15 km² (0,09 – 0,22) |
| Tierra desaparecida y pérdida neta | 5 | 2,08 km² · 93,1 % |
| Comparación de umbrales (0 frente a Otsu) | 6 | PRE 0,85 / 2,23 km² · POST 0,02 / 0,15 km² |
| Apoyo visual con radar Sentinel-1 (16–31 ene 2022) | 7 | mapa |
| Validación con 67 puntos fotointerpretados | V | matriz [[33, 4], [2, 28]] · exactitud global 91,0 % · kappa 0,82 |

## Script 2 · `P2_tongatapu_ceniza.js` (vegetación de Tongatapu cubierta de ceniza)

| Parámetro | Valor |
|---|---|
| AOI | rectángulo de -175,37 a -174,89 (longitud) y de -21,29 a -21,03 (latitud) |
| Datos | Sentinel-2 L1C + Cloud Score+ (cs_cdf ≥ 0,50) + ESA WorldCover v200 |
| PRE | 2021-10-01 a 2022-01-14 (60 imágenes) |
| POST | 2022-01-16 a 2022-02-20 (26 imágenes) |
| Índice | dNDVI = NDVI PRE − NDVI POST, sobre vegetación (NDVI PRE > 0,4) |
| Umbral | Otsu (usado) comparado con media + 2σ |
| Limpieza | manchas de menos de 25 píxeles (1 ha) eliminadas |
| Escala y proyección | 20 m, EPSG:32701 |

| Qué genera | Sección del script | Resultado |
|---|---|---|
| Composiciones PRE y POST (color real y falso color) | 1 | mapas |
| Mapas de NDVI y dNDVI | 2 | mapas |
| Umbrales e histograma de dNDVI | 4 | Otsu 0,185 · media + 2σ 0,405 |
| Mapa de vegetación cubierta de ceniza | 5 | mapa |
| Vegetación analizada | 6 | 23.279 ha |
| Vegetación cubierta de ceniza (Otsu) | 6 | 4.078 ha (17,5 %) |
| Lo mismo con media + 2σ | 6 | 1.008 ha |
| Hectáreas afectadas por cobertura (gráfico) | 6 | árboles 2.345 ha · pasto 1.733 ha · matorral 0,4 ha |
| Validación con 60 puntos fotointerpretados | V | matriz [[30, 0], [13, 17]] · exactitud global 78,3 % · kappa 0,57 |

## Puntos de validación

Los puntos se dibujaron a mano en GEE mirando las composiciones PRE y POST, sin mirar el resultado. Están al principio de cada script como `puntosAfectado` y `puntosNoAfectado`:

- Isla: 30 puntos de tierra desaparecida y 37 sin cambio.
- Tongatapu: 30 puntos de vegetación afectada y 30 no afectada.

## Referencias

- Xu, H. (2006). Modification of normalised difference water index (NDWI) to enhance open water features in remotely sensed imagery. *International Journal of Remote Sensing*, 27(14), 3025–3033.
- Otsu, N. (1979). A threshold selection method from gray-level histograms. *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), 62–66.
- Braitenberg, C. (2024). *Frontiers in Earth Science*, 12:1373539. doi:10.3389/feart.2024.1373539
- Global Volcanism Program (2022). Report on Hunga Tonga-Hunga Ha'apai. *Bulletin of the Global Volcanism Network*, 47:3. doi:10.5479/si.GVP.BGVN202203-243040
- Garvin, J. B., Slayback, D. A., Ferrini, V., Frawley, J., Giguere, C., Asrar, G. R., & Andersen, K. (2018). Monitoring and modeling the rapid evolution of Earth's newest volcanic island: Hunga Tonga Hunga Ha'apai (Tonga) using high spatial resolution satellite observations. *Geophysical Research Letters*, 45(8). doi:10.1002/2017GL076621. https://ntrs.nasa.gov/citations/20180007794
- Gray, E., & Carlowicz, M. (2017). New island made of tuff stuff. NASA Earth Observatory. https://science.nasa.gov/earth/earth-observatory/new-island-made-of-tuff-stuff-91412/
- Scripts de clase de APAIT 2026 (sesiones 2 y 3).
