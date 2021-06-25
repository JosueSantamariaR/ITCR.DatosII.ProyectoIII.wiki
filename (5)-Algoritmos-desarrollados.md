Algoritmo de paridad

Es un algoritmo encargado de la comprobación y generación de paridad, este valor de paridad es calculado al entrar el mensaje y antes de enviar el mensaje con la parte de checkeo se recalcula para ver si existe alguna alteración dando esto algún tipo de problema.
El código consiste principalmente en ciclos "if" de comprobación.

 for (int i = 0; i < variable.size()-1; ++i) {

        int temp = (int) ((unsigned char) variable[i]);

        if (temp % 2 == 1) {

            tempParidad = !tempParidad;

        }

        temp=temp >> (1);`



Algoritmo XOR

Para el caso de este algoritmo se aplica para cuando se ha perdido algún disco del RAID lo que proporciona recuperar la información de esta perdida, consiste en un algoritmo que se ejecuta con base en la demás información con el fin de recuperar la información.
Es un ciclo que se va ejecutando mientras aún existan valores y va seleccionando los datos para irlos ingresando al resultado final.

`while (tamano>0){`

        `char temp=var[0][tamano-1];`

        `for (int i=1;i<var.size();++i){`

            `temp=(char)(temp^var[i][size-1]);`

        `}`

        `compXOR.data()[size-1]=temp;`

        `tamano--;`

Huffman Code  

El Huffman Code comprime y descomprime mensajes.  
Compresión:  
Ordena cada caracter del mensaje por frecuencia de forma ascendente en un priority_queue, luego se une cada nodo de caracter hasta formar un arbol. Al final, en la queue solo habrá un nodo root.  
Descompresión:  
Una función recursiva recorre el arbol hasta llegar a un nodo hoja, el cual contiene el caracter.


