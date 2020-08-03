<div align = "center">

# Informe técnico
</div>

## Introducción:
En esta página, se especifican todos los métodos utilizados para este proyecto, en primer lugar, se debe aclarar que para este proyecto se decidió utilizar la herramienta Databricks, junto con el lenguaje de programacion Scala 2.11 y Spark 2.4.5.

## Librerías:
En primer lugar, se importan dos librerías, estas fueron utilizadas para poder tratar los datos de forma correcta y así mismo que las consultas realizadas puedan ser analizadas con tablas de datos y visualizaciones. Las librerías importadas fueron: 

* org.apache.spark.sql.types._: Esta librería facilita la creación de un esquema de datos mediante la importación de datos del tipo DataType. Estos son los tipos de datos utilizados en bases de datos SQL. Como por ejemplo `IntegerType` el cual representa los datos del tipo `Integer`.

* org.apache.spark.sql.functions._: Esta librería por su parte facilita las consultas al traer métodos utilizados en SQL como el método `avg()` para obtener el promedio de un conjunto de datos.

## Estructura de datos:
Para que los datos puedan ser importados correctamente primero se creó una estructura para recibir dichos datos, la cual fue declarada de la siguiente forma:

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

Los métodos y clases utilizados fueron:

* StructType: Esta es una clase la cual se utilizó para especificar el esquema que se utilizara para el DataFrame a utilizar, creando columnas de datos complejas.

* StructField: Esta es una clase se utiliza en conjunto de la descrita anteriormente, se utiliza para establecer una columna dentro del esquema. Se utiliza la siguiente estructura para ello: `StructField("nombre_columna", tipo de dato, true/false)`. Como se describe anteriormente, primero de describe el nombre de la columna, seguido del tipo de dato de la columna y por último se escribe true o false, esto para definir si la columna puede tener datos nulos o no.

## Datos:
Después de crear el esquema, el siguiente paso fue importar los datos con los que se van a trabajar, esos fueron facilitados por el docente a cargo en un archivo CSV. Para esto, en primer lugar, se creó una variable de tipo Array a la cual se la nombro  data, luego se utilizaron una serie de métodos para las especificaciones generales del mismo. Se utilizo el siguiente código:

```scala
val data = spark
.read
.schema(myDataSchema)
.option("header", "true")
.option("delimiter","\t")
.csv("/FileStore/tables/Datos_ENEMDU_PEA_v2.csv")
```
### Métodos:
* Read: El método `.read` sirve para declarar que se van a leer datos de una fuente externa, dentro de este método también se pueden especificar otras condiciones o especificaciones que tendrá la tabla de datos.

* Schema: El siguiente método a utilizar fue `.schema()` el cual sirve para especificar cuál es el esquema que se va a utilizar para la tabla de datos. En este caso se utilizó `myDataSchema`, mismo que fue creado en el punto anterior.

* Option: Este es un método que en spark es utilizado para agregar manualmente una opción, condición o especificar algo en el dato. En este caso se utilizó para especificar que la tabla tendrá un encabezado, de esta forma, el programa toma el primer dato de cada columna como el encabezado de la misma, luego se utilizó este método por segunda vez para especificar que cada dato está separado un de otro por un `tab`.

* CSV: Por último, se utiliza el método `.csv()` para ambos, especificar que el archivo que se va a leer será uno del tipo CSV y especificar la ruta en la que se encuentra el archivo.

Después de crear la tabla, para poder asegurarnos que se importaron correctamente los datos se utiliza el método `.show` de la siguiente forma: `data.show`

## Nombres de provincias y cantones:
Después de crear la tabla anterior, pudimos notar que solamente contenía el id de las provincias y los cantones, debido a esto se decidió agregarle a la tabla los nombres de los cantones y de las provincias. Para esto se pueden utilizar dos opciones:

### Opcion 1: 
Gracias a la herramienta Databricks es posible, por así decirlo, cambiar el lenguaje de programacion de un bloque por lo que se pueden crear tablas y agregarle datos a las mismas mediante SQL. Se puede realizar de la siguiente forma:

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
La segunda opcion por la que optamos fue la de crear un archivo CSV con los nombres de las provincias y cantones junto con sus id manualmente e importar este archivo de la misma forma en que se importó la primera tabla. Primero se crea un esquema para las tablas:

```scala
val provincesSchema = "idProv INT, ProvinciaS STRING"
val cantonesSchema = "idCanton INT, Cantones STRING"
```
En este caso no se utilizaron las clases StructField's debido a la simpleza de las mismas. Simplemente se especifica el nombre de la tabla seguido por el tipo de dato que contendrá escrito en mayúsculas como se pudo presenciar.

