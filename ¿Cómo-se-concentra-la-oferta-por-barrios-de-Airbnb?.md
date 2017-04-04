**Dificultad**: *ALTA*

# 1 Qué análisis o visualización responde a la pregunta

Dos análisis complementarios:
+ Un mapa en el que se vean os contornos de los barrios y los pisos de Airbnb representados por puntos. Las áreas pueden tener con un código de color que indique la cantidad de pisos de Airbnb en esa zona o la proporción de viviendas de Airbnb respecto del total. Esta segunda opción, la proporcionalidad, es más indicada para un [mapa de coropletas](https://es.wikipedia.org/wiki/Mapa_coropl%C3%A9tico).
+ Un diagrama de barras de la cantidad de pisos airbnb por barrio.

Referencias: [Airbnb vs Berlin](http://airbnbvsberlin.com)

# 2 Qué datos necesito y dónde los encuentro

+ Listado de alojamientos de Airbnb geolocaliados (con latitud y longitud). [/data/listings_donostia_simple.csv](https://raw.githubusercontent.com/montera34/airbnbeuskadi/master/data/listings_donostia_simple.csv)
+ Contorno de barrios. https://github.com/montera34/airbnbeuskadi/blob/master/data/original/BARRIOS_EUSTAT_5000_ETRS89.zip

Con estos datos podremos calcular:
+ Número de alojamientos de Airbnb por barrio. 

Para la proporción de viviendas de Airbnb respecto del total:
+ [Número de viviendas por barrio](http://opendata.euskadi.eus/catalogo/-/viviendas-de-la-c-a-de-euskadi-por-barrios-de-los-municipios-de-mas-de-10-000-habitantes-segun-tipo-y-caracteristicas-de-las-viviendas-familiares-principales/). Viviendas de la C.A. de Euskadi por barrios de los municipios de más de 10.000 habitantes. Los datos en limpios en .csv utilizable: [/data/viviendas-barrios-donostia.csv](https://raw.githubusercontent.com/montera34/airbnbeuskadi/master/data/viviendas-barrios-donostia.csv)

# 3 Qué herramientas uso para preparar los datos. Qué pasos debo seguir

**Número de pisos Airbnb por barrio**  
Los datos disponibles de Airbnb no están segmentados por barrio. Para calcular el número de alojamienos por barrio necesitamos calcular cuantos puntos en cada polígono (barrio).

Nota: los puntos de los alojamientos descargados por InsideAirbnb tienen una ubicación aproximada. Según su propia web: 
"Location information for listings are anonymized by Airbnb. In practice, this means the location for a listing on the map, or in the data will be from 0-450 feet (150 metres) of the actual address. Listings in the same building are anonymized by Airbnb individually, and therefore may appear "scattered" in the area surrounding the actual address". Por tanto algunos pisos están ubicados fuera del barrio que les corresponde, incluso en el mar, lo cual hace que los números de alojamientos por barrios en los análisis que vamos a a realizar dejen algunos alojamientos fuera.

Opcional: Sin embargo los alojamientos sí que tienen asociado el código postal. Habría que hacer una tabla de equivalencia entre barrios y códigos postales. Con esta tabla podemos recorrer los registros de Inside Airbnb y añadir una columna que sea barrio. Esta unión de tablas puede ralizarse con QGIS.

**Contorno de barrios**  
Para poder usar el shapefile de barios de Donostia - San Sebastián (ftp://ftp.geo.euskadi.eus/cartografia/Limites/Unidades_estadisticas/BARRIOS_EUSTAT_5000_ETRS89.zip) hace falta cambiar su sistema de proyección a "EPSG:25830 Name:ETRS89 / UTM zone 30N". Eso se puede hacer desde QGIS. Una vez se a añadido la capa, se hacé click sobre ella y botón derecho para acceder al menú "Set layer CRS". Una vez abierta esa ventana se filtra por "EPSG:25830" para encontrar y aplicar la proyección deseada.

Ahora que tiene su proyección correcta aparecerá donde debe en el mapa (por defecto QGIS utiiza la proyección "EPSG:4326, WGS84". Ahora tenemos que salvar de nuevo la capa ("save as" con el botón derecho sobre el nombre de la capa) y salvarlo como "ESRI shapefile" seleccionando como CRS "EPSG:4326, WGS84").

Por último hay que comprimir los archivos generados en un ZIP [/data/BARRIOS_EUSTAT_5000_WGS84.zip](https://github.com/montera34/airbnbeuskadi/raw/master/data/BARRIOS_EUSTAT_5000_WGS84.zip)para poder subirlo a Carto.com, herramienta que usaremos para hacer el mapa.

Este archivo contendrá todos los barrios de Euskadi. Se puede editar la tabla asociada a esa capa en QGIS [a completar explicación] y quitar todos los barrios que no nos interesen para dejar solamente los barrios de Donostia. El archivo con solo los barrios de Donostia puedes descargarlo aquí [/data/barrios-donostia.zip](https://github.com/montera34/airbnbeuskadi/raw/master/data/barrios-donostia.zip).

# 4 Qué herramientas uso para producir la visualización. Qué pasos debo seguir

## Número de puntos en cada barrio (polígono)

Necesitamos calcular los puntos (alojamientos) de Airbnb en cada polígono (barrio).

### Modo script (Carto.com)

Este modo requiere ejecutar comandos en SQL para unir los datos desde Carto.com.

Crea la columna `alojamientos` en la tabla de los contornos `barrios-donostia`, ponla como valor numérico y se ejecuta este el script de SQL desde la capa `barrios-donostia`:

`UPDATE barrios-donostia SET alojamientos = (SELECT count(*) FROM listings_donostia_simple WHERE ST_Intersects(the_geom, barrios-donostia.the_geom))`

Donde `barrios-donostia` son los contornos y `listings_donostia_simple` los puntos.

Este script de SQL llenará la columna `alojamientos` con  el número de puntos que haya en cada contorno. Si visitas de nuevo la tabla de datos `barrios_donostia` podrás ver lo datos que hay en la columna `alojamientos`. Nota: insideairbnb a veces posiciona los puntos en el mar (y por tanto fuera de la zona delimitada como barrio) por lo tanto el número total de puntos será algo menor que el total de alojamientos listados en airbnb.

### Modo Builder (Carto.com)

Este modo utiliza la interfaz gráfica nueva de Carto.com.

1. Sube a tus bases de datos los archivos: `barrios-donsotia.zip` y `listings_donostia_simple.csv`
2. Crea un mapa y añade como capas `barrios-donsotia` y `listings_donostia_simple`
3. Sitúate en la capa `barrios-donsotia` y ve a "Analysis". Añade "add" nuevo análisis.
4. Selecciona el modo "Intersect second layer. Intersect with a second layer and calculate aggregations on the fly".
5. En el menú desplegado debes tener: 
Aggregate intersection: Base layer - barrios_donostia; Intersect Layer - listings_donostia_simple
Measure by: Operation - COUNT.
6. Click en "Apply". Eso generará una nueva columna en la base de datos llamada "count_values". 
7. Entra en el modo tabla y cambia el nombre de la columna. Llámala "alojamientos_airbnb".


Extra: 8. Puedes repetir el paso 5 pero ahora para usando COUNT y seleccionando la variable "accomodates" (plazas) para que sume todas las plazas por barrio: Measure by: Operation - sum(accommodates). Generará la columna "sum_accommodates". Para hacer esto tienen que añadir otro análisis.



### Modo Editor(Carto.com)

Este modo utiliza la interfaz gráfica antigua de Carto.com. Algunos usuarios antiguos aún no tienen el modo "Builder".

1. Entra en el modo dataview del archivo de contornos de barrios de Donostia `barrios_donostia`.
2. Haz click en el icono "merge datasets" de abajo a la derecha.
![merge-datasets-carto](https://montera34.com/wp-content/uploads/2017/03/merge-datasets-carto_0.png)
3. Selecciona la opción "Spatial join. Measure the number of intesecting records between two datasets (ex. count point inside polygons)".
![merge-datasets-carto](https://montera34.com/wp-content/uploads/2017/03/merge-datasets-carto_1.png)
4. A la izquierda tendrás la base de datos de los barrios de Donostia (activa todos los campos). A la derecha selecciona la base de datos de los puntos, en nuestro caso `listings_donostia_simple`. Selecciona la opción "COUNT" de abajo.
![merge-datasets-carto](https://montera34.com/wp-content/uploads/2017/03/merge-datasets-carto_2.png)
5. Click en "Merge datasets". La columna "intersect_count" de la nueva base de datos creada, voila, `barrios_donostia_merge` tiene el número de alojamientos en cada barrio. 
![merge-datasets-carto](https://montera34.com/wp-content/uploads/2017/03/merge-datasets-carto_4.png)
Puedes cambiar el nombre de la columna por "viviendas_airbnb" o el nombre que quieras, para saber lo que contiene.

Extra: para calcular el número de plazas (la variable `accommodates`) seguiremos el mismo proceso pero en el paso 4. seleccionaremos la variable `accommodates` y la opción "SUM" para que sume todas las plazas que hay en esos alojamientos.


### Modo interfaz gráfica (QGIS)

Se pueden contar puntos en polígonos con QGIS. USa la opción que encontrarás en el menú: Processing Toolbox -> QGIS Geoalgorithms -> Vector. Instrucciones: http://gis.stackexchange.com/questions/213186/how-to-count-points-in-polygons-with-qgis#213193

-----
Manual en youtube para hace mapa de coropletas a partir de puntos y regiones en Carto: https://youtu.be/ULZE7pUW4y4 

## Proporción de pisos por barrio 2

Para hacer este paso necesitamos unir información que está en diferentes archivos. En concreto necesitamos hacer la ecuación: nº de alojamientos de airbnb / nº viviendas para cada barrio. Los datos de nº de viviendas por barrio los tenemos en viviendas_barrios_donostia.csv en la columna `total`. Tenemos que pasar esos datos a la tabla de datos de `barrios_donostia`. 

### Modo manual
Puedes meter esos datos en Carto "a mano" en la tabla de valores. Añade columna y edita todos los campos. Copia pega. Son sólo 18 valores. Fácil.

Pero más fácil todavía lo siguiente:
1. Descarga la tabla generada en el anterior ejercicio en table. Es la tabla de contornos de barrios que ahora incluye los valores de alojamientos por barrio.
2. Edita con un editor de hojas de cálculo y añade los valores a cada barrio de los datos de [/data/viviendas-barrios-donostia.csv](https://github.com/montera34/airbnbeuskadi/blob/master/data/viviendas-barrios-donostia.csv)
3. Crea una columna `percent_turisticas` y haz el cálculo: 100 * `(viviendas airbnb / viviendas totales)` para calcular el porcentaje.
4. Salva la tabla como .csv y súbela a carto.

### Modo script (Carto.com)
**Junta dos tablas**
Primero tenemos que añadir al mapa de carto la base de datos `viviendas_barrios_donostia`. Esta base de datos contiene el número de viviendas por barrio.

Usaremos el siguiente script (un _join_) para unir ambas tablas:

`UPDATE barrios_donostia SET viviendas_join = viviendas_barrios_donostia.total `FROM viviendas_barrios_donostia WHERE barrios_donostia.bar_ds_o = viviendas_barrios_donostia.barrios`

que traducido a lenguaje común significa: actualiza (UPDATE) la tabla `barrios_donostia` y pon (SET) el número de viviendas por barrio de la tabla `viviendas_barrios_donostia` (el nombre de la columna es `total`) (FROM) en las filas donde coincidan la columna `bar_ds_o` (nombre del barrio) de un archivo con la columna `barrios` de otro (WHERE).

De este modo tendremos los datos de viviendas por barrio en la tabla de contornos de barrios.

**Calcula porcentaje de alojamientos de Airbnb por el total de viviendas**

Luego nos queda calcular el porcentaje con otro script que divide una columna por otra (nº de alojamientos de airbnb / nº viviendas para cada barrio). Antes de esta operación hay que crear la coluna `percent_turisticas`:

`UPDATE barrios_donostia SET percent_turisticas = alojamientos * 100 / viviendas`

Esto es, en la tabla de los contornos de los barrios mete en la recién creada columna percent_turisticas el resultado de dividir el número de viviendas por el total de viviendas en ese barrio viviendas. Multiplica por 100 para obtener el porcentaje.

---
Manual: para _join_: https://carto.com/academy/courses/sql-postgis/joining-data

### Modo Builder (Carto.com) 

Tienes que unir los datos incluidos en dos tablas diferentes: la tabla de `barrios_donostia` con el número de viviendas por barrio de la tabla `viviendas_barrios_donostia`.

1. Entra en el modo dataview del archivo de contornos de barrios de Donostia.
2. Haz click en el icono "merge datasets" de abajo a la derecha.
![merge-datasets-carto](https://montera34.com/wp-content/uploads/2017/03/merge-datasets-carto_0.png)
3. Selecciona la opción "Column join. Merge two datasets based on a shared value (ex. ISO codes in both datasets)".
![merge-datasets-carto](https://montera34.com/wp-content/uploads/2017/03/merge-datasets-carto_1.png)
4.  A la izquierda selecciona `barrios_donostia` y la variable `bar_ds_o` (que contiene el nombre de los barrios) y a la derecha la tabla "viviendas_barrios_donostia" y la variable `barrios`. Click en "next".
![merge-datasets-carto](https://montera34.com/wp-content/uploads/2017/04/merge-datasets-carto_5.png)
5. Selecciona las variables de ambas tablas que quieras incluir. De la izquierda todas, y de la derecha todas menos "barrios" ya que si la incluyes estarías duplicando el nombre del barrio. CLick en "merge data sets".
![merge-datasets-carto](https://montera34.com/wp-content/uploads/2017/04/merge-datasets-carto_6.png)
6. Renombra la tabla para saber lo que inclute: barrios_donostia_viviendas_airbnb_normales

## Calcula porcentaje de alojamientos de Airbnb por el total de viviendas

Luego nos queda calcular el porcentaje con otro script que divide una columna por otra (nº de alojamientos de airbnb / nº viviendas para cada barrio). Antes de esta operación hay que crear la coluna `percent_turisticas`:

`UPDATE barrios_donostia SET percent_turisticas = alojamientos * 100 / viviendas`

Esto es, en la tabla de los contornos de los barrios mete en la recién creada columna percent_turisticas el resultado de dividir el número de viviendas por el total de viviendas en ese barrio viviendas. Multiplica por 100 para obtener el porcentaje.

Ya solo nos queda hacer el mapa de coropletas utilizando la variable `percent_turistica`.


## Mapa de coropletas 3 

Ya solo nos queda hacer el mapa de coropletas utilizando la variable `percent_turistica`.

## Gráfico de barras  

Con los datos que hemos calculado en Carto podemos descargarlos y utilizar cualquier programa de hojas de cálculo para generar un gráfico de barras.

En Carto: ve a modo Data view (tabla) de la capa `barrios_donostia` y en el menú Edit > Export Layer y descarga la capa como .csv.