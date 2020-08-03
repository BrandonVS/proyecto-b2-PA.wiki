<div align = "center">

# Informe técnico
</div>

## Introducción:
En esta pagina, se especifican todos los metodos utilizados para este proyecto, en primer lugar se debe aclarar que para este proyecto se decidio utilizar la herramienta Databricks, junto con el lenguaje de programacion Scala 2.11 y Spark 2.4.5.

## Librerias:
En primer lugar se importan dos librerias, estas fueron utilizadas para poder tratar los datos de forma correcta y asi mismo que las consultas realizadas puedan ser analizadas con tablas de datos y visualizaciones. Las librerias importadas fueron: 

* org.apache.spark.sql.types._: Esta libreria facilita la creacion de un esquema de datos mediante la importacion de datos del tipo DataType. Estos son los tipos de datos utilizados en bases de datos SQL. Como por ejemplo `IntegerType` el cual representa los datos del tipo `Integer`.

* org.apache.spark.sql.functions._: Esta libreria por su parte facilita las consultas al traer metodos utilizados en SQL como el metodo `avg()` para obtener el promedio de un conjunto de datos.</p>

## Estructura de datos:
Para que los datos puedan ser importados correctamente primero se creo una estructura para recibir dichos datos, la cual fue declarada de la siguiente forma:

```scala

val myDataSchema = StructType(
    Array(
        StructField("id",DecimalType(26,0), true),
        StructField("anio", IntegerType, true),
        StructField("mes", IntegerType, true),
        StructField("provincia", IntegerType,true),
        StructField("canton", IntegerType, true),
        StructField("area", StringType, true),
        StructField("genero", StringType, true),
        StructField("edad", IntegerType, true),
        StructField("estado_civil", StringType, true),
        StructField("nivel_de_instruccion", StringType, true),
        StructField("etnia", StringType, true),
        StructField("ingreso_laboral", IntegerType, true),
        StructField("condicion_actividad", StringType, true),
        StructField("sectorizacion", StringType, true),
        StructField("grupo_ocupacion", StringType, true),
        StructField("rama_actividad", StringType, true),
        StructField("factor_expansion",DoubleType,true)
        )
    );

```

Los metodos y clases utilizados fueron:

* StructType: Esta es una clase la cual se utilizo para especificar el esquema que se utilizara para el DataFrame a utilizar, creando columnas de datos complejas.

* StructField: Esta es una clase se utiliza en conjunto de la descrita anteriormente, se utiliza para establecer una columna dentro del esquema. Se utiliza la siguiente estructura para ello: `StructField("nombre_columna", tipo de dato, true/false)`. Como se describe anteriormente, primero de describe el nombre de la columna, seguido del tipo de dato de la columna y por ultimo se escribe true o false, esto para definir si la columna puede tener datos nulos o no.

## Datos:
Despues de crear el esquema, el siguiente paso fue importar los datos con los que se van a trabajar, esos fueron facilitados por el docente a cargo en un archivo CSV. Para esto, en primer lugar se creo una variable de tipo Array a la cual se la nombro  data, luego se utilizaron una serie de metodos para las especificaciones generales del mismo. Se utilizo el siguiente codigo:

```scala
val data = spark
.read
.schema(myDataSchema)
.option("header", "true")
.option("delimiter","\t")
.csv("/FileStore/tables/Datos_ENEMDU_PEA_v2.csv")
```
### Metodos:
* Read: El metodo `.read` sirve para declarar que se van a leer datos de una fuente externa, dentro de este metodo tambien se pueden especificar otras condiciones o especificaciones que tendra la tabla de datos.

* Schema: El siguiente metodo a utilizar fue `.schema()` el cual sirve para especificar cual es el esquema que se va a utilizar para la tabla de datos. En este caso se utilizo `myDataSchema`, mismo que fue creado en el punto anterior.

* Option: Este es un metodo que en spark es utilizado para agregar manualmente una opcion, condicion o espeficiar algo en el dato. En este caso se utilizo para especificar que la tabla tendra un encabezado, de esta forma, el programa toma el primer dato de cada columna como el encabezado de la misma, luego se utilizo este metodo por segunda vez para especificar que cada dato esta separado un de otro por un `tab`.

* CSV: Por ultimo se utiliza el metodo `.csv()` para ambos, especificar que el archivo que se va a leer sera uno del tipo CSV y especificar la ruta en la que se encuentra el archivo.

Despues de crear la tabla, para poder asegurarnos que se importaron correctamente los datos se utiliza el metodo `.show` de la siguiente forma: `data.show`

## Nombres de provincias y cantones:
Despues de crear la tabla anterior, pudimos notar que solamente contenia el id de las provincias y los cantones, debido a esto se decidio agregarle a la tabla los nombres de los cantones y de las provincias. Para esto se pueden utilizar dos opciones:

### Opcion 1: 
Gracias a la herramienta Databricks es posible, por asi decirlo, cambiar el lenguaje de programacion de un bloque por lo que se pueden crear tablas y agregarle datos a las mismas mediante SQL. Se puede realizar de la siguiente forma:

```sql
DROP TABLE IF EXISTS PROVINCIA;

CREATE TABLE PROVINCIA
(codProv CHAR(2) NOT NULL,
provincia VARCHAR(30) NOT NULL
);

Insert Into provincia values('01','Azuay ');
Insert Into provincia values('02','Bolivar');
Insert Into provincia values('03','Cañar');
Insert Into provincia values('04','Carchi');
Insert Into provincia values('05','Cotopaxi');
Insert Into provincia values('06','Chimborazo');
Insert Into provincia values('07','El Oro');
Insert Into provincia values('08','Esmeraldas');
Insert Into provincia values('09','Guayas');
Insert Into provincia values('10','Imbabura');
Insert Into provincia values('11','Loja');
Insert Into provincia values('12','Los Ríos');
Insert Into provincia values('13','Manabi');
Insert Into provincia values('14','Morona Santiago');
Insert Into provincia values('15','Napo');
Insert Into provincia values('16','Pastaza');
Insert Into provincia values('17','Pichincha');
Insert Into provincia values('18','Tungurahua');
Insert Into provincia values('19','Zamora Chinchipe');
Insert Into provincia values('20','Galapagos');
Insert Into provincia values('21','Sucumbios');
Insert Into provincia values('22','Orellana');
Insert Into provincia values('23','Santo Domingo de los Tsachilas');
Insert Into provincia values('24','Santa Elena ');
```
### Opcion 2:
La segunda opcion por la que optamos fue la de crear un archivo CSV con los nombres de las provincias y cantones junto con sus id manualmente e importar este archivo de la misma forma en que se importo la primera tabla. Primero se crea un esquema para las tablas:

```scala
val provincesSchema = "idProv INT, ProvinciaS STRING"
val cantonesSchema = "idCanton INT, Cantones STRING"
```
En este caso no se utilizaron las clases StructField's debido a la simpleza de las mismas. Simplemente se especifica el nombre de la tabla seguido por el tipo de dato que contendra escrito en mayusculas como se pudo precenciar.

El segundo paso fue crear una variable que contenga la tabla de la misma forma en la que se creo la primera:
```scala
val dataProvincias = spark
.read
.schema(provincesSchema)
.option("charset", "ISO-8859-1")
.option("header", "true")
.csv("/FileStore/tables/Provincias.csv")

val dataCantones = spark
.read
.schema(cantonesSchema)
.option("charset", "ISO-8859-1")
.option("header", "true")
.csv("/FileStore/tables/Cantones_1_.csv")
```
La unica diferencia que se tiene con el codigo utilizado por primera vez es que el chartset va a ser diferente esta vez, por lo que se utiliza el metodo `.option()` para especificar esta condicion.

## Agregar nombres a la tabla principal:
Despues de crear una tabla con los nombres de las provincias y otra con los nombres de los cantones el siguiente paso fue agregar estos datos a la tabla principal. Para esto se creo una tabla auxiliar de la siguiente forma:

```scala
val aux = data.join(dataProvincias, data("provincia")=== dataProvincias("idProv"), "inner").join(dataCantones, data("canton") === dataCantones("idCanton"), "inner").drop("provincia", "idProv", "idCanton", "canton")
```
Ahora, el siguiente paso fue crear una nueva variable con la nueva tabla de datos y comprobar que si se cuenta con todos los datos, para esto se utilizo el siguiente codigo:

