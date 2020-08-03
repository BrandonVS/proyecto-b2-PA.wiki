<h1 div align="center">Reporte general ENEMDU</h1>

<h2>Presentación</h2>
<p div align="justify">
Con el fin de implementar los conceptos aprendidos en el presente ciclo, la asignatura de programación avanzada vio conveniente el desarrollo y estudio de un “DataFrame”, el cual es un cúmulo de datos, en este caso de 622776, que están organizados en columnas, 16 para ser más específicas. El Trabajo de los estudiantes es desentrañar la información que almacena este banco de información y presentarlo al espectador general de tal forma que este pueda entender sin la necesidad de tener conocimientos profundos sobre los procesos que se realizaron para generar los resultados.</p>
<h2>Contexto</h2>
<br\>
<p div align="justify">
La información que se verá a continuación fue obtenida de la página www.ecuadorencifras.com, el cual recopila información concerniente al entorno social, económico y distributivo en el país. Esta tiene como temática principal el estado de empleo y subempleo del país durante los años 2015 a 2019, el cual está distribuido en grupos de ocupación y ramas de actividades. Además, presenta la localización de donde se hizo (provincia y cantón), rasgos generales del individuo, como son la etnia, género y estado civil.</p>
 
<h2>Desarrollo </h2>
<p div align="justify">
Como se explicó anteriormente, la información al ser tan amplia y diversa se decidió tener un panorama más minimalista, que muestre como está distribuida la población de este dataframe, por lo que se <b>dividió la población según el grupo ocupación</b>, el cual representa el tipo de trabajo que desempeña un individuo a nivel general.</p>

<div align="center">
<img src ="https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta1.PNG">
</div>

<p div align="justify"> 
Como se puede apreciar en la grafica1 el empleo más común es el ‘Trabajadores no calificados, ocupaciones elementales”, seguida de “Trabajad. De los servicios y comerciales”, dos grupos de ocupación accesibles a casi todas las personas puesto que, tanto el nivel de estudio como económico no son un impedimento, explicando a su vez, por que los grupos con menor porcentaje son los más especializados.  
La gráfica anterior engloba a toda la información, pero se debe recordar que esta fue recolectada durante los últimos 5 años por lo que se puede apreciar el crecimiento o decrecimiento que han sufrido estos grupos durante el paso del tiempo </p>

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta2.png)

<p div align="justify"> 
A través de esta visualización podemos reconocer los siguientes puntos: 1) Los grupos que en la anterior graficación eran los más amplios, en este gráfico son los de valores más altos, por lo que se puede apreciar que ninguno de estos despunto o creció abruptamente. 2) Existe un patrón entre todos los grupos el cuál es una disminución en los años 2016 y 2018, además de un aumento en el 2017 

Las Gráficas mostradas solo reflejan la cantidad de personas que pertenecían a un grupo ocupación y por lo tanto tiene un empleo, pero ¿Qué sucede con el resto?, para poder responder esta incógnita se genero el siguiente cuadro</p>

<div align="center">
<img src = "https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta3.PNG">
</div>

<p div align="justify">
La gráfica muestra que, de los 622776 registros una media de 5000 se encuentra sin un grupo de ocupación y supuestamente esto debería simbolizar que no generan un ingreso económico, pero al revisar la información se localizó la siguiente irregularidad</p>

<div align="center">
<img src = "https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consultaComplementaria1.png">
</div>

<p div align="justify">
Durante los años 2015 y 2016 existieron personas que a pesar de no pertenecer a un grupo generaban un ingreso económico, luego de investigar esta irregularidad en el sitio web donde se obtuvo la información, se llego a la conclusión de que estas personas ejercían una profesión no asignada a ningún grupo y que durante el pasar de los años fueron asignados, es debido a esto que a partir de 2017 no existen más irregularidades. 
Una vez identificamos todos los miembros de esta columna, se decidió investigar <b>¿Cuánto dinero ha generado cada grupo durante los últimos 5 años? </b>, los resultados fueron lo siguientes: </p>

<div align="center">
<img src = "https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta4.png">
</div>

<p div align="justify">
El grupo que más ha generado es el de Profesionales, científicos e intelectuales el cual a su vez es el quinto grupo con más personas, esto da una primera perspectiva sobre la cantidad de dinero que genera este grupo. Posteriormente el siguiente grupo es trabajadores de servicios y comerciantes, el cuál es el segundo con más personas. Finalmente, Trabajadores no calificados, ocupaciones elementales, es el quinto que más genera ingresos a pesar de que este tenga el mayor grupo de personas.</p>

<b>Distribución de los Grupos de Ocupación según las provincias </b>

<p div align="justify">
Los grupos de ocupación son ejercidos en diferente medida según la provincia, esto es, puesto a que como el Ecuador al estar diseccionada en 4 regiones presenta una serie de ambientes diversos en donde algunas actividades son más accesibles de realizar. Al investigar al respecto en el dataframe se muestra la siguiente gráfica:</p>

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta5.png)

<p div align="justify">
Como se observa la provincia con el número más alto de personas en la mayoría de los grupos de ocupación es Guayas, esto es sencillo de interpretar, ya que, es una de las provincias más grandes del país, además de ser portuaria, lo que provoca un flujo constante de personas. Por otro lado, la provincia con menor grupo de ocupación en general es Galápagos, esto puede ser debido a la cantidad de espacio habitable y a sus políticas de ingreso.
Para conocer mejor el estado del país se indago sobre el promedio de <b>ingreso laboral según la provincia</b>, con el motivo de poder hacer una comparativa el resultado anterior. </p>

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta6.png)

<p div align="justify">
A primera vista esta visualización es correcta, pero tiene un defecto y estos son los outliers, el cual es un termine ingles que hace referencia a números muy grandes o pequeños en comparación al resto que provoca que una alteración cuando se necesita obtener un promedio. Para obtener un resultado más fiable se suprimió dichos números </p>

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consultaComplementaria2.png)

<p div align="justify">
La nueva gráfica nos deja concluir lo siguiente: 1) Los outliers se ubicaron principalmente en los grupos Fuerzas Armadas y personal directivo, administrativo, público y de empresas; 2) Las provincias que sufrieron una alteración considerable fueron Galápagos, Loja, Pichincha, Santo Domingo y Tungurahua. 3) Con o sin outliers la provincia con mayor ingreso laboral medio es Galápagos.
Posteriormente se agrupo la información de tal manera que se pudiese observar la cantidad de dinero genera por cada provincia en cada uno de los 5 años que tiene registrado el dataframe </p>

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta7.PNG)

<p div align="justify">
El resultado nos muestra un crecimiento por parte de todas las provincias en general, además de que las provincias que más han generado em estos últimos 5 años son Guayas, Pichincha y Tungurahua. Por otro lado, las provincias que menos han generado son Bolívar, esto puede ser por ser la provincia más pequeña del Ecuador y una de las menos habitadas, Galápagos, por lo explicado anteriormente y Morona Santiago. Finalmente, si se ve desde una perspectiva regional la región del Oriente es la que genera menos ingresos laborales.</p>

<p div align="justify">
El nivel de adquisición económica de una persona sirve para medir el nivel de comodidades/artículos que pueden consumir, aun así, existe puntos exactos en las que una persona necesita llegar para poder existir mínimamente. El primero es la canasta básica familiar (CFB), la cual muestra el monto mínimo medio que necesita una familia para tener todos los recursos mínimos, este cálculo se realiza cada año, por lo que sería injusto generar gráficos basándonos solo en un valor fijo por lo que en lugar de eso se tomará el valor de CBF de esa época y observar el porcentaje de personas que podían solventarla.</p>

[Canasta Familiar Básica 2015](https://www.ecuadorencifras.gob.ec//documentos/web-inec/Inflacion/canastas/Canastas_2015/Enero/1.%20Informe_Ejecutivo_Canastas_Analiticas_ene2015.pdf/)

[Canasta Familiar Básica 2016](https://www.ecuadorencifras.gob.ec//documentos/web-inec/Inflacion/canastas/Canastas_2016/Enero/1.%20Informe_Ejecutivo_Canastas_Analiticas_ene2016.pdf)

[Canasta Familiar Básica 2017](https://www.eluniverso.com/noticias/2017/02/07/nota/6036493/canasta-basica-enero-fue-7019)

[Canasta Familiar Básica 2018](https://www.elcomercio.com/actualidad/negocios/ingreso-familiar-supera-costo-de.html)

[Canasta Familiar Básica 2019](https://www.ecuadorencifras.gob.ec/documentos/web-inec/Inflacion/2020/Enero-2020/Boletin_tecnico_01-2020-IPC.pdf)

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta81.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta82.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta83.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta84.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta85.PNG)

<p div align="justify">
Los Datos reflejan un promedio del 15% de la población puede solventar dicha cantidad, mientras que un 65% no puede ya que recibe un ingreso laboral inferior a esto, finalmente existe cerca de un 20% de la población que no genera ingreso alguno. Posteriormente se quiso analizar el porcentaje de población que podía solventar la canasta básica en el último año (2019) tomando como referencia las ciudades caras del Ecuador , obteniendo los siguientes resultados</p>

[enlace de referencia](https://www.eluniverso.com/noticias/2020/01/07/nota/7679187/loja-ciudad-mas-cara-ecuador-inec-2019)

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta91.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta92.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta93.PNG)


<p div align="justify">
Estos datos muestran que Loja siendo la ciudad más cara del Ecuador los ciudadanos registrados que pueden solventar la canasta básica familiar son del 14% casi el mismo porcentaje que Guayaquil, con la diferencia de que este segundo tiene 10 veces más la cantidad de registros. Cuenca por otro lado muestra una perspectiva más optimista siendo el 24% capaz de solventar este parámetro. </p>

<p div align="justify">
Estos resultados generan un panorama poco alentador, por lo que se decidió calcular otro punto de referencia con el fin de saber si este patrón sigue persistente, para esto, se calculó el <b>porcentaje de los salarios básicos unificados.</b></p>

![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta101.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta102.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta103.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta104.PNG)
![](https://github.com/BrandonVS/proyecto-b2-PA/blob/master/ImagenesWiki/reporte/consulta105.PNG)

<p div align="justify">
Los resultados se pueden resumir en que casi el 40% de la población tiene un ingreso laboral superior o igual a básico, siendo el año más alto 2015 y el más bajo 2016. Así mismo, el otro 40% no recibe dicho monto como ingreso laboral. Esta es una perspectiva más alentadora, pero que refleja que menos del 50% de las personas ingresadas en el dataframe son remunerados según el valor mínimo puesto por el estado </p>