El segundo paso fue crear una variable que contenga la tabla de la misma forma en la que se creó la primera:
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
La única diferencia que se tiene con el código utilizado por primera vez es que el chartset va a ser diferente esta vez, por lo que se utiliza el método `.option()` para especificar esta condición.

## Agregar nombres a la tabla principal:
Después de crear una tabla con los nombres de las provincias y otra con los nombres de los cantones el siguiente paso fue agregar estos datos a la tabla principal. Para esto se creó una tabla auxiliar de la siguiente forma:

```scala
val aux = data.join(dataProvincias, data("provincia")=== dataProvincias("idProv"), "inner").join(dataCantones, data("canton") === dataCantones("idCanton"), "inner").drop("provincia", "idProv", "idCanton", "canton")
```
Ahora, el siguiente paso fue crear una nueva variable con la nueva tabla de datos y comprobar que, si se cuenta con todos los datos, para esto se utilizó el siguiente código:

```scala
val dataD = aux.select("id","anio","mes","Provincias","Cantones","area","genero", "edad","estado_civil","nivel_de_instruccion","etnia","ingreso_laboral","condicion_actividad","sectorizacion","grupo_ocupacion", "rama_actividad","factor_expansion")

val numData = dataD.count().toDouble
```
### Métodos:
* Join: En primer lugar, se utiliza el método `.join()` con este método se pueden agregar las columnas de una tabla a otra. La estructura que se usa para este método, se escribe en primer lugar la tabla de la cual se van a traer los datos, seguido de la condición por la cual se van a agregar los datos (en este caso, donde los id sean iguales) y por último agregar el tipo de join, por así decirlo. Estos siguen la lógica de los join en SQL.
* Drop: El segundo método a utilizar es `.drop()`. Este método sirve para eliminar columnas de la tabla y las utilizamos en este caso debido a que cuando unimos las tablas, algunas se repetían y por lo tanto eran redundantes.
* Select: El método utilizado para pasar los datos de una tabla hasta la otra fue `.select()`, con este método se seleccionan las columnas con las que se va a trabajar, como no se utiliza otro método para filtrar dichos datos, toda la tabla se transfiere.
* Count: Para comprobar que se transfirieron todos los datos se utiliza el método `.count()` el cual va a contar cada una de las filas de la tabla. Mediante este método logramos comprobar que el número de filas existentes en la nueva tabla era igual al número de filas de la primera tabla.
* toDouble: Con este método se puede cambiar el tipo de dato a double. Este método fue utilizado para facilitar futuros cálculos o consultas.

## Revisión de Data:
Una vez terminada la depuración de datos, el siguiente paso a seguir fue el de realizar una pequeña revisión de algunas columnas con datos numéricos, para esto utilizamos un método nativo de spark, llamado summary como se puede ver en el siguiente código:
```scala
dataD.select("ingreso_laboral", "edad").summary().show()
```
### Métodos:
* Summary: Este es un método nativo de spark, el cual puede mostrar el conteo de datos existentes en cada columna, la media de datos, la desviación media, el menor dato existente, el mayor dato existente y los datos que conforman el 25, 50 y 75 por ciento de los datos.
* Show: Con este método se pueden visualizar los datos, ya que de otra forma solamente se muestra la estructura de los datos que se imprimieron y no la impresión.
## Outliers:
Después de realizar una pequeña revisión en las columnas "ingreso_laboral" y "edad" se decidió ver los datos más grandes en dichas columnas para comprobar si existen datos demasiado grandes que alteren los datos.
```scala
dataD.select("ingreso_laboral").groupBy("ingreso_laboral").count.sort($"ingreso_laboral".desc).show(5)
dataD.select("edad").groupBy("edad").count.sort($"edad".desc).show(5)
```
### Métodos:
* GroupBy: Con el método `.groupBy()` se agrupan todos los valores iguales que se encuentren.
* Sort: Para una mejor visualización de datos se puede utilizar el método `.sort()` el cual ordena los datos según una condición. En este caso se le pide que se los ordene según la columna con la que se está trabajando, en conjunto del método `.desc` para que estén ordenados de forma descendiente.

## Eliminar outliers:
Para eliminar los outliers, se debe en primer lugar obtener la desviación estándar, para esto se utiliza el siguiente código:
En primer lugar, se debe almacenar cada columna (en este caso ingreso_laboral y edad) en un dato.