```scala
val dataD = aux.select("id","anio","mes","Provincias","Cantones","area","genero", "edad","estado_civil","nivel_de_instruccion","etnia","ingreso_laboral","condicion_actividad","sectorizacion","grupo_ocupacion", "rama_actividad","factor_expansion")

val numData = dataD.count().toDouble
```
### Metodos:
* Join: En primer lugar se utiliza el metodo `.join()` con este metodo se pueden agregar las columnas de una tabla a otra. La estructura que se usa para este metodo, se escribe en primer lugar la tabla de la cual se van a traer los datos, seguido de la condicion por la cual se van a agregar los datos (en este caso, donde los id sean iguales) y por ultimo agregar el tipo de join, por asi decirlo. Estos siguen la logica de los join en SQL.
* Drop: El segundo metodo a utilizar es `.drop()`. Este metodo sirve para eliminar columnas de la tabla y las utilizamos en este caso debido a que cuando unimos las tablas, algunas se repetian y por lo tanto eran redundantes.
* Select: El metodo utilizado para pasar los datos de una tabla hasta la otra fue `.select()`, con este metodo se seleccionan las columnas con las que se va a trabajar, como no se utiliza otro metodo para filtrar dichos datos, toda la tabla se transfiere.
* Count: Para comprobar que se transifieron todos los datos se utiliza el metodo `.count()` el cual va a contar cada una de las filas de la tabla. Mediante este metodo logramos comprovar que el numero de filas existentes en la nueva tabla era igual al numero de filas de la primera tabla.
* toDouble: Con este metodo se puede cambiar el tipo de dato a double. Este metodo fue utilizado para facilitar futuros calculos o consultas.

## Revision de Data:
Una vez terminada la depuracion de datos, el siguiente paso a seguir fue el de realizar una pequeña revision de algunas columnas con datos numericos, para esto utilizamos un metodo nativo de spark, llamado summary como se puede ver en el siguiente codigo:
```scala
dataD.select("ingreso_laboral", "edad").summary().show()
```
### Metodos:
* Summary: Este es un metodo nativo de spark, el cual puede mostrar el conteo de datos existentes en cada columna, la media de datos, la desviacion media, el menor dato existente, el mayor dato existente y los datos que conforman el 25, 50 y 75 porciento de los datos.
* Show: Con este metodo se pueden visualizar los datos, ya que de otra forma solamente se muestra la estructura de los datos que se imprimieron y no la impresion.
## Outliers:
Despues de realizar una pequeña revision en las columnas "ingreso_laboral" y "edad" se decidio ver los datos mas grandes en dichas columnas para comprobar si existen datos demasiado grandes que alteren los datos.
```scala
dataD.select("ingreso_laboral").groupBy("ingreso_laboral").count.sort($"ingreso_laboral".desc).show(5)
dataD.select("edad").groupBy("edad").count.sort($"edad".desc).show(5)
```
### Metodos:
* GroupBy: Con el metodo `.groupBy()` se agrupan todos los valores iguales que se encuentren.
* Sort: Para una mejor visualizacion de datos se puede utilizar el metodo `.sort()` el cual ordena los datos segun una condicion. En este caso se le pide que se los ordene segun la columna con la que se esta trabajando, en conjunto del metodo `.desc` para que esten ordenados de forma descendiente.

## Eliminar outliers:
Para eliminar los outliers, se debe en primer lugar obtener la desviacion estandar, para esto se utiliza el siguiente codigo:
En primer lugar se debe almacenar cada columna (en este caso ingreso_laboral y edad) en un dato.

```scala
val dfIngresoLaboral = dataD.where($"ingreso_laboral".isNotNull)
val dataAge = dataD.select("edad")
```
El segundo paso fue obtener la media y la desviacion estandar, para esto se utilizo el siguiente codigo:
Para ingreso_laboral:

```scala
val avg = dfIngresoLaboral.select(mean("ingreso_laboral")).first()(0).asInstanceOf[Double]
val stvDesv = dfIngresoLaboral.select(stddev("ingreso_laboral")).first()(0).asInstanceOf[Double]
```
Para edad:

```scala
val avgAge = dataAge.select(mean("edad")).first()(0).asInstanceOf[Double]
val stddevAge = dataAge.select(stddev("edad")).first()(0).asInstanceOf[Double]
```
Una vez obtenida la media y la desviacion estandar ya se pueden establecer los limites, es decir, el dato mayor y menor segun el cual se van a filtrar los datos.
Para ingreso_laboral:

