Este repositorio contiene el código Java del proyecto web junto con las librerías (jar) para correr el proyecto. 

Para correr la herramienta se requiere: 

-	Java SE 1.8 
-	Eclipse JEE Luna 
-	Apache Tomcat 8
Antes de correr la herramienta se recomienda primero aumentar la memoria principal de la maquina dedicada a Eclipse. El siguiente tutorial lo puede guiar al respecto dependiendo de la maquina que utilice (https://wiki.eclipse.org/FAQ_How_do_I_increase_the_heap_size_available_to_Eclipse%3F) 

Segundo se requiere que el directorio de instalación de Apache se encuentre en un directorio con privilegios de lectura y escritura. Adicionalmente es necesario hacer una configuración para que la herramienta corra directamente sobre el directorio de instalación de Apache y no sobre el directorio de eclipse, esto asegura que el sistema de manejo de archivos de herramienta funcione correctamente. Por ultimo es necesario aumentar los Timeouts del servidor (depende de la maquina). 

A continuación se deja una captura con la configuración sugerida para el servidor en eclipse 

![](http://imageshack.com/a/img633/9581/K0J15E.png)