```scala
val dfIngresoLaboral = dataD.where($"ingreso_laboral".isNotNull)
val dataAge = dataD.select("edad")
```
El segundo paso fue obtener la media y la desviación estándar, para esto se utilizó el siguiente código:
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
Una vez obtenida la media y la desviación estándar ya se pueden establecer los límites, es decir, el dato mayor y menor según el cual se van a filtrar los datos.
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
Por último, ahora que se tienen los límites, se utiliza el siguiente código para filtrar los datos y obtener una media más real o correcta:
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
### Métodos:
* Where: Este método sirve para filtrar los datos según una condición, como, por ejemplo, si se utiliza el método `.isNotNull` se pueden obtener solamente los datos que no sean nulos.
* Mean: Con este método se puede obtener la media de la columna especificada.
* First: El método `.first()()` se utiliza para obtener el primer elemento del dataset.
* AsInstanceOf: `asInstanceOf[]` se puede utilizar para establecer el tipo de dato que se contendrá, en este caso `Double`.

## Agrupación de la información en función de las categorías existentes y la cantidad de personas pertenecientes a esta:
La primera consulta que se realizo fue para obtener el número de personas que existe en cada categoría de trabajo.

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
En primer lugar, se utilizó el método `.filter()` para eliminar todos los datos nulos de la columna "grupo_ocupacion" (la cual contiene los datos que se van a agrupar). En segundo lugar, se utiliza el método `.groupBy()` para agrupar cada una de las categorías encontradas por lo que el siguiente paso fue contar en número de datos encontrados en por cada agrupación con el método `.count()`, se puso este método dentro del método `.agg()` para poder aplicarle `.alias()` al anterior, esto para cambiarle de nombre a la columna que iba a aparecer próximamente.
La consulta podría darse por terminada en este punto pero para tener un mejor entendimiento de los datos obtenidos no solamente necesitamos obtener el conteo de personas, sino que se necesita obtener el porcentaje de las mismas, por lo que se utiliza el método `.withColumn()` para agregar una nueva columna, se realiza el cálculo necesario para obtener el porcentaje dentro de este método, pero se declara esta nueva columna como una auxiliar debido a que se obtienen demasiados decimales. Derivado a este problema se usa nuevamente `.withColumn()` para pasar los datos de la columna anterior a una nueva y limitar el número de decimales, en este caso a dos. Por último, se utiliza `.drop()` para eliminar la tabla auxiliar y se ordenan los resultados descendentemente según el porcentaje.
Se puede notar que a todo este procedimiento se le está aplicando el método `display()`, gracias a este método se puede visualizar la consulta en una gráfica de datos.
### Métodos:
* Display: Con este método se puede ver una tabla o el resultado de una consulta como una gráfica de datos.
* Agg: Con el método `.agg()` se le puede agregar o aplicar una función o método a otra, por ejemplo, en el código utilizado para la consulta uno se utiliza `.agg()` para poder aplicar el método `.alias()` a el método `.count()`.
* WitColumn: Este método sirve para agregar o editar una columna a una tabla, se puede agregar una columna de otra tabla, cambiar el tipo de dato de una existente o agregar una columna según una condición establecida. Se utiliza la estructura `.withColumn("nombre_columna", condición)`.

## Número de personas que conforman cada grupo ocupación, divididas en años:
La siguiente consulta que se realizó, fue obtener el número de personas que son parte de cada categoría de grupo_ocupacion, pero esta vez dividida a lo largo de los años, desde 2015 hasta el 2019.

```scala
display(dataD.groupBy("anio").pivot("grupo_ocupacion").count().orderBy("anio"))
```
Para este método se utilizó en primer lugar el método `.groupBy()` para separar los datos en cada año, en segundo lugar, se utilizó `.pivot()` para ahora separar cada categoría en grupo_ocupacion, luego se utiliza `.count()` para contar cada uno de los datos existentes ahora que están separados como se requiere. Por último, se utiliza `.orderBy()` para ordenar los datos y al igual que en la consulta anterior se utiliza `display()` para visualizar los datos en una gráfica de datos.

### Métodos:
* Pivot: Con este método se puede rotar, por así decirlo, los datos de una columna en varias columnas. En otras palabras, este es un método para agrupar valores y se utiliza normalmente en conjunto con `.groupBy()` para agrupar los datos de dos formas distintas.
* OrderBy: Este método, al igual que `.sort()` sirve para ordenar los datos mediante una columna o condición. Si se revisa la documentación de spark se puede comprobar que el método `.orderBy()` es el mismo que `.sort()`.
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

