## Huffman Code

1. **_Ordenamiento bubble sort_**: El algoritmo de ordenamiento se implementó para ordenar cada iteración de la construcción del árbol de Huffman. Al añadir un nuevo nodo padre, se necesita ordenar de nuevo el vector raíz. El algoritmo se desarrolló de forma que se compara la frecuencia de todos los píxeles, y hace un swap en el caso que corresponda. El ordenamiento es de menor a mayor. 

2. **_Algoritmo de compresión de Huffman_**: El algoritmo de compresión de Huffman aprovecha la construcción del árbol mencionada anteriormente. El algoritmo crea un nodo padre y le asigna dos hijos correspondientes a los nodos con la frecuencia más pequeña en ese momento. Luego el algoritmo añade al nodo padre al vector raíz y elimina a sus hijos de este vector. Cuando el vector tenga un tamaño de un elemento, la construcción del árbol se detiene y prosigue a recorrer el árbol para definir la codificación de cada nodo hoja, es decir, de cada píxel. A medida que se asocia un código a un pixel, este se almacena en una clase Dictionary, la cual genera un archivo JSON con dichas asociaciones.

3. **_Algoritmo de decompresión de Huffman_**: El algoritmo de decompresión de Huffman toma como base el árbol construido durante la compresión, y lee el archivo JSON que contiene el diccionario. La codificación dentro del archivo JSON guía al algoritmo hacia un nodo hoja y retorna el píxel de ese nodo.

## MongoDB

1. **_Agregar usuarios, imágenes o galerías_**: La creación de usuarios y sus respectivas galerías se implementó por medio de la colección users, utilizando documentos de bsoncxx e insertandolos a la base de datos de dicha colección. La creación de imágenes se implementó de manera similar, esta vez en la colección imágenes.

2. **_Modificar imágenes o galerías_**

3. **_Borrar imágenes o galerías_**
