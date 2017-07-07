
Para preparar los datos de del taller de abril'17 usamos R.

Lo hemos separado en 2 scripts:

+ [`prepare-segmented-files.R`](https://github.com/montera34/airbnbeuskadi/blob/master/prepare-segmented-files.R) para procesar los datos y generar archivos más manejables. Genera archivos .csv y .tsv.
+ [`airbnb-informe-region.Rmd`](https://github.com/montera34/airbnbeuskadi/blob/master/airbnb-informe-region.Rmd) para generar informes de las ciudades con múltiples gráficos. El archivo tiene una variable que permite cambiar la ciudad sobre la que se genera el informe. Genera artchivos .html con [knitr](https://github.com/yihui/knitr).

Los informes no están muy depurados (hay muchas gráficas no del todo útiles) y son mejorables, pero son una buena base de la que partir. Y sobre todo ¡se producen automatizadamente!

+ Donostia https://lab.montera34.com/airbnb/process/montera34/airbnb-informe-donostia.html
+ Bilbao https://lab.montera34.com/airbnb/process/montera34/airbnb-informe-bilbao.html
+ Vitoria https://lab.montera34.com/airbnb/process/montera34/airbnb-informe-vitoria.html