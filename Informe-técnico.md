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
* Select: Como no todas las columnas son de tipo numerico, se seleccionaron las mas importantes o interesantes para revisar sus datos, estas fueron "ingreso_laboral" la cual contiene los datos de los ingresos de cada persona y "edad" la cual contiene las edades de las mismas.
* Summary: Este es un metodo nativo de spark, el cual puede mostrar el conteo de datos existentes en cada columna, la media de datos, la desviacion media, el menor dato existente, el mayor dato existente y los datos que conforman el 25, 50 y 75 porciento de los datos.
* Show: Con este metodo se pueden visualizar los datos, ya que de otra forma solamente se muestra la estructura de los datos que se imprimieron y no la impresion.
## Outliers:
Despues de realizar una pequeña revision en las columnas "ingreso_laboral" y "edad" se decidio ver los datos mas grandes en dichas columnas para comprobar si existen datos demasiado grandes que alteren los datos.
```scala
dataD.select("ingreso_laboral").groupBy("ingreso_laboral").count.sort($"ingreso_laboral".desc).show(5)
dataD.select("edad").groupBy("edad").count.sort($"edad".desc).show(5)
```
### Metodos:
* Select: En primer lugar se seleccionan las columnas que se van a investigar con este metodo.
* GroupBy: Con el metodo `.groupBy()` se agrupan todos los valores iguales que se encuentren.
* Count: El metodo `.count()` funciona para contar cuantos datos existen, si se usa en conjunto con el metodo anterior, se cuentan cuantos datos iguales existen.
* Sort: Para una mejor visualizacion de datos se puede utilizar el metodo `.sort()` el cual ordena los datos segun una condicion. En este caso se le pide que se los ordene segun la columna con la que se esta trabajando, en conjunto del metodo `.desc` para que esten ordenados de forma descendiente.
* Show: Por ultimo se utiliza este metodo para poder visualizar estos datos.