```scala
val inferior = avg -3* stvDesv
val superior = avg +3* stvDesv 
```
Para edad:

```scala
val lowerLimit = avgAge -3* stddevAge 
val higherLimit = avgAge +3* stddevAge 
```
Por ultimo, ahora que se tienen los limites, se utiliza el siguiente codigo para filtrar los datos y obtener una media mas real o correcta:
Para ingreso_laboral:

```scala
val ingresoLaboralSinOutliers = dfIngresoLaboral.where($"ingreso_laboral">inferior && $"ingreso_laboral" < superior)
ingresoLaboralSinOutliers.select($"ingreso_laboral").summary().show()
val avgCorrecto = ingresoLaboralSinOutliers.select($"ingreso_laboral").summary("mean")
avgCorrecto.show
```
Para edad:

```scala
val dataAgesOutLimits = dataAge.where($"edad"> lowerLimit && $"edad"< higherLimit)
dataAgesOutLimits.select($"edad").summary().show()
```
### Metodos:
* Where: Este metodo sirve para filtrar los datos segun una condicion, como por ejemplo, si se utiliza el metodo `.isNotNull` se pueden obtener solamente los datos que no sean nulos.
* Mean: Con este metodo se puede obtener la media de la columna especificada.
* First: El metodo `.first()()` se utiliza para obtener el primer elemento del dataset.
* AsInstanceOf: `asInstanceOf[]` se puede utilizar para establecer el tipo de dato que se contendra, en este caso `Double`.

## Agrupación de la información en función de las categorias existentes y la cantidad de personas pertenecientes a esta:
La primera consulta que se realizo fue para obtener el numero de personas que existe en cada categoria de trabajo.

```scala
display(dataD
.filter("grupo_ocupacion is not null")
.groupBy("grupo_ocupacion")
.agg(count("grupo_ocupacion").alias("Numero"))
.withColumn("aux", col("Numero")*100 /  dataD.count())
.withColumn("Porcentaje",round($"aux",2))
.drop("aux")
.sort($"Numero".desc))
```
En primer lugar se utilizo el metodo `.filter()` para eliminar todos los datos nulos de la columna "grupo_ocupacion" (la cual contiene los datos que se van a agrupar). En segundo lugar se utiliza el metodo `.groupBy()` para agrupar cada una de las categorias encontradas por lo que el siguiente paso fue contar en numero de datos encontrados en por cada agrupacion con el metodo `.count()`, se puso este metodo dentro del metodo `.agg` para poder aplicarle `.alias()` al anterior, esto para cambiarle de nombre a la columna que iba a aparecer proximamente.
La consulta podria darse por terminada en este punto pero para tener un mejor entendimiento de los datos obtenidos no solamente necesitamos obtener el conteo de personas, sino que se necesita obtener el porcentaje de las mismas, por lo que se utiliza el metodo `.withColumn()` para agregar una nueva columna, se realiza el calculo necesario para obtener el porcentaje dentro de este metodo, pero se declara esta nueva columna como una auxiliar debido a que se obtienen demasiados decimales. Derivado a este problema se usa nuevamente `.withColumn()` para pasar los datos de la columna anterior a una nueva y limitar el numero de decimales, en este caso a dos. Por ultimo, se utiliza `.drop()` para eliminar la tabla auxiliar y se ordenan los resultados desendentemente segun el porcentaje.
Se puede notar que a todo este procedimiento se le esta aplicando el metodo `display()`, gracias a este metodo se puede visualizar la consulta en una grafica de datos.
### Metodos:
* Display: Con este metodo se puede ver una tabla o el resultado de una consulta como una grafica de datos.
* Agg: Con el metodo `.agg()` se le puede agregar o aplicar una funcion o metodo a otra, por ejemplo, en el codigo utilizado para la consulta uno se utiliza `.agg()` para poder aplicar el metodo `.alias()` a el metodo `.count()`.
* WitColumn: Este metodo sirve para agregar o editar una columna a una tabla, se puede agregar una columna de otra tabla, cambiar el tipo de dato de una existente o agregar una columna segun una condicion establecida. Se utiliza la estructura `.withColumn("nombre_columna", condicion)`.

