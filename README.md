# Minitarea 5: el MOID de las NEAs

Minitarea 5 de Mecánica Celeste (2026-2), Universidad de Antioquia, profesor Jorge I. Zuluaga. Autor: Mateo Chavarria Gonzalez.

Se calcula el MOID (Minimum Orbital Intersection Distance) de tres asteroides cercanos a la Tierra, 4197 Morpheus, 2202 Pele y 3199 Nefertiti, respecto a la Tierra y a Júpiter. Los resultados se comparan con los MOID publicados en el Small-Body Database (SBDB) del JPL.

## Qué hace

1. Genera la órbita de cada asteroide como una lista de 1200 puntos con la parametrización perifocal, rotada al sistema astronómico con sus elementos orbitales del SBDB.
2. Consulta a JPL Horizons el vector de estado y el periodo de la Tierra y de Júpiter en J2000, y genera sus órbitas integrando con Delambre-Verlet un periodo completo.
3. Busca la distancia mínima entre dos órbitas por etapas, de una malla gruesa a una fina, en vez de comparar los 1200 × 1200 pares de puntos.
4. Compara los resultados con el SBDB y grafica las cinco órbitas con los segmentos de distancia mínima.

## Resultado

| Asteroide | MOID con la Tierra (UA) | SBDB | MOID con Júpiter (UA) | SBDB |
|---|---|---|---|---|
| 4197 Morpheus | 0.0986 | 0.0986 | 1.2746 | 1.2743 |
| 2202 Pele | 0.1436 | 0.1431 | 2.0221 | 2.0101 |
| 3199 Nefertiti | 0.2156 | 0.2154 | 3.6169 | 3.6077 |

Con la Tierra los resultados coinciden con el SBDB hasta la tercera cifra decimal. Con Júpiter las diferencias llegan a 0.01 UA.

## Contenido

| Archivo | Qué es |
|---|---|
| `El_MOID_de_las_NEAs.ipynb` | Notebook de la minitarea. |
| `LICENSE` | Licencia MIT. |

## Cómo correrlo

Se escribió y corrió en Google Colab. Abre el notebook y ejecuta las celdas en orden; la primera instala `pymcel` y `spiceypy`. Necesita conexión a internet para consultar Horizons.

## Fuentes

- [pymcel](https://pypi.org/project/pymcel/) y [SpiceyPy](https://spiceypy.readthedocs.io), para las constantes, la consulta a Horizons y la matriz de rotación.
- [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/), para los vectores de estado y el periodo de la Tierra y de Júpiter.
- [JPL Small-Body Database](https://ssd.jpl.nasa.gov/tools/sbdb_lookup.html), para los elementos orbitales y los MOID publicados.
- Notebooks y notas de clase del curso (prof. Zuluaga).

## Uso de IA

Se usó Claude (Anthropic) como asistente para el código de las gráficas, la revisión de la búsqueda por etapas y la redacción de las celdas de texto. Los detalles están en la declaración del notebook.

## Licencia

MIT, © 2026 Mateo C. Gonzalez. Ver [`LICENSE`](LICENSE).