## Número de personas que dejaron vacías la columna grupo_ocupacion y agrupada en Años:
La tercera consulta realizada es para obtener el número y porcentaje de personas que dejaron en blanco la columna "grupo_ocupacion" dividida a lo largo de los años.

```scala
display(data
        .filter("grupo_ocupacion is null")
        .groupBy("anio").count()
        .withColumn("aux", col("count")*100 / sum("count").over())
        .withColumn("Porcentaje",round($"aux",2))
        .drop("aux")
        .sort($"anio"))
```
Para esta consulta primero se filtran los datos utilizando `.filter()`, de esta manera se obtienen todas las personas cuyo grupo_ocupacion es null. Seguido a esto se utiliza `.groupBy()` para agrupar cada una de estas personas por el año y se utiliza `.count()` para contar el número de datos, ahora, se utiliza `.withColumn()` para agregar una columna en la cual se pueda ver el porcentaje de personas y obtener información más exacta, como en la primera consulta esta va a ser una consulta auxiliar y se utiliza `.withColumn` una vez más para crear una nueva columna con los datos de la anterior, pero limitando el número de decimales a dos. Se utiliza `.drop()` para eliminar la columna auxiliar, se utiliza `.sort()`  para ordenar los datos según el año y se utiliza `display()` para visualizar los datos en una gráfica.

## No pertenecen a un grupo y tienen sueldo
En esta consulta se obtiene el número de personas que ganan un sueldo y no pertenecen a una categoría en grupo_ocupacion repartida a lo lardo de los años.

```scala
dataD.filter("grupo_ocupacion is null and ingreso_laboral > 0").groupBy("anio").count.show
```
Para esta consulta primero obtuvimos el número de personas cuyo grupo_ocupacion es nulo y su ingreso_laboral es mayor a cero. Luego, se utilizó `.groupBy()` para agrupar cada uno de estos datos por año, se utiliza `.count()` para contarlos y `.show` para mostrar los datos en una tabla.

## Promedio de sueldo en función del grupo u ocupación:
Para esta consulta se obtuvo el promedio del sueldo de cada categoría en grupo_ocupacion, se realizó de la siguiente forma:

```scala
display(data
        .filter("grupo_ocupacion is not null")
        .groupBy("grupo_ocupacion")
        .agg(sum("ingreso_laboral").alias("Ingreso nacional"))
        .withColumn("Porcentaje", col("Ingreso nacional")*100 /  sum("Ingreso nacional").over()).sort(desc("Porcentaje")))
```
A pesar de que en la columna anterior se pudo comprobar que hay personas que ganan un sueldo a pesar de que la columna grupo_ocupacion estaba vacía, se decidió filtrar los datos con `.filter()` y eliminar todas las personas que no pertenecen a una categoría, esto, debido a que no se sabe con certeza si estos son desempleados y simplemente no se sienten parte de ninguna de las otras categorías. Después de filtrar los datos, se los agrupo con `.groupBy()` según el grupo_ocupacion, utilizando `agg.()` se suman todos los sueldos ya agrupados por categoría y con `.alias()` se le da un nuevo nombre. Por último, con `.withColumn()` se crea una nueva columna con el promedio de sueldos, utilizando la sumatoria obtenida anteriormente, se la multiplica por 100 y se la divide para la sumatoria total. Se ordenan los datos con `.sort()` y se encierra la consulta con `display()`.

## Numero de personas pertenecientes a un grupo u ocupación por provincia
En esta consulta de decidió sacar el número de personas que se identifican en cada categoría de grupo_ocupacion, pero esta vez dividido en base a cada provincia.

```scala
display(dataD.groupBy("Provincias").pivot("grupo_ocupacion").count().orderBy("Provincias"))
```
Para esta consulta lo primero que se hizo fue agrupar los datos con `.groupBy()` por provincia, luego agruparlos una vez más, pero por grupo_ocupacion y esta vez se utiliza `.pivot()`, luego se los cuenta con `.count()`, se utiliza `.orderBy()` para ordenarlos y se encierra la consulta en `display()` para ver la consulta en una gráfica.

## Promedio de Ingreso Laboral por provincia con outliers
Después de obtener la consulta anterior, se optó por esta vez, mostrar el promedio de sueldos por cada categoría en grupo_ocupacion, de la misma forma, repartidos por provincia.

