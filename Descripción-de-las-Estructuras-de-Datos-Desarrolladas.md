## Huffman Code

1. **_Árbol binario de Huffman_**: Se implementó la construcción de un árbol binario de Huffman para almacenar los nodos según su repetibilidad. El árbol inicia con una "raíz", la cual es un vector que contiene los nodos de los píxeles de la imagen. El árbol crece de manera que los píxeles del vector que menos se repiten se vuelven hijos de un nodo padre generado por el algoritmo de compresión. El algoritmo crea una instancia para el nodo padre, le asigna como frecuencia la suma de las frecuencias de los dos primeros nodos del vector y asigna a estos nodos como sus hijos (izquierdo y derecho). El método de "inserción" recibe como parámetro a dicho nodo padre, para luego añadirlo al vector raíz y eliminar a sus hijos de dicho vector, ya que no forman parte de él. 

![](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Captura%20de%20pantalla%20de%202021-11-25%2023-51-25.png) 

2. **_Nodo_**: El nodo es una instancia que le da estructura al árbol de Huffman. Se utilizó para almacenar un determinado píxel de la imagen y la frecuencia con la que este píxel se repite en la imagen. El nodo posee dos constructores: uno para los nodos hojas, que sí deben contener información del pixel, y por ende recibe esto como parámetro; y otro sin parámetros, esto para la creación de nodos padres que no necesitan información de píxel. Cada nodo contiene un atributo puntero hacia su posible hijo izquierdo y su posible hijo derecho. Durante la construcción del árbol se asignan según corresponda.   

![](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Captura%20de%20pantalla%20de%202021-11-25%2023-51-33.png)

## MongoDB

1. **_Vector_**: Se utilizaron vectores para el almacenamiento temporal de información necesaria de cada usuario, como sus galerías, las iágenes de una galería o la metadata de sus imágenes. La figura 2.1. muestra un ejemplo de un método en el cual se utliza un vector para la recopilación de todas las imágenes de una galería de un usuario. 

![Vector](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/vectorExample.jpeg)

**Figura 2.1.** Recopilación de imágenes de una galería de un usuario por medio de un vector. 

2. **_Documentos_**: A partir de MongoDB, se implementaron dos colecciones para el almacenamiento de la información de los usuarios y sus imágenes, la cual se manejó en documentos. La primera colección corresponde a _users_ o usuarios. Esta maneja la información del nombre de usuario, su contraseña y sus galerías en un documento. El nombre de todas las galerías se almacena en un documento _array_. La segunda colección corresponde a _images_ o imágenes. Esta maneja en un documento la información de cada imágen, incluída el usuario y galería al que pertenece, su metadata (nombre, autor, año de creación, tamaño, descripción) y el url que le corresponde. La figura 2.2. muestra un ejemplo de cómo se distribuye la información en los documentos de la base de datos GalleryTEC, en la colección de usuarios. 

![cmdline](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/cmdline.png)

**Figura 2.2.** Visualización de datos en documentos de colección users en base de datos GalleryTEC. 
## RAID 5

1. **_Ptree_**: La librería Property Tree permite el almacenamiento de datos con estructura json de forma temporal para facilitar la comunicación entre la aplicación y el archivo Json donde se planea escribir la información. Esta clase brinda la posibilidad de realizar uniones de nodos o asignar distintas clases de datos como enteros, cadenas de texto o valores binarios. En la figura 3.1 se muestra como se agregan distintos nodos Ptree a un nodo superior para formar el json completo de una imagen.

![cmdline](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Ptree.png)

**Figura 3.1.** Almacenamiento de datos por medio de Ptree.


2. **_Json_**: La aplicación cuenta con una serie de archivos Json encargados de guardar segmentos del código de compresión de la imagen. Cada uno de estos archivos almacena datos de las imágenes identificadas por medio de un ID único, teniendo datos singulares como la cadena binaria o el indicador de paridad y datos en común como el diccionario asociado o el largo de la cadena almacenada en cada disco. (Figura 3.2)

![cmdline](https://github.com/cuadriante/GalleryTEC/blob/master/Wiki/Json.png)

**Figura 3.2.** Imagen con ID=1 almacenada en Json.

***