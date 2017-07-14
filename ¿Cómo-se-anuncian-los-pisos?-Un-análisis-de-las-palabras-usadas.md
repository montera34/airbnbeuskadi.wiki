**Dificultad**: *MEDIA*

**METODOLOGÍA**

* Seleccionar la columna **NAME **del listing pertinente
* Crear un fichero de texto con el texto copiado
* Ir a [https://timdream.org/wordcloud](https://timdream.org/wordcloud)
* Seleccionar FILE y subir el fichero de texto
* Una vez generada la nube de palabras, pulsar sobre EDIT LIST y limpiar los datos (quitar palabras como "y", "el", "la"... o unir palabras con y sin tilde, etc.)
* Modificar el tema y la disposición de palabras al gusto

Si se desea ver numéricamente la frecuencia de las palabras, se puede usar el siguiente script de R:

`avisos<- scan("INPUT.txt", what="character", sep="\n")`

`avisos1 <- tolower(avisos)`

`avisos2 <- strsplit(avisos1, "\\W")`

`avisos3 <- unlist(avisos2)`

`freq<-table(avisos3)`

`freq1<-sort(freq, decreasing=TRUE)`

`percent<- round(100*(freq1/sum(freq1)),3)`

`#percent<- (freq1/sum(freq1))`

`temple.sorted.table<-paste(names(freq1), freq1, percent, sep="\t")`

`cat("Word\tFREQ\tPERCENT", temple.sorted.table, file="OUTPUT.txt", sep="\n")`

Aquí se verá el conteo total de palabras, la frecuencia absoluta de cada una y el porcentaje 

