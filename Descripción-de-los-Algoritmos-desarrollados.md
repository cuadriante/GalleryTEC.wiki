## Huffman Code

1. **_Ordenamiento bubble sort_**: El algoritmo de ordenamiento se implementó para ordenar cada iteración de la construcción del árbol de Huffman. Al añadir un nuevo nodo padre, se necesita ordenar de nuevo el vector raíz. El algoritmo se desarrolló de forma que se compara la frecuencia de todos los píxeles, y hace un swap en el caso que corresponda. El ordenamiento es de menor a mayor. 

![Bubble sort](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Captura%20de%20pantalla%20de%202021-11-25%2023-26-46.png)

2. **_Algoritmo de compresión de Huffman_**: El algoritmo de compresión de Huffman aprovecha la construcción del árbol mencionada anteriormente. El algoritmo crea un nodo padre y le asigna dos hijos correspondientes a los nodos con la frecuencia más pequeña en ese momento. Luego el algoritmo añade al nodo padre al vector raíz y elimina a sus hijos de este vector. Cuando el vector tenga un tamaño de un elemento, la construcción del árbol se detiene y prosigue a recorrer el árbol para definir la codificación de cada nodo hoja, es decir, de cada píxel. A medida que se asocia un código a un pixel, este se almacena en una clase Dictionary, la cual genera un archivo JSON con dichas asociaciones.

![Compresion](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Captura%20de%20pantalla%20de%202021-11-25%2023-36-31.png)

3. **_Algoritmo de decompresión de Huffman_**: El algoritmo de decompresión de Huffman toma como base el árbol construido durante la compresión, y lee el archivo JSON que contiene el diccionario. La codificación dentro del archivo JSON guía al algoritmo hacia un nodo hoja y retorna el píxel de ese nodo.

![Decompresion](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Captura%20de%20pantalla%20de%202021-11-25%2023-36-40.png)

## MongoDB

1. **_Agregar, modificar y eliminar usuarios, imágenes o galerías_**: La creación, modificiación y eliminación de usuarios y sus respectivas galerías se implementó por medio de la colección users, utilizando documentos de bsoncxx e insertandolos a la base de datos de dicha colección. La creación, modificación y eliminación de imágenes se implementó de manera similar, esta vez en la colección imágenes. Se utilizaron las funciones de MongoDb insert, update y delete, además de recursividad para recorrer los documentos. La figura 2.1 . muestra la utilización de la función de _insert_one_ para la creación de un documento en la colección de usuarios en la base de datos. La figura 2.2. muestra un ejemplo de un método que verifíca la existencia de un usuario en la base de datos por medio de recursividad. 

![adduser](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/addUserToDb.jpeg)

**Figura 2.1.** Creación de un documento en la colección _users_ de la base de datos GalleryTec por medio de la función de _insert_one_ de mongoDb, que incluye el nombre de usuario, la contraseña y las galerías (inicialmente vacío). 

![checkforuser](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/checkForUserInDb.jpeg)

**Figura 2.2.** Chequeo de la existencia de un usuario en la colección _users_ de la base de datos GalleryTEC, por medio de un cursor y una recorrida recursiva por los documentos de la base de datos. 

## RAID 5

1. **_Algoritmo XOR_**: El algoritmo XOR compara dos cadenas de texto que posean la misma extensión para crear una tercera cadena donde, si los elementos de ambas cadenas -en la misma posición- son iguales se agrega un 0 a la tercera cadena, en caso contrario se agrega un 1 (Figura 3.1). De este modo, cualquier segmento de código en cualquier disco (aunque no haya sido generado por medio de XOR) puede recuperarse si existe otro segmento que sí haya sido generado por este.

![XOR](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/xor.png)

**Figura 3.1.** Algoritmo XOR implementado.

2. **_Recuperación de disco perdido_**: El sistema realiza una revisión entre los discos, basado en una imagen existente, para determinar si en algún disco falta información con respecto a los demás (Figura 3.2). En caso de faltar información, la aplicación toma los códigos almacenados en los demás discos y aplica el algoritmo XOR para restaurar el segmento faltante (Figura 3.3). En caso de que falten 2 o más discos, el sistema ya no es capaz de recuperarse.

![Check](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/recoveryCheck.png)

**Figura 3.2.** Revisión de fallo de discos.

![Recover](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Recover.png)

**Figura 3.3.** Algoritmo de recuperación de imágenes

3. **_Distribuidor de código_**: Dado que la información tiene que distribuirse entre los discos de la aplicación (en este caso 5), se aplica un módulo 4 a la extensión del código completo, de este modo se determina si algún o algunos de los disco tendrán más dígitos almacenados que los demás (Figura 3.4). Esto permite identificar cuantos bits de cada cadena de texto corresponden al código de la imagen y cuántos discos poseen bits extra para completar el largo de la cadena binaria. Además, cada uno de los discos guarda el largo de cada cadena binaria, así como el diccionario asociado a la imagen.

![Splitter](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Splitter.png)

**Figura 3.4.** Distribuidor de código para los 4 segmentos.