## Número de personas que conforman cada grupo ocupación, divididas en años:
La siguiente consulta que se realizo, fue obtener el numero de personas que son parte de cada categoria de grupo_ocupacion, pero esta vez dividida a lo largo de los años, desde 2015 hasta el 2019.

```scala
display(dataD.groupBy("anio").pivot("grupo_ocupacion").count().orderBy("anio"))
```
Para este metodo se utilizo en primer lugar el metodo `.groupBy()` para separar los datos en cada año, en segundo lugar se utilizo `.pivot()` para ahora separar cada categoria en grupo_ocupacion, luego se utiliza `.count()` para contar cada uno de los datos existentes ahora que estan separados como se requiere. Por ultimo, se utiliza `.orderBy()` para ordenar los datos y al igual que en la consulta anterior se utiliza `display()` para visualizar los datos en una grafica de datos.

### Metodos:
* Pivot: Con este metodo se puede rotar, por asi decirlo, los datos de una columna en varias columnas. En otras palabras este es un metodo para agrupar valores y se utiliza normalmente en conjunto con `.groupBy()` para agrupar los datos de dos formas distintas.
* OrderBy: Este metodo, al igual que `.sort()` sirve para ordenar los datos mediante una columna o condicion. Si se revisa la documentacion de spark se puede comprobar que el metodo `.orderBy()` es el mismo que `.sort()`.
```spark
/**
   * Returns a new Dataset sorted by the given expressions.
   * This is an alias of the `sort` function.
   *
   * @group typedrel
   * @since 2.0.0
   */
  @scala.annotation.varargs
  def orderBy(sortCol: String, sortCols: String*): Dataset[T] = sort(sortCol, sortCols : _*)
```

## Número de personas que dejaron vacias la columna grupo_ocupacion y agrupada en Años:
La tercera consulta realizada es para obtener el numero y porcentaje de personas que dejaron en blanco la columna "grupo_ocupacion" dividida a lo largo de los años.

```scala
display(data
        .filter("grupo_ocupacion is null")
        .groupBy("anio").count()
        .withColumn("aux", col("count")*100 / sum("count").over())
        .withColumn("Porcentaje",round($"aux",2))
        .drop("aux")
        .sort($"anio"))
```
Para esta consulta primero se filtran los datos utilizando `.filter()`, de esta manera se obtienen todas las personas cuyo grupo_ocupacion es null. Seguido a esto se utiliza `.groupBy()` para agrupar cada una de estas personas por el año y se utiliza `.count()` para contar el numero de datos, ahora, se utiliza `.withColumn()` para agregar una columna en la cual se pueda ver el porcentaje de personas y obtener informacion mas exacta, como en la primera consulta esta va a ser una consulta auxiliar y se utiliza `.withColumn` una vez mas para crear una nueva columna con los datos de la anterior, pero limitando el numero de decimales a dos. Se utiliza `.drop()` para eliminar la columna auxiliar, se utiliza `.sort()`  para ordenar los datos segun el año y se utiliza `display()` para visualizar los datos en una grafica.

## No pertenecen a un grupo y tienen sueldo
En esta consulta se obtiene el numero de personas que ganan un sueldo y no pertenecen a una categoria en grupo_ocupacion repartida a lo lardo de los años.

```scala
dataD.filter("grupo_ocupacion is null and ingreso_laboral > 0").groupBy("anio").count.show
```
Para esta consulta primero obtuvimos el numero de personas cuyo grupo_ocupacion es nulo y su ingreso_laboral es mayor a cero. Luego, se utilizo `.groupBy()` para agrupar cada uno de estos datos por año, se utiliza `.count()` para contarlos y `.show` para mostrar los datos en una tabla.

## Promedio de sueldo en funcion del grupo u ocupacion:
Para esta consulta se obtuvo el promedio del sueldo de cada categoria en grupo_ocupacion, se realizo de la siguiente forma:

```scala
display(data
        .filter("grupo_ocupacion is not null")
        .groupBy("grupo_ocupacion")
        .agg(sum("ingreso_laboral").alias("Ingreso nacional"))
        .withColumn("Porcentaje", col("Ingreso nacional")*100 /  sum("Ingreso nacional").over()).sort(desc("Porcentaje")))
```
A pesar de que en la columna anterior se pudo comprobar que hay personas que ganan un sueldo a pesar de que la columna grupo_ocupacion estaba vacia, se decidio filtrar los datos con `.filter()` y eliminar todas las personas que no pertenecen a una categoria, esto, debido a que no se sabe con serteza si estos son desempleados y simplemente no se sienten parte de ninguna de las otras categorias. Despues de filtrar los datos, se los agrupo con `.groupBy()` segun el grupo_ocupacion, utilizando `agg.()` se suman todos los sueldos ya agrupados por categoria y con `.alias()` se le da un nuevo nombre. Por ultimo, con `.withColumn()` se crea una nueva columna con el promedio de sueldos, utilizando la sumatoria obtenida anteriormente, se la multiplica por 100 y se la divide para la sumatoria total. Se ordenan los datos con `.sort()` y se encierra la consulta con `display()`.

## Numero de personas pertenecientes a un grupo u ocupacion por provincia
En esta consulta de decidio sacar el numero de personas que se identifican en cada categoria de grupo_ocupacion, pero esta vez dividido en base a cada provincia.

```scala
display(dataD.groupBy("Provincias").pivot("grupo_ocupacion").count().orderBy("Provincias"))
```
Para esta consulta lo primero que se hizo fue agrupar los datos con `.groupBy()` por provincia, luego agruparlos una vez mas pero por grupo_ocupacion y esta vez se utiliza `.pivot()`, luego se los cuenta con `.count()`, se utiliza `.orderBy()` para ordenarlos y se encierra la consulta en `display()` para ver la cosulta en una grafica.

## Promedio de Ingreso Laboral por provincia con outliers
Despues de obtener la consulta anterior, se opto por esta vez, mostrar el promedio de sueldos por cada categoria en grupo_ocupacion, de la misma forma, repartidos por provincia.

```scala
display(dataD
        .groupBy("Provincias")
        .pivot("grupo_ocupacion")
        .avg("ingreso_laboral")
        .sort(asc("Provincias")))
```
Primero se utiliza `.groupBy()` para agrupar los datos por provincia, luego, se usa `.pivot()` para agrupar los datos una vez mas per esta vez en base a cada categoria en grupo_ocupacion, de la misma forma que en la consulta anterior, pero esta vez no se utiliza `.count()` sino se utiliza `.avg()` para en lugar de contar cada uno de los datos, obtener el promedio de los mismos, para finalmente ordenarlos con `.sort()` y presentarlos en una grafica con `display()`.

### Metodos:
* Avg: Con este metodo se puede facilmente obtener el promedio de los datos de una columna.
* Asc: El metodo `asc()` sirve en conjunto de `.sort()` u `orderBy()` ya que este especifica que se quiere ordenar los datos ascendentemente.

## Promedio de Ingreso Laboral por provincia sin outliers
Esta consulta se podria decir que es igual a la anterior, pero, con la gran diferencia de que en esta consulta se utilizan los ingresos sin outliers, es decir, sin datos desorvitadamente grandes que modifiquen los datos.

```scala
display(ingresoLaboralSinOutliers
        .groupBy("Provincias")
        .pivot("grupo_ocupacion")
        .avg("ingreso_laboral")
        .sort(asc("Provincias")))
```
Esta consulta en si es igual que la anterior pero para presentar los datos sin outliers se utiliza la variable `ingresoLaboralSinOutliers` creada anteriormente, en lugar de `data`.

## Dinero generado por provincia durante el periodo 2015-2019
Como lo dice el titulo, en esta consulta se obtiene el sueldo todal de cada provincia a lo largo de los años. Para esta consulta se utilizo el codigo:

```scala
display(ingresoLaboralSinOutliers
        .groupBy("Provincias")
        .pivot("anio")
        .sum("ingreso_laboral")
        .sort(asc("Provincias")))
```
En primer lugar se debe recalcar que se utiliza `ingresoLaboralSinOutliers` debido a que se esta trabajando con esa columna principalmente, luego se utiliza `.groupBy()` para agrupar los datos por provincia, `.pivot()` para agruparlos por año, para sumar los datos esta vez se utiliza `.sum()` y finalmente se los ordena por provincia de forma ascendente con `.sort()` y `asc()`. Como en los anteriores se encierra la consulta en `display()`.

### Metodos:
* Sum: El metodo `.sum()` sirve para sumar todos los datos de una columna o conjunto de datos dado.

## Personas que pueden cubrir el valor de la canasta básica Familiar por año
En esta consulta se decidio obtener el numero de personas que tienen un sueldo mayor a la canasta basica Ecuatoriana a lo largo de los años, la canasta basica la obtuvimos de una pagina que puede ser encontrada en la pagina de Fuentes de esta wiki.

Para el año 2015:
```scala
val CanastaBasica2015 = dataD.filter("anio =2015").withColumn("2015",expr("ingreso_laboral > 553.21"))
```

Para el año 2016:
```scala
val CanastaBasica2016 = dataD.filter("anio =2016").withColumn("2016",expr("ingreso_laboral > 675.93"))
```

Para el año 2017:
```scala
val CanastaBasica2017 = dataD.filter("anio =2017").withColumn("2017",expr("ingreso_laboral > 709.3"))
```

Para el año 2018:
```scala
val CanastaBasica2018 = dataD.filter("anio =2018").withColumn("2018",expr("ingreso_laboral > 628.27"))
```

Para el año 2019:
```scala
val CanastaBasica2019 = dataD.filter("anio =2019").withColumn("2019",expr("ingreso_laboral > 716.14"))
```
En primer lugar se utiliza `.filter()` para obtener todos los datos pertenecientes a tal año, luego se utiliza `.withCoumn()` para agregar una columna en la cual se va a almacenar un dato booleano debido a que se utiliza el metodo `expr()`, luego, se como este dato se almaceno en una variables, se utiliza `.gropuBy()` y `.count()` para agruparlos segun la columna con datos booleanos y contar cuantos datos existen del mismo. Final mente se utiliza display para mostrar los datos.

### Metodos:
* Expr: Este metodo devuelve un dato booleano, el cual es determinado por una condicion especificada.

## Porcentaje de las personas que pueden solventar el precio de la canasta Báscia en las 3 ciudades más caras del Ecuador
Esta consulta es parecida a la anterior pero, se filtran los datos por una provincia en especifico.

Para Guayaquil:
```scala
val canastaBasicaGuayaquil2019 = data.filter("anio = 2019 and canton = 0901").withColumn("Guayaquil", expr("ingreso_laboral > 730.24"))
```

Para Cuenca:
```scala
val canastaBasicaCuenca2019 = data.filter("anio = 2019 and canton = 0101").withColumn("Cuenca", expr("ingreso_laboral > 736.44"))
```

Para Loja:
```scala
val canastaBasicaLoja2019 = data.filter("anio = 2019 and canton = 1101").withColumn("Loja", expr("ingreso_laboral > 747.77"))
```
Para esta consulta se cambia la condicion en `.filter()`, a parte de filtrarlos por año tambien se los filtra por su id, luego en `.withColumn()` se cambia el valor con el cual se los va a comparar por la canasta basica de cada provincia.

## Porcentaje de las personas que recibin más del sueldo mínimo unificado
Esta consulta es parecida a una de las anteriores, pero, en lugar de obtener el numero de personas que tienen un sueldo mayor a la canasta basica ecuatoriana, se obtiene el numero que supera el sueldo basico a lo largo de los años. El valor del sueldo basico se obtuvo del link en la pagina de Fuentes de la wiki de este proyecto.

Para 2015:
```scala
val salarioBasico2015 = data.filter("anio = 2015").withColumn("2015",expr("ingreso_laboral > 354"))
```

Para 2016:
```scala
val salarioBasico2016 = data.filter("anio = 2016").withColumn("2016",expr("ingreso_laboral > 366"))
```

Para 2017:
```scala
val salarioBasico2017 = data.filter("anio = 2017").withColumn("2017",expr("ingreso_laboral > 375"))
```

Para 2018:
```scala
val salarioBasico2018 = data.filter("anio = 2018").withColumn("2018",expr("ingreso_laboral > 386"))
```

Para 2019:
```scala
val salarioBasico2019 = data.filter("anio = 2019").withColumn("2019",expr("ingreso_laboral > 394"))
```
Para esta consulta se puede utilizar el mismo codigo de la consulta en la cual se obtiene el numero de personas que superan la canasta basica, pero con la diferencia de que se cambia la condicion de `expr()`, cambiando el costo de la canasta basica por el sueldo basico respectivo de cada año.