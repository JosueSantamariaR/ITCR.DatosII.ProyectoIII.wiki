### Bienvenidos a la wiki de Datos-II-Proyecto-2!

### Este es un proyecto de la carrera de Ingeniería en Computadores del curso Algoritmos y Estructuras de Datos 2.

> ### Realizado por:
> * Brenes Roda Yordi
> * Gatgens Rodriguez Ricardo
> * Santamaria Ramirez Josue

***
Este proyecto consiste en implementar un sistema de archivos basado en registros similar a una base de datos NoSQL

## Disk Nodes
Almacenan datos del cliente y metadata relevante
***


## TECFS-Disk
Debe asegurarse que cada Disk Node tenga un tamaño fijo y que los bloques sean del mismo tamaño, los bloques almacena libros y metadata

***

## Controller Node
Gestion de almacenamiento y lectura de los libros que forman parte del RAID, gestiona la distribución de libros, calculo de paridad y la obtención de información de los libros.

***

## Aplicaciones
ceRobot permite indexar archivos e insertarlos en el RAID guardando cada libro en partes diferentes
ceSearch busca los libros RAID donde se pueden ingresar palabras y retorna la lista de libros que coincidan
***
