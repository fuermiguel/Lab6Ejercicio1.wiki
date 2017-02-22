# Instalación libGDX

LibGDX cuenta con un asistente de configuración de proyectos en el que definiremos qué propiedades tendrá nuestro proyecto. Este asistente se encargará de descargar todo lo necesario y de generar los ficheros que nos permitirán importar el proyecto en nuestro IDE. 

Para descargar el asistente, accederemos a la sección Download de la página oficial:
[GDX-setup.jar](http://libgdx.badlogicgames.com/download.html)

El fichero descargado será el GDX-setup.jar.
Para ejecutarlo tendremos que abrir un terminal y ejecutar el comando > java -jar /ruta/al/fichero/gdx-setup.jar

Se muestra una pantalla como esta:
![Imagen1](https://github.com/fuermiguel/Lab6Ejercicio1/blob/master/Imagenes/01.PNG "libGDX")

Una vez cumplimentados todos los atributos haremos clic en **Generate** y comenzará la descarga y configuración de los ficheros necesarios, si nos pregunta si queremos continuar con versiones más recientes de las android build tools o de las Android API, responde que sí.

Pantallazo de la ventana:
![Imagen2](https://github.com/fuermiguel/Lab6Ejercicio1/blob/master/Imagenes/02.PNG "libGDX")

Abrir el Android Studio, hacer clic en File / Open y seleccione el proyecto en la ruta indicada en el asistente. Una vez abierto, haciendo clic en la pestaña Project de la izquierda, podrá observar tres subproyectos:  
**android**, **core** y **desktop**; android y desktop nos servirán para configurar y personalizar la aplicación para cada una de las dos plataformas y en core definiremos los ficheros comunes, toda la implementación del juego. 

![Imagen3](https://github.com/fuermiguel/Lab6Ejercicio1/blob/master/Imagenes/03.PNG "libGDX")

Ejecutamos el proyecto en el emulador y se nos muestra lo siguiente.

![Imagen4](https://github.com/fuermiguel/Lab6Ejercicio1/blob/master/Imagenes/04.PNG "libGDX")

Sustituimos la imagen por una nuestra y lo ejecutamos como aplicación de escritorio.

![Imagen5](https://github.com/fuermiguel/Lab6Ejercicio1/blob/master/Imagenes/05.PNG "libGDX")


