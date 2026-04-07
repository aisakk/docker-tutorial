Docker es una herramienta que simplifica el proceso de desarrollo, empaquetado e implementación de aplicaciones. 
Resuelve el  problema de "funciona en mi máquina"  al garantizar que el código se ejecute de forma idéntica en diferentes entornos.

Los contenedores son programas ligeros que contienen todo el código, las bibliotecas y las dependencias que la aplicación necesita para funcionar.
Los contenedores comparten el núcleo del sistema operativo anfitrión, pero mantienen las aplicaciones y sus dependencias aisladas.
Esto hace que los contenedores se inicien más rápido, consuman menos recursos y sean portátiles entre diferentes entornos.

##Comandos de Docker
Docker proporciona un conjunto de comandos que permiten crear, gestionar y ejecutar contenedores fácilmente:
Docker originalmente utilizaba comandos sencillos e individuales para cada tarea. Con el tiempo, a medida que se añadieron más funciones, este enfoque se volvió más difícil de gestionar. 
Para que la interfaz fuera más clara y estructurada, Docker introdujo un sistema de comandos basado en objetos, agrupando los comandos según el tipo de recurso que controlan.

Esto hace que la interfaz de línea de comandos sea más organizada y fácil de entender, y aunque los comandos antiguos se mantienen por motivos de compatibilidad, se recomienda el formato más reciente para su uso continuado.

|Antiguo mando|	Nuevo comando (recomendado)|	Objetivo|
|:---:|:---:|:---:|
|docker ps|	docker container ls|	Contenedores de lista|
|docker run|	docker container run|	Ejecutar un comando en un nuevo contenedor|
|docker rm|	docker container rm	|Retire uno o más contenedores|
|docker images|	docker image ls	|Lista de imágenes|
|docker rmi|	docker image rm	|Eliminar una o más imágenes|

##Comando Docker Container Run
Este es el comando más fundamental. Crea un nuevo contenedor a partir de una imagen específica y luego lo inicia. Si la imagen no se encuentra localmente, Docker intentará buscarla automáticamente  pull primero.
```
docker container run <image_name>
Para dar nombre al contenedor
$ docker container run --name <nombre_del_contenedor> <nombre_de_la_imagen>
```

##Docker Pull
Este comando te permite descargar cualquier imagen presente en el registro oficial de Docker , Docker Hub . Por defecto, descarga la imagen más reciente, pero también puedes especificar la versión.
```
docker pull <nombre_de_imagen>
```

##Docker PS
Este comando (por defecto) nos muestra una lista de todos los contenedores en ejecución. Podemos usar varias opciones con él.

-a flag:  nos muestra todos los contenedores, detenidos o en ejecución.
-l flag: nos muestra el último contenedor.
-q flag : muestra solo el Id de los contenedores. 
```
docker ps [opciones..]

```

##Detención del contenedor Docker
Este comando te permite detener un contenedor si ha fallado o si quieres cambiar a otro.
```
docker container stop <ID_del_contenedor>
```
##Inicio del contenedor Docker
Supongamos que quieres reiniciar el contenedor detenido; puedes hacerlo con la ayuda de este comando.
```
docker container start <ID_del_contenedor>
```

##Docker rm
Elimina uno o más  contenedores detenidos  . No se puede eliminar un contenedor que aún esté en ejecución; primero hay que detenerlo. Para detener un contenedor, puede usar el comando `docker stop <nombre_o_ID_del_contenedor>`.

Algunas banderas importantes:

-f: elimina el contenedor de forma forzada.
-v flag: elimina los volúmenes.
-l flag: elimina el enlace específico mencionado.
```
docker rm {opciones} <nombre_o_ID_del_contenedor>
```
##Docker RMI
Para eliminar la imagen en Docker, puedes eliminar las imágenes que no sean útiles del almacenamiento local de Docker para liberar espacio.
```
docker rmi <ID de imagen/nombre de la imagen>
```
##Imágenes de Docker
Muestra todas las imágenes descargadas que se encuentran en nuestro sistema.

$ images Docker

##Docker Push
Una vez que hayas creado tu propia imagen personalizada usando Dockerfile, debes almacenarla en el registro remoto DockerHub. 
Para ello, debes subir tu imagen usando el siguiente comando. ¿ Quieres saber más sobre cómo subir una imagen de contenedor a un repositorio Docker?

```
docker push <Nombre de la imagen/ID de la imagen>
```

##Compilación de Docker
El comando `docker build` se utiliza para construir las imágenes de Docker con la ayuda de un Dockerfile.
```
docker build -t image_name:tag .
```

##Docker Stop
Puedes detener e iniciar los contenedores Docker para realizar el mantenimiento de los mismos. Para detener e iniciar contenedores específicos, puedes usar los siguientes comandos.

```
docker stop container_name_or_id
```
Detener varios contenedores
En lugar de detener un solo contenedor, puede detener varios contenedores a la vez utilizando los siguientes comandos.
```
docker stop container1 container2
```

##Reinicio de Docker
Al ejecutar contenedores en Docker, es posible que se produzcan errores y que los contenedores no se inicien. Para solucionar el problema, puede reiniciar los contenedores utilizando los siguientes comandos.

docker restart container_name_or_id
