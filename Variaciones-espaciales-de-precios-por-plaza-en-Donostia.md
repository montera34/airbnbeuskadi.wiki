
#### 1) Preguntas, gráfico(s) objetivo(s), datos necesarios
         _a) ¿Cuales son el precio medio y mediano de alquiler por barrio en Donostia para una fecha dada?_
     Gráfico de barras 
     

        _b) ¿Cuales son las variaciones de precio de alquiler en Donostia para una fecha dada?_
     Mapa geográfico con 1 punto de color por vivienda.
     El color de cada zona (cuadros de unos cientos metros) varia proporcionalmente al precio medio del alquiler por plaza en esta zona. Los colores son un degradado determinado que se aplica a los quantiles estadísticos de los precios (nosotros definimos cuantos quantiles).
     
     Datos de airbnb que necesitamos para trabajar (Columnas dentro del archivo csv):
       - Id_piso
       - Longitud
       - Latitud
          - Añadir una columna: barrio (con longitud y latitud de un id_piso dado)
       - Precio_alquiler
       - fecha del conjunto de datos (para comparar la evolución de los precios otro día en el futuro por ejemplo)
    
     Solución: tenemos el archivo de datos de viviendas airbnb sobre qué vamos a trabajar 
               y el archivo con las coordenadas de las fronteras de los barrios de Donostia (GIS: formato .shp) 
      

#### 2) Proceso, herramientas para producir el gráfico
       **2-A) Proceso:**
   - Nos basamos inicialmente en el ejemplo descrito en: https://github.com/montera34/airbnbeuskadi/wiki/%C2%BFC%C3%B3mo-se-concentra-la-oferta-por-barrios-de-Airbnb%3F
   - Miramos un ejemplo de extracto csv para entender qué tipos de datos tenemos
   - hablamos de gŕaficos que nos podrían interesar, y conversarmos para identificar 1 pregunta, y rápidamente 2 preguntas, y 1 sub-pregunta por pregunta (total= 3 preguntas, 3 mapas) 
   - Pablo nos sugera mirar carto.com
   - exploramos QGIS con Claudia: QGIS permite asociar las coordenadas de puntos geográficos(longitud, latitud), en nuestro caso las viviendas sobre airbnb,  con las coordenadas de la fronteras de los barrios de Donostia, superponiendo 2 bases de datos (base 1: fronteras de los barrios, base 2: coordenadas de las viviendas)
     
   
       **2-B) Herramientas: **
Privilegiamos el uso de software libre, de acuerdo con nuestras ganas de facilitar el compartimiento de conocimiento con cualquier persona con esté interesada en este tema:

* Para los cálculos (medias y medianas, asociar un barrio a cada vivienda): Hoja de cálculo de LibreOffice (Calc) 
* Para hacer un análisis sobre un mapa geográfico:
- http://qgis.org/en/site/ : herramienta GIS (sistema de información geográfica) de la comunidad de software libre y open-source (FOSS) 
- alternativa: https://carto.com/ : software en línea, se usa dentro de tu navegador


#### 3) Producción de las mapas

        **3-A) trabajo sobre QGIS**

        **3-B) trabajo sobre los datos iniciales**

        **3-C) trabajo sobre carto.com**
 
1. Conectate a [CARTO](carto.com)carto.com y crea una cuenta de usuario (capturas de pantalla 1,2)

2. Cliquea sobre  "New map" para crear un nuevo mapa. (captura de pantalla 3)
3. Busca los 2 archivos que necesitas: fronteras de los barrios (https://github.com/montera34/airbnbeuskadi/blob/master/data/barrios-donostia.zip --- cliquea sobre "raw zip" para bajar el archivo), datos de las viviendas (https://raw.githubusercontent.com/montera34/airbnbeuskadi/master/data/listings_con_barrios_donostia_merged.csv  --- haz clic en el botón derecho para "bajarte los datos" --- guárdalos en un tu hoja de calculo en formato .csv). (capturas de pantalla 7,8)
4. Cliquea sobre el menu "connect dataset" para subir los 2 archivos: (capturas de pantalla 4,5,6)
5. Cliquea sobre el símbolo para modificar tu nuevo mapa "untitled map" : darle un título, una descripción y luego trabajar sobre los datos...(captura de pantalla 9)

      **3-D) trabajo para dibujar y imprimir las variaciones de precio por zona en la forma de un mapa 3D**

HERRAMIENTAS:
* embossify.com
* tinkercad.com
* https://stephaneginier.com/sculptgl/

PROCESO:
* 1- Trabajo sobre carto.com: El objetivo es limpiar la carta para que sea más fácil crear un archivo 3D donde se visualizan las variaciones de precio por una altura espacial diferente. 
* 2- Elegir la capa de datos de los barrios y poner esa capa en color blanco o muy claro para diferenciar bien el fondo de la visualización que nos interesa
* 3- Hacer una captura de pantalla del mapa en formato :jpeg. 
* 4- Convertir el .jpeg en archivo .stl con embossify.com, utilizando la opción "thicker" - "darker". Embossify permite asociar cada color de cada zona a una altura propia (proporcional a los precios), Importante: elegir "width"= 5 (o otro cifra pequeña) para que las diferencias de altura entre cada quintile de precio medio se vean bien.
* 5- Abrir tinkercad.com para trabajar sobre el archivo .stl. 
* 6- Estirar la altura general del mapa con el punto-flecha en el centro del mapa. 
* 7- Así se ven mejor las diferencias de alturas entre cada quintile.

Ejemplo de resultado para imprimir:
`<a href="http://fr.tinypic.com?ref=j90i2u" target="_blank"><img src="http://i67.tinypic.com/j90i2u.png" border="0" alt="Image and video hosting by TinyPic"></a>`


Otras ideas de visualización para la próxima vez: 
a- con una impresora 3D que tiene RGB, se podría hacer un color por torre/barra según el precio medio que representa, para diferenciar las "torres invisibles" cada quintile.
b- con una impresora 3D que tiene RGB,hacer un color por quintile dentro de cada torre, y así ver un degradado de color para cada torre y entonces para el mapa 3D en general.