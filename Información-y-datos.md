En esta wiki puedes encontrar toda la información práctica relacionada con el taller.

## Contexto: el impacto de Airbnb
+ [Dormir en el limbo: radiografía de Airbnb](http://datos.elespanol.com/proyectos/airbnb/). Reportaje de El Español
+ [Estudio sobre Mallorca con datos de Inside Airbnb](https://terraferida.cat/2017/03/25/desmuntant-airbnb/)
+ [Plan Especial Urbanístico de Alojamiento Turístico (PEUAT) de Barcelona](http://ajuntament.barcelona.cat/pla-allotjaments-turistics/es/). Explicación gráfica de las medidas de zonificación puestas en marcha en Barcelona para controlar los efectos de los pisos turísticos en los diferentes barrios.
+ [Airbnb vs. Berlin](http://airbnbvsberlin.com/). Informe gráfico de la situación del alquiler de pisos airbnb en Berlin.

## Situación en Euskadi

### Noticias
+ [Esta semana entra en vigor la nueva Ley de Turismo](http://www.euskadi.eus/gobierno-vasco/-/noticia/2016/esta-semana-entra-en-vigor-la-nueva-ley-de-turismo/). 29 de agosto de 2016
+ [El precio de los alquileres sube en Donosti un 17%](https://www.idealista.com/news/inmobiliario/vivienda/2017/01/16/744939-el-precio-de-los-alquileres-se-dispara-un-15-9-en-2016-madrid-y-barcelona-en-maximos)

### Documentos
+ [Ley de turismo del País Vasco 2016](https://www.euskadi.eus/y22-bopv/es/bopv2/datos/2016/08/1603545a.shtml). Boletín Oficial del País Vasco
+ [Declaración responsable obligatoria para el desarrollo de actividades turísticas en Euskadi](http://www.euskadi.eus/gobierno-vasco/-/contenidos/autorizacion/tu_ap_declaracion_actividad/es_ap/declaracion_dedicacion_actividad_apartamentos.html)
+ [Trámites a realizar para cumplir la Ley de turismo del País Vasco si se tiene un piso en alquiler vacacional](http://www.mkrsoluciones.com/blog/airbnb-bilbao-la-nueva-ley-turismo-euskadi), según una arquitecta.

### Análisis y visualización de datos
+ [Euskadi en Inside Airbnb](http://insideairbnb.com/euskadi/).
+ [Bilbao Airbnb Data and Analytics](https://www.airdna.co/city/es/bilbao). Abril 2017
+ [Donosti Airbnb Data and Analytics](https://www.airdna.co/city/es/donostia-san-sebastian).Abril 2017.
+ [¿Cuál es la edad de tus vecinos?](http://www.elconfidencial.com/espana/2017-02-19/edad-mayoritaria-barrios-espana-padron_1333798/) Gráfico de edad por barrios.

## Datos

### Scraping

**Python**
+ Webscraping with scrapy http://www.verginer.eu/blog/web-scraping-airbnb/ + https://github.com/verginer/bnb_scrapy_tutorial

**Ruby**
+ Tutorial: Web Scraper: AirBnB https://medium.com/@tabor_francesca/web-scraper-airbnb-24d67939b08a

### Fuentes

+ [Inside Airbnb](http://insideairbnb.com/).
+ [Open Data Euskadi](http://opendata.euskadi.eus)
+ [Donostiako Udala. Ayuntamiento de San Sebastian](https://www.donostia.eus)
+ [API de Airbnb](https://api.airbnb.com/). Manuales no oficiales para usar la API: https://stevesie.com/apps/airbnb-api | http://airbnbapi.org

### Datos ya tratados, listos para ser usados

+ [Datos de Airbnb en Euskadi](https://github.com/montera34/airbnbeuskadi/tree/master/data). Proporcionados por Insideairbnb. 
[Leyenda](https://github.com/montera34/airbnbeuskadi/blob/master/data/listings_legend.md) para entender los archivos. Limpiados por nosotros en dos archivos:
  + Todos los campos. https://github.com/montera34/airbnbeuskadi/blob/master/data/listings_euskadi.csv
  + Eliminados los campos que dan problemas por comillasmal escapadas. https://github.com/montera34/airbnbeuskadi/blob/master/data/listings_euskadi_simple.csv
+ Contornos de barrios en Donostia. [Shapefile en .zip](https://github.com/montera34/airbnbeuskadi/raw/master/data/barrios-donostia.zip).
+ Contornos de barrios en Euskadi. [Shapefile en .zip](https://github.com/montera34/airbnbeuskadi/raw/master/data/BARRIOS_EUSTAT_5000_WGS84.zip).

### Datos originales sin tratar 
+ Insideairbnb.com:
  + http://data.insideairbnb.com/spain/pv/euskadi/2017-03-24/data/calendar.csv.gz 
  + http://data.insideairbnb.com/spain/pv/euskadi/2017-03-24/data/listings.csv.gz 
  + http://data.insideairbnb.com/spain/pv/euskadi/2017-03-24/data/reviews.csv.gz 
+ [Alojamientos turísticos en euskadi](http://opendata.euskadi.eus/catalogo/-/alojamientos/). Datos descargables de calidad de todos los establecimientos turísticos de Euskadi. En varios formatos: JSON, API, XLS...  
+ [Viviendas de la C.A. de Euskadi por barrios](http://opendata.euskadi.eus/catalogo/-/viviendas-de-la-c-a-de-euskadi-por-barrios-de-los-municipios-de-mas-de-10-000-habitantes-segun-tipo-y-caracteristicas-de-las-viviendas-familiares-principales/) de los municipios de más de 10.000 habitantes, según tipo y características de las viviendas familiares principalesViviendas de la C.A. de Euskadi por barrios de los municipios de más de 10.000 habitantes, según tipo y características de las viviendas familiares principales
+ [Contornos de barrios en Euskadi](ftp://ftp.geo.euskadi.eus/cartografia/Limites/Unidades_estadisticas/BARRIOS_EUSTAT_5000_ETRS89.zip) de GeoEuskadi.
+ [Población por edad en Donosti](https://www.donostia.eus/info/ciudadano/mayores_presentacion.nsf/voWebContenidosId/NT00000A0A?OpenDocument&idioma=cas&id=A483407405217&cat=&doc=D) (y mayores de 65 años por barrio).
+ [Zonificaciones administrativas de Euskadi: municipios, comarcas, provincias](http://www.euskalgeo.net/es/descargas/zonificacion-administrativa) de euskalgeo.net.