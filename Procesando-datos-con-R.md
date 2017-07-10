
## Terraferida

Han generado una serie de [scripts de R](https://github.com/montera34/airbnbeuskadi/tree/master/analisis/terraferida) para analizar datos de Airbnb y Homeaway.


## Montera34

Para preparar los datos de del taller de abril'17 usamos R.

Lo hemos separado en 2 scripts:

+ [`prepare-segmented-files.R`](https://github.com/montera34/airbnbeuskadi/blob/master/prepare-segmented-files.R) para procesar los datos y generar archivos más manejables. Genera archivos .csv y .tsv. Lo que hace este script es "partir" los datos de Airbnb en Euskadi en cómodos .tsv y csv por ciudades. También selecciona ciertas columnas para tener archivos más ligeros, de ahí el sufijo "_simple".

+ [`airbnb-informe-ciudad.Rmd`](https://github.com/montera34/airbnbeuskadi/blob/master/analisis/montera34/airbnb-informe-ciudad.Rmd) para generar informes de las ciudades con múltiples gráficos. El archivo tiene una variable que permite cambiar el nombre del municipio sobre la que se genera el informe. Genera artchivos .html con [knitr](https://github.com/yihui/knitr).

Los informes no están muy depurados (hay muchas gráficas no del todo útiles) y son mejorables, pero son una buena base de la que partir. Y sobre todo ¡se producen automatizadamente!

+ Donostia https://lab.montera34.com/airbnb/process/montera34/airbnb-informe-donostia.html
+ Bilbao https://lab.montera34.com/airbnb/process/montera34/airbnb-informe-bilbao.html
+ Vitoria https://lab.montera34.com/airbnb/process/montera34/airbnb-informe-vitoria.html
+ Zarautz https://lab.montera34.com/airbnb/process/montera34/airbnb-informe-zarautz.html