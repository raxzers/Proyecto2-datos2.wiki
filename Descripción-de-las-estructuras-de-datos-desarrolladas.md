# Listas enlazadas 

Con las listas enlazadas de carácter genérico podemos crear grandes grupos de diferentes variables. Para este proyecto se utilizará dicha estructura de datos para almacenar desde números enteros hasta instanciación de creaturas para el juego donde cada contenedor guardará la información de la de la variable y una dirección al siguiente elemento el último elemento estará apuntando a nulo hasta que se incluya un nuevo elemento al final de la lista.
 

Este es un ejemplo de lista que contiene el objeto creaturas;
```C++
LinkedList<Creaturas> *pob= new LinkedList<Creaturas>();
```