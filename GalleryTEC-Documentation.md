# GalleryTEC
### Algoritmos y Estructuras de Datos II

***

### **Descripción del problema**:

***

### **Diagrama de clases**:

***

### **Estructuras de datos desarrolladas**:

1. **_Árbol binario de Huffman_**: Se implementó la construcción de un árbol binario de Huffman para almacenar los nodos según su repetibilidad. El árbol inicia con una "raíz", la cual es un vector que contiene los nodos de los píxeles de la imagen. El árbol crece de manera que los píxeles del vector que menos se repiten se vuelven hijos de un nodo padre generado por el algoritmo de compresión. El algoritmo crea una instancia para el nodo padre, le asigna como frecuencia la suma de las frecuencias de los dos primeros nodos del vector y asigna a estos nodos como sus hijos (izquierdo y derecho). El método de "inserción" recibe como parámetro a dicho nodo padre, para luego añadirlo al vector raíz y eliminar a sus hijos de dicho vector, ya que no forman parte de él.  

2. **_Nodo_**: El nodo es una instancia que le da estructura al árbol de Huffman. Se utilizó para almacenar un determinado píxel de la imagen y la frecuencia con la que este píxel se repite en la imagen. El nodo posee dos constructores: uno para los nodos hojas, que sí deben contener información del pixel, y por ende recibe esto como parámetro; y otro sin parámetros, esto para la creación de nodos padres que no necesitan información de píxel. Cada nodo contiene un atributo puntero hacia su posible hijo izquierdo y su posible hijo derecho. Durante la construcción del árbol se asignan según corresponda.   

***

### **Algoritmos desarrollados**:

1. **_Ordenamiento bubble sort_**: El algoritmo de ordenamiento se implementó para ordenar cada iteración de la construcción del árbol de Huffman. Al añadir un nuevo nodo padre, se necesita ordenar de nuevo el vector raíz. El algoritmo se desarrolló de forma que se compara la frecuencia de todos los píxeles, y hace un swap en el caso que corresponda. El ordenamiento es de menor a mayor. 

2. **_Algoritmo de compresión de Huffman_**: El algoritmo de compresión de Huffman aprovecha la construcción del árbol mencionada anteriormente. El algoritmo crea un nodo padre y le asigna dos hijos correspondientes a los nodos con la frecuencia más pequeña en ese momento. Luego el algoritmo añade al nodo padre al vector raíz y elimina a sus hijos de este vector. Cuando el vector tenga un tamaño de un elemento, la construcción del árbol se detiene y prosigue a recorrer el árbol para definir la codificación de cada nodo hoja, es decir, de cada píxel. A medida que se asocia un código a un pixel, este se almacena en una clase Dictionary, la cual genera un archivo JSON con dichas asociaciones.

3. **_Algoritmo de decompresión de Huffman_**: El algoritmo de decompresión de Huffman toma como base el árbol construido durante la compresión, y lee el archivo JSON que contiene el diccionario. La codificación dentro del archivo JSON guía al algoritmo hacia un nodo hoja y retorna el píxel de ese nodo.

***

* Eduardo Bolívar
* Adriana Calderón
* Gregory Alpízar