```scala
display(dataD
        .groupBy("Provincias")
        .pivot("grupo_ocupacion")
        .avg("ingreso_laboral")
        .sort(asc("Provincias")))
```
Primero se utiliza `.groupBy()` para agrupar los datos por provincia, luego, se usa `.pivot()` para agrupar los datos una vez más pero esta vez en base a cada categoría en grupo_ocupacion, de la misma forma que en la consulta anterior, pero esta vez no se utiliza `.count()` sino se utiliza `.avg()` para en lugar de contar cada uno de los datos, obtener el promedio de los mismos, para finalmente ordenarlos con `.sort()` y presentarlos en una gráfica con `display()`.

### Métodos:
* Avg: Con este método se puede fácilmente obtener el promedio de los datos de una columna.
* Asc: El método `asc()` sirve en conjunto de `.sort()` u `orderBy()` ya que este especifica que se quiere ordenar los datos ascendentemente.

## Promedio de Ingreso Laboral por provincia sin outliers
Esta consulta se podría decir que es igual a la anterior, pero, con la gran diferencia de que en esta consulta se utilizan los ingresos sin outliers, es decir, sin datos desorbitadamente grandes que modifiquen los datos.

```scala
display(ingresoLaboralSinOutliers
        .groupBy("Provincias")
        .pivot("grupo_ocupacion")
        .avg("ingreso_laboral")
        .sort(asc("Provincias")))
```
Esta consulta en si es igual que la anterior, pero para presentar los datos sin outliers se utiliza la variable `ingresoLaboralSinOutliers` creada anteriormente, en lugar de `data`.

## Dinero generado por provincia durante el periodo 2015-2019
Como lo dice el título, en esta consulta se obtiene el sueldo total de cada provincia a lo largo de los años. Para esta consulta se utilizó el código:

```scala
display(ingresoLaboralSinOutliers
        .groupBy("Provincias")
        .pivot("anio")
        .sum("ingreso_laboral")
        .sort(asc("Provincias")))
```
En primer lugar, se debe recalcar que se utiliza `ingresoLaboralSinOutliers` debido a que se está trabajando con esa columna principalmente, luego se utiliza `.groupBy()` para agrupar los datos por provincia, `.pivot()` para agruparlos por año, para sumar los datos esta vez se utiliza `.sum()` y finalmente se los ordena por provincia de forma ascendente con `.sort()` y `asc()`. Como en los anteriores se encierra la consulta en `display()`.

### Métodos:
* Sum: El método `.sum()` sirve para sumar todos los datos de una columna o conjunto de datos dado.

## Personas que pueden cubrir el valor de la canasta básica Familiar por año
En esta consulta se decidió obtener el número de personas que tienen un sueldo mayor a la canasta básica ecuatoriana a lo largo de los años, la canasta básica la obtuvimos de una página que puede ser encontrada en la página de Fuentes de esta wiki.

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
En primer lugar se utiliza `.filter()` para obtener todos los datos pertenecientes a tal año, luego se utiliza `.withCoumn()` para agregar una columna en la cual se va a almacenar un dato booleano debido a que se utiliza el método `expr()`, luego, se cómo este dato se almaceno en una variables, se utiliza `.gropuBy()` y `.count()` para agruparlos según la columna con datos booleanos y contar cuantos datos existen del mismo. Final mente se utiliza display para mostrar los datos.

### Métodos:
* Expr: Este método devuelve un dato booleano, el cual es determinado por una condición especificada.

## Porcentaje de las personas que pueden solventar el precio de la canasta básica en las 3 ciudades más caras del Ecuador
Esta consulta es parecida a la anterior, pero, se filtran los datos por una provincia en específico.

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
Para esta consulta se cambia la condición en `.filter()`, a parte de filtrarlos por año también se los filtra por su id, luego en `.withColumn()` se cambia el valor con el cual se los va a comparar por la canasta básica de cada provincia.

## Porcentaje de las personas que reciben más del sueldo mínimo unificado
Esta consulta es parecida a una de las anteriores, pero, en lugar de obtener el número de personas que tienen un sueldo mayor a la canasta básica ecuatoriana, se obtiene el numero que supera el sueldo básico a lo largo de los años. El valor del sueldo básico se obtuvo del link en la página de Fuentes de la wiki de este proyecto.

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
Para esta consulta se puede utilizar el mismo código de la consulta en la cual se obtiene el número de personas que superan la canasta básica, pero con la diferencia de que se cambia la condición de `expr()`, cambiando el costo de la canasta básica por el sueldo básico respectivo de cada año.