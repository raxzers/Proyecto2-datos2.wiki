# A asterisco
Con la matriz generada por el jugador este algoritmo encuentra la ruta más corta desde el punto inicial hasta el punto final, por el cual las criaturas del juego se moverán para llegar a la salida del laberinto dando como resultado las celdas de la matriz por la cual tiene que moverse el objeto.

# Maze backtracking 

Una matriz de enteros donde el 1 representa el paso libre y el 0 representa bloqueo este algoritmo comenzará a moverse desde el punto inicial hasta el punto final, previamente, dado, apartes este crea una matriz de valores booleanos dónde guarda sí el punto en esa matriz ya ha sido visitado. El funcionamiento comienza moviéndose hacia las cuatro direcciones y sí se topa con un obstáculo en las cuatro direcciones se devuelve un espacio e intenta a moverse a las otras tres direcciones y así ejecutará este proceso hasta encontrar la salida o no. 

 
# Algoritmo genético 

Este algoritmo toma una población de 20 individuos los ordena mediante el algoritmo de ordenamiento de burbuja tomando como factor de evaluación el fitness de cada uno de los individuos para después obtener los diez mejores cruzarlos y realizar los procesos de mutación e inversión donde los valores son se obtiene un valor aleatorio de 1 a 1000 se evalúa si este es menor a la tasa de mutación y después se evalúa contra la tasa de la inversión para luego para conocer si tiene inversión y des pues aplicar mutación en un cromosoma de la creatura ponerlos en la lista y luego volverlos a ordenar. 