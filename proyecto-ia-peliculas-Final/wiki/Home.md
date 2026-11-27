# Análisis de películas y calificaciones con Python

**Curso:** Trabajo final
**Autor:** Jeanpierre Chipana · 

## 1. Introducción

La ciencia de datos y la Inteligencia Artificial dependen de integrar datos que casi nunca viven en un solo lugar: parte está en bases de datos y parte en archivos planos como CSV. Este proyecto reproduce ese escenario con un caso: analizar **películas** (guardadas en una base de datos SQLite) y las **calificaciones** que les dan los usuarios (guardadas en un CSV).

**Objetivo general:** integrar dos fuentes de datos mediante un campo en común, analizarlas con pandas y presentarlas con visualizaciones, usando únicamente software libre y GitHub como plataforma colaborativa.

**Objetivos específicos**
- Cargar una base de datos SQLite.
- Cargar un CSV y unirlo a la base por el campo `id_pelicula`.
- Responder preguntas de análisis con pandas.
- Generar visualizaciones con Matplotlib, Bokeh y PyGWalker.

## 2. Marco teórico de las tecnologías/librerías usadas

- **Python:** lenguaje de programación de propósito general, estándar en análisis de datos.
- **JupyterLab:** entorno interactivo basado en notebooks que combina código, resultados y texto explicativo.
- **SQLite:** motor de base de datos relacional embebido, sin servidor; toda la base vive en un solo archivo (`cine.db`). El módulo `sqlite3` viene incluido en Python.
- **SQL:** lenguaje estándar para definir (`CREATE TABLE`), insertar (`INSERT`) y consultar (`SELECT`) datos.
- **pandas:** librería para manipular datos tabulares mediante el `DataFrame`. Se usan `read_sql_query`, `read_csv`, `merge`, `groupby`, `pivot_table`.
- **Matplotlib:** librería base de gráficos estáticos en Python.
- **Bokeh:** librería de gráficos interactivos (zoom, desplazamiento, tooltips).
- **PyGWalker:** convierte un DataFrame en una interfaz de exploración visual tipo Tableau.
- **Git y GitHub:** control de versiones y plataforma colaborativa; la wiki aloja este informe.

Todas son de **software libre** (licencias BSD, MIT, Apache o de dominio público).

## 3. Descripción del dataset usado

**Dataset 1: `peliculas` (SQLite, 30 registros)**

| Campo | Tipo | Descripción |
|---|---|---|
| `id_pelicula` | INTEGER (PK) | Identificador. **Campo de unión** |
| `titulo` | TEXT | Título |
| `genero` | TEXT | Género |
| `anio` | INTEGER | Año de estreno |
| `duracion_min` | INTEGER | Duración en minutos |
| `director` | TEXT | Director |

**Dataset 2: `calificaciones.csv` (400 registros)**

| Campo | Descripción |
|---|---|
| `id_calificacion` | Identificador de la calificación |
| `id_pelicula` | Película calificada. **Campo de unión** |
| `usuario` | Nombre del usuario |
| `pais_usuario` | País del usuario |
| `puntaje` | Puntaje de 1 a 10 |
| `fecha` | Fecha de la calificación (2026) |

**Origen:** las películas son obras reales con mayor ranking de calificacion

**Dataset final:** `dataset_final.csv`, resultado del `merge`, con 400 filas y 13 columnas (se agregan `decada` y `mes`).

## 4. Descripción de los pasos realizados en el proyecto

1. **Creación de la base de datos:** `sql/01_crear_bd.sql` define la tabla `peliculas` con llave primaria y restricciones `CHECK`; `sql/02_insertar_datos.sql` inserta las 30 películas. El script `scripts/crear_bd.py` los ejecuta y genera `database/cine.db`.
2. **Generación del CSV:** `scripts/generar_calificaciones.py` produce `calificaciones.csv`.
3. **Carga de los datos:** `pd.read_sql_query` para SQLite y `pd.read_csv` para el CSV.
4. **Validación:** revisión de nulos, duplicados, rango de puntajes e integridad referencial (0 calificaciones sin película).
5. **Unión:** `pd.merge(df_calif, df_peliculas, on="id_pelicula", how="inner", validate="many_to_one")`.
6. **Consultas con pandas:** filtros, `groupby`, ranking de películas, resumen por género, país y década, y tabla dinámica.
7. **Visualizaciones:** Matplotlib, Bokeh y PyGWalker.
8. **Exportación:** se guarda `dataset_final.csv` y las imágenes en `imagenes/`.

### 4.1 Visualizaciones generadas (en el ppt)

| Gráfico | Librería | Qué muestra |
|---|---|---|
| Top 10 de películas por puntaje promedio | Matplotlib | Las mejor valoradas (mínimo 8 calificaciones) |
| Distribución de puntajes | Matplotlib | Cuántas veces se usa cada puntaje |
| Puntaje promedio por género | Matplotlib | Géneros mejor y peor valorados |
| Calificaciones por mes | Matplotlib | Evolución de la actividad en 2026 |
| Calificaciones por país (dona) | Matplotlib | Origen de los usuarios |
| Puntaje promedio por género (interactivo) | Bokeh | Igual que el anterior, con tooltips |
| Duración vs. puntaje promedio | Bokeh | Relación entre largo de la película y su valoración |
| Exploración libre | PyGWalker | Arrastrar columnas para armar gráficos propios |


## 5. Conclusiones

- La unión por `id_pelicula` entre SQLite y el CSV fue exitosa: 400 calificaciones, 0 huérfanas.
- El promedio global es **8,35 / 10**; la moda es 9.
- Mejor valoradas: *El Padrino* (9,29), *Toy Story* (9,11) y *Cadena perpetua* (9,00).
- *Crimen* (8,79) y *Thriller* (8,62) son los géneros mejor valorados; *Comedia* y *Western* los más bajos, pero con pocas calificaciones.
- El 40 % de las calificaciones proviene de Perú.
- **Limitación:** los datos de calificaciones son limitados, ya que el conjunto de datos no es lo suficientemente grande para brindar un resultado critico.
- **Trabajo futuro:** usar mayor cantidad de datos (Kaggle), ampliar la base con más tablas y aplicar un modelo de recomendación.

## 6. Bibliografía

- The pandas development team. *pandas documentation*. https://pandas.pydata.org/docs/
- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3). https://matplotlib.org/stable/
- Bokeh Development Team. *Bokeh documentation*. https://docs.bokeh.org/
- Kanaris Lab. *PyGWalker documentation*. https://docs.kanaries.net/pygwalker
- SQLite Consortium. *SQLite documentation*. https://www.sqlite.org/docs.html
- Python Software Foundation. *sqlite3 — DB-API 2.0 interface for SQLite databases*. https://docs.python.org/3/library/sqlite3.html
- Project Jupyter. *JupyterLab documentation*. https://jupyterlab.readthedocs.io/
- GitHub. *GitHub Docs*. https://docs.github.com/
