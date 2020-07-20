<h1 align="center">Apache Spark</h1>
<h3>¿Qué es Apache Spark?</h1>
<p>Apache spark es un framework open-source, el cual su función principal es paralelizar o dividir el código escrito en X número de máquinas. Logra esto gracias a que trabaja con un sistema de computación distribuido en clusters de máquina, cada cluster se puede definir como una maquina diferente la cual tiene instalada por defecto, la misma o una versión diferente del framework. Gracias a esto Apache Spark otorga una mayor eficiencia en su código, especialmente en el Big Data, que es donde más se suele utilizar este framework.</p>
<h3>Historia:</h3>
<p>Alrededor del año 2009 Matei Zaharia desarrollo el framework Spark en la universidad de Berkeley en California-Estados Unidos. Después de un año, en el 2010 Spark fue liberado como un framework open-source o de código abierto. Tres años después, este fue donado a la compañía de software Apache Software Fundación bajo la licencia Apache 2.0 y en poco tiempo Spark, ahora renombrado como Apache Spark, se convirtió en uno de los proyectos mas importantes de la compañía.</p>

<div align="center">

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/apache.png)
</div>
<h3>Características:</h3>

* Proporciona API para Scala, Java, Python y R.
* Permite ver el procesamiento en tiempo real de los datos con los que se está trabajando.
* La información se procesa en la memoria, de tal forma que obtiene una mayor velocidad en el procesamiento de datos.
* Si la información con la que se esta trabajando es demasiado grande para la memoria, se puede almacenar parte de esta en el disco.

<div align="center">

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/spark.jpg)
</div>

<h3>Catalyst</h3>
<p>Catalyst es un framework utilizada por Spark SQL, principalmente, para optimizar consultas que realice el programador. Funciona de tal forma que cuando se ingresa la sentencia en SQL, Catalyst construye una numerosa cantidad de “planificaciones físicas” para la visualización y de todas estas elige a una, la que mejor se adapte al modelo que se debería construir con la sentencia, para finalmente presentar la consulta ingresada inicialmente de una manera ordenada y entendible. Este framework se basa en construcciones del lenguaje de programación Scala.

Sus características más remarcables es que gracias a Catalyst se pueden aprovechar de mejor manera los recursos avanzados del lenguaje de programación con el que se trabaja y que les permite a programadores externos agregar nuevos tipos de datos y nuevas reglas a este framework de tal forma que las herramientas para optimizar las consultas se vuelven muy variadas.</p>

<div align="center">

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/Catalyst-Optimizer-diagram.png)
</div>