**Los ejercios se plantean como preguntas a responder** investigando y experimentando visualmente con los datos. El conjunto de las preguntas con sus respuestas formarán un informe o estudio con la intención de **aclarar el impacto de los pisos de alquiler ocasional sobre Donosti**.

El procedimiento para dar respuesta a las preguntas es el mismo en todos los casos. Hay que seguir los siguientes pasos:

1. Qué análisis o visualización responde a la pregunta
2. Qué datos necesito y dónde los encuentro
3. Qué herramientas uso para preparar los datos y producir la visualización. Qué pasos debo seguir
4. Qué herramientas uso para producir la visualización. Qué pasos debo seguir

**Índice de preguntas**  
[¿Cómo se concentra la oferta por barrios de Airbnb?](#c%C3%B3mo-se-concentra-la-oferta-por-barrios-de-airbnb)  
[¿Cómo está repartida la propiedad de los pisos de Airbnb?](#c%C3%B3mo-est%C3%A1-repartida-la-propiedad-de-los-pisos-de-airbnb)  
[¿Cuántos anuncios en Airbnb son "legales"? ¿Cuántos ilegales, no legales o alegales? ¿Cuál es la distribución de ambos tipos por barrios?](#cu%C3%A1ntos-anuncios-en-airbnb-son-legales-cu%C3%A1ntos-ilegales-no-legales-o-alegales-cu%C3%A1l-es-la-distribuci%C3%B3n-de-ambos-tipos-por-barrios)  
[¿Qué cantidad de anuncios Airbnb son pisos completos? ¿Cuántos son habitaciones?](#qu%C3%A9-cantidad-de-anuncios-airbnb-son-pisos-completos-cu%C3%A1ntos-son-habitaciones)  
[¿Qué porcentaje del total de plazas de alojamiento turístico no están "reguladas"? ¿Qué cantidad de alojamientos turísticos son pisos Airbnb?](#qu%C3%A9-porcentaje-del-total-de-plazas-de-alojamiento-tur%C3%ADstico-no-est%C3%A1n-reguladas-qu%C3%A9-cantidad-de-alojamientos-tur%C3%ADsticos-son-pisos-airbnb)  
[¿Cuánta actividad hay en Airbnb en Donosti? ¿Cuántas reservas hay en Airbnb durante un año? ¿Cuál ha sido la evolución durante los 10 últimos años?](#cu%C3%A1nta-actividad-hay-en-airbnb-en-donosti-cu%C3%A1ntas-reservas-hay-en-airbnb-durante-un-a%C3%B1o-cu%C3%A1l-ha-sido-la-evoluci%C3%B3n-durante-los-10-%C3%BAltimos-a%C3%B1os)  
[Comparativa entre capitales vascas. Comparativa con otras ciudades (Madrid, Barcelona y Mallorca)](#comparativa-entre-capitales-vascas-comparativa-con-otras-ciudades-madrid-barcelona-y-mallorca)  
[¿Cómo se anuncian los pisos? Un análisis de las palabras usadas](#c%C3%B3mo-se-anuncian-los-pisos-un-an%C3%A1lisis-de-las-palabras-usadas)  

## ¿Cómo se concentra la oferta por barrios de Airbnb?

### 1 Qué análisis o visualización responde a la pregunta

Dos análisis complementarios:
+ Un mapa en el que se vean os contornos de los barrios y los pisos de Airbnb representados por puntos. Las áreas pueden tener con un código de color que indique la cantidad de pisos de Airbnb en esa zona o la proporción de viviendas de Airbnb respecto del total. Esta segunda opción, la proporcionalidad, es más indicada para un [mapa de cloropletas](https://es.wikipedia.org/wiki/Mapa_coropl%C3%A9tico).
+ Un diagrama de barras de la cantidad de pisos airbnb por barrio.

Referencias: [Airbnb vs Berlin](http://airbnbvsberlin.com)

### 2 Qué datos necesito y dónde los encuentro

+ Listado de alojamientos de Airbnb geolocaliados (con latitud y longitud). [/data/listings_donostia_simple.csv](https://raw.githubusercontent.com/montera34/airbnbeuskadi/master/data/listings_donostia_simple.csv)
+ Contorno de barrios. https://github.com/montera34/airbnbeuskadi/blob/master/data/original/BARRIOS_EUSTAT_5000_ETRS89.zip

Con estos datos podremos calcular:
+ Número de alojamientos de Airbnb por barrio. 

Para la proporción de viviendas de Airbnb respecto del total:
+ [Número de viviendas por barrio](http://opendata.euskadi.eus/catalogo/-/viviendas-de-la-c-a-de-euskadi-por-barrios-de-los-municipios-de-mas-de-10-000-habitantes-segun-tipo-y-caracteristicas-de-las-viviendas-familiares-principales/). Viviendas de la C.A. de Euskadi por barrios de los municipios de más de 10.000 habitantes. Los datos en limpios en .csv utilizable: [/data/viviendas-barrios-donostia.csv](https://raw.githubusercontent.com/montera34/airbnbeuskadi/master/data/viviendas-barrios-donostia.csv)

### 3 Qué herramientas uso para preparar los datos. Qué pasos debo seguir

**Número de pisos Airbnb por barrio**  
Los datos disponibles de Airbnb no están segmentados por barrio. Para calcular el número de alojamienos por barrio vamos a usar Carto (como método alternativo podemos usar QGIS).

Opcional: Sin embargo los alojamientos sí que tienen asociado el código postal. Habría que hacer una tabla de equivalencia entre barrios y códigos postales. Con esta tabla podemos recorrer los registros de Inside Airbnb y añadir una columna que sea barrio. Esta unión de tablas puede ralizarse con QGIS.

**Contorno de barrios**  
Para poder usar el shapefile de barios de Donostia - San Sebastián (ftp://ftp.geo.euskadi.eus/cartografia/Limites/Unidades_estadisticas/BARRIOS_EUSTAT_5000_ETRS89.zip) hace falta cambiar su sistema de proyección a "EPSG:25830 Name:ETRS89 / UTM zone 30N". Eso se puede hacer desde QGIS. Una vez se a añadido la capa, se hacé click sobre ella y botón derecho para acceder al menú "Set layer CRS". Una vez abierta esa ventana se filtra por "EPSG:25830" para encontrar y aplicar la proyección deseada.

Ahora que tiene su proyección correcta aparecerá donde debe en el mapa (por defecto QGIS utiiza la proyección "EPSG:4326, WGS84". Ahora tenemos que salvar de nuevo la capa ("save as" con el botón derecho sobre el nombre de la capa) y salvarlo como "ESRI shapefile" seleccionando como CRS "EPSG:4326, WGS84").

Por último hay que comprimir los archivos generados en un ZIP [/data/BARRIOS_EUSTAT_5000_WGS84.zip](https://github.com/montera34/airbnbeuskadi/raw/master/data/BARRIOS_EUSTAT_5000_WGS84.zip)para poder subirlo a Carto.com, herramienta que usaremos para hacer el mapa.

Este archivo contendrá todos los barrios de Euskadi. Se puede editar la tabla asociada a esa capa en QGIS [a completar explicación] y quitar todos los barrios que no nos interesen para dejar solamente los barrios de Donostia. El archivo con solo los barrios de Donostia puedes descargarlo aquí [/data/barrios-donostia.zip](https://github.com/montera34/airbnbeuskadi/raw/master/data/barrios-donostia.zip).

### 4 Qué herramientas uso para producir la visualización. Qué pasos debo seguir

**Mapa de cloropletas 1: número de puntos en cada región**  
Para producir el mapa usaremos Carto.com. Si no lo hemos hecho ya, añadimos a nuestro listado de datasets los datos que necesitamos: el archivos ZIP con los contornos de los barrios y el CSV con los alojamientos de Airbnb. A continuación creamos un mapa y le añadimos cada uno de los dataset como capa.

Crea la columna `alojamientos` en la tabla de los contornos `barrios-donostia`, ponla como valor numérico y se ejecuta este el script de SQL desde la capa `barrios-donostia`:

`UPDATE barrios-donostia SET alojamientos = (SELECT count(*) FROM listings_donostia_simple WHERE ST_Intersects(the_geom, barrios-donostia.the_geom))`

Donde `barrios-donostia` son los contornos y `listings_donostia_simple` los puntos.

Este script de SQL llenará la columna `alojamientos` con  el número de puntos que haya en cada contorno. Si visitas de nuevo la tabla de datos `barrios_donostia` podrás ver lo datos que hay en la columna `alojamientos`. Nota: insideairbnb a veces posiciona los puntos en el mar (y por tanto fuera de la zona delimitada como barrio) por lo tanto el número total de puntos será algo menor que el total de alojamientos listados en airbnb.

Manual en youtube para hace mapa de cloropletas a partir de puntos y regiones en Carto: https://youtu.be/ULZE7pUW4y4 

**Mapa de cloropletas 2: proporción de pisos por barrio**

Para hacer este paso necesitamos unir información que está en diferentes archivos. En concreto necesitmos hacer la ecuación: nº de alojamientos de airbnb / nº viviendas para cada barrio. Los datos de nº de viviendas por barrio los tenemos en viviendas_barrios_donostia.csv en la columna `total`. Tenemos que pasar esos datos a la tabla de datos de `barrios_donostia`. (ojo: puedes meter esos datos en Carto "a mano". Son sólo 18 valores). 

Primero tenemos que añadir al mapa de carto la base de `datos viviendas_barrios_donostia`.

Usaremos el siguiente script (un _join_) para unir ambas tablas:

`UPDATE barrios_donostia SET viviendas_join = viviendas_barrios_donostia.total `FROM viviendas_barrios_donostia WHERE barrios_donostia.bar_ds_o = viviendas_barrios_donostia.barrios`

que traducido a lenguaje común significa: actualiza (UPDATE) la tabla `barrios_donostia` y pon (SET) el número de viviendas por barrio de la tabla `viviendas_barrios_donostia` (el nombre de la columna es `total`) (FROM) en las filas donde coincidan la columna `bar_ds_o` (nombre del barrio) de un archivo con la columna `barrios` de otro (WHERE).

De este modo tendremos los datos de viviendas por barrio en la tabla de contornos de barrios.

Manual: para _join_: https://carto.com/academy/courses/sql-postgis/joining-data

Luego calcular el porcentaje con otro script que divide una columna por otra (nº de alojamientos de airbnb / nº viviendas para cada barrio). Antes de esta operación hay que crear la coluna `percent_turisticas`:

`UPDATE barrios_donostia SET percent_turisticas = alojamientos * 100 / viviendas`

Esto es, en la tabla de los contornos de los barrios mete en la recién creada columna percent_turisticas el resultado de dividir el número de viviendas por el total de viviendas en ese barrio viviendas.

Ya solo nos queda hacer el mapa de cloropletas utilizando la variable `percent_turistica`.

Nota: tanto el contar puntos en polígonos como unir tablas con una variable en común se puede hacer ahora desde la interfaz gráfica de Carto.com:

**Gráfico de barras**  

Con los datos que hemos calculado en Carto podemos descargarlos y utilizar cualquier programa de hojas de cálculo para generar un gráfico de barras.

En Carto: ve a modo Data view (tabla) de la capa `barrios_donostia` y en el menú Edit > Export Layer y descarga la capa como .csv. 

## ¿Cómo está repartida la propiedad de los pisos de Airbnb?

### 1 Qué análisis o visualización responde a la pregunta
Tres análisis complementarios:
+ Un mapa en el que se vean los pisos Airbnb representados por puntos siguiendo un código de color en función del propietario. Cada propietario en una capa que se puede activar y desactivar. Referencia: [Reportaje de El Español](http://datos.elespanol.com/proyectos/airbnb/).
+ Un diagrama de barras o de tarta representando la cantidad de anuncios de los 10 usuarios con más anuncios. Referencia: [Airbnb vs Berlin](http://airbnbvsberlin.com).
+ Frases que cuenten el porcentaje sobre el total de pisos en manos de los 10, los 20, los 50... usuarios con más pisos. Referencia: [Estudio previo de numeroteca](https://numeroteca.github.io/airbnb-donostia-euskadi.html).

### 2 Qué datos necesito y dónde los encuentro
+ Número de anuncios (listings en el argot Airbnb) por usuario.
+ Total de anuncios Airbnb y número total de usuarios.

### 3 Qué herramientas uso para preparar los datos. Qué pasos debo seguir

### 4 Qué herramientas uso para producir la visualización. Qué pasos debo seguir


## ¿Cuántos anuncios en Airbnb son "legales"? ¿Cuántos ilegales, no legales o alegales? ¿Cuál es la distribución de ambos tipos por barrios?

### 1 Qué análisis o visualización responde a la pregunta
+ Una frase del tipo: "El X% de los pisos de Donosti anunciados en Airbnb tienen licencia." Y una explicación escrita de lo que significa tener licencia.
+ Un mapa con las áreas de los barrios de fondo y los pisos de Airbnb representados por puntos en dos colores: con y sin licencia.

### 2 Qué datos necesito y dónde los encuentro
+ Total anuncios en Airbnb
+ Total anuncios con licencia

### 3 Qué herramientas uso para preparar los datos. Qué pasos debo seguir
Variables requires_licence y license del archivo listings de Inside Airbnb.

### 4 Qué herramientas uso para producir la visualización. Qué pasos debo seguir


## ¿Qué cantidad de anuncios Airbnb son pisos completos? ¿Cuántos son habitaciones?

### 1 Qué análisis o visualización responde a la pregunta
+ Una frase del tipo: "Tantos anuncios, el X% del total de Donosti, son pisos completos."

### 2 Qué datos necesito y dónde los encuentro
+ Total de anuncios en Airbnb
+ Clasificación de anuncios por tipo: piso, habitación...

### 3 Qué herramientas uso para preparar los datos. Qué pasos debo seguir
Variables property_type del archivo listings de Inside Airbnb.

### 4 Qué herramientas uso para producir la visualización. Qué pasos debo seguir


## ¿Qué porcentaje del total de plazas de alojamiento turístico no están "reguladas"? ¿Qué cantidad de alojamientos turísticos son pisos Airbnb?

### 1 Qué análisis o visualización responde a la pregunta
+ Una frase del tipo: "Tantos alojamientos de un total de tanto, el X%, no están regulados. De los no regulados, tantos son pisos anunciados en Airbnb."

### 2 Qué datos necesito y dónde los encuentro
+ Cantidad total alojamientos turísticos, y cantidad con licencia.
+ Cantidad total de anuncios en Airbnb, y cantidad con licencia.

### 3 Qué herramientas uso para preparar los datos. Qué pasos debo seguir
### 4 Qué herramientas uso para producir la visualización. Qué pasos debo seguir


## ¿Cuánta actividad hay en Airbnb en Donosti? ¿Cuántas reservas hay en Airbnb durante un año? ¿Cuál ha sido la evolución durante los 10 últimos años?

### 1 Qué análisis o visualización responde a la pregunta
Para medir la actividad podemos tomar como indicador el número de reservas en Airbnb. Como en Airbnb es obligatorio dejar un comentario tras haber estado 
### 2 Qué datos necesito y dónde los encuentro
+ Cantidad total de comentarios.

### 3 Qué herramientas uso para preparar los datos. Qué pasos debo seguir
### 4 Qué herramientas uso para producir la visualización. Qué pasos debo seguir


## Comparativa entre capitales vascas. Comparativa con otras ciudades (Madrid, Barcelona y Mallorca)

### 1 Qué análisis o visualización responde a la pregunta
### 2 Qué datos necesito y dónde los encuentro
### 3 Qué herramientas uso para preparar los datos. Qué pasos debo seguir
### 4 Qué herramientas uso para producir la visualización. Qué pasos debo seguir


## ¿Cómo se anuncian los pisos? Un análisis de las palabras usadas