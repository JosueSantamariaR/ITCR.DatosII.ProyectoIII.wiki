## Disk Nodes
Los Disk Nodes se encargan de almacenar los datos del cliente y metadata relevante para el sistema, en cada nodo la aplicación TECFS-Disk debe asegurarse que el Disk Node tenga un tamaño fijo y que todos los bloques sean del mismo tamaño, cada uno de estos bloques debe almacenar libros y metadata. Cada Disk Node se representa por medio de una carpeta ubicada en un directorio definido por el usuario. Cuando se agrega un archivo de texto (.txt) a una de estas carpetas, el cambio es percibido por el TECFS-Disk y se procede a dividir el archivo agregado en los demás discos, aplicando la técnica xor.

![](https://github.com/Santamix728/ITCR.DatosII.ProyectoIII/blob/main/Archivos/tecfs.png)
