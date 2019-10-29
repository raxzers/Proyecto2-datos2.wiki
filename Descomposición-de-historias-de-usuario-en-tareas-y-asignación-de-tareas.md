### Yo como usuario quiero una zona de validación para ver el juego
Tareas
* Hacer matriz de zona de validación, para visualizar las casillas con o  sin torres(Tarea asignada a Jonathan)
* Hacer matriz para calcular la ruta de los estudiantes(Tarea asignada a Gabriel).
* Crear zona de validación en interfaz(Tarea asignada a Jonathan)

### Yo como usuario quiero que la zona de validación sea una cuadrícula de 10x10 para el juego
Tareas 
* Realizar la matriz de 10X10 de tamaño(Tarea asignada a Gabriel).
* Realizar un zona de validación de 10X10 en interfaz(Tarea asignada a Jonathan)

### Yo como jugador quiero colocar cursos en cualquiera de los cuadros de la zona de intimidación para hacer evaluaciones a los estudiantes.
Tareas
* Crear los cursos (Tarea asignada a Gabriel).
* Crear los cursos en la interfaz(Tarea asignada a Jonathan)
* Validación de cursos en la interfaz(Tarea asignada a Jonathan)

### Yo como jugador quiero que los estudiantes ingresen por la parte de abajo de la zona de validación
Tareas
* Definir posición de inicio de cada estudiante en la zona inferior(Tarea asignada a Gabriel)
* Visualizar en la interfaz salida de los estudiantes en la zona inferior(Tarea asignada a Jonathan)

### Yo como jugador quiero que la zona de aprobación corresponda a la parte superior de la cuadrícula
Tareas
* Definir que los bloques superiores como zona de llegada (Tarea asignada a Gabriel)
* En interfaz visualizar punto de llegada la zona superior(Tarea asignada a Jonathan)

### Yo como usuario quiero que todos los cursos tengan 3 upgrades, para aumentar el nivel de curso.
Tareas
* Mejorar estadísticas de los cursos, en base de los que ya tiene(Tarea asignada a Jonathan).

### Yo como usuario quiero que cada upgrade sea más caro que el anterior.
Tareas:
* Definir costo de cada upgrade para cada tipo de torre (Tarea asignada a Gabriel).
* Hacer cada upgrade más caro (Tarea asignada a Gabriel)

### Yo como usuario quiero que los cursos tengan los siguientes atributos:  cantidad de créditos, cantidad de horas reales que el estudiante debe dedicar al curso, nivel de exigencia, velocidad de la evaluación, alcance de la evaluación, tiempo de regeneración de la evaluación especial, tiempo de recarga de la evaluación
Tareas:
* Definir la clase cursos con los atributos mencionados (Tarea asignada a Gabriel).
* Definir el valor para cada atributo dependiendo de la torre (Tarea asignada a Gabriel).
* Calcular el ataque de la torre en base a sus atributos(Tarea asignada a Jonathan).

### Yo como administrador quiero que en cada upgrade solo modifique los atributos que defina.
Tareas:
* Definir atributos a mejorar por upgrade (Tarea asignada a Gabriel).
* Re-calcular el ataque de las torres por cada upgrade(Tarea asignada a Jonathan).

### Yo como usuario quiero que los cursos evalúen a los estudiantes cuando se encuentren a su alcance
Tareas
* Definir alcance de cada tipo curso(Tarea asignada a Jonathan).
* Calcular cuando ataca el curso dependiendo de la ruta del estudiante (Tarea asignada a Gabriel).

### Yo como usuario quiero que cada vez que un estudiante reprueba, se le devuelve una cantidad de créditos al jugador basado en la categoría y tipo de cursos.
Tareas:
* Forma de conseguir créditos es reprobando estudiantes(Tarea asignada a Jonathan).
* Mejores estudiantes entregan mas cantidad de créditos (Tarea asignada a Gabriel).
* Mejores cursos reprobando estudiantes débiles entregan pocos créditos (Tarea asignada a Gabriel).

### Yo como usuario quiero quiero que los créditos que se retornan sea calculados.
Tareas:
* Cantidad de créditos ganados al reprobar un estudiante, es calculada según el tipo de estudiante y curso(Tarea asignada a Jonathan).

### Yo como usuario quiero que cada vez que se realice una evaluación se representa con signos de preguntas hacia dónde se encuentra el estudiante.
Tareas:
* Calcular cuando un estudiante esta a rango de una torre para atacar(Tarea asignada a Jonathan).
* En interfaz el ataque se visualiza con signos de preguntas (Tarea asignada a Gabriel).
* El ataque es hacia donde esta el estudiante(Tarea asignada a Jonathan).

### Yo como usuario quiero que los cursos sea visualmente representados por torres
Tareas:
* En interfaz visualizar la torres que corresponde a los diferentes tipos de cursos(Tarea asignada a Jonathan).
* Buscar una representación visual de cada tipo de cursos como torres (Tarea asignada a Gabriel).

### Yo como usuario quiero que haya una torre con arqueros, para que tengan las siguientes características: baja cantidad de créditos, baja cantidad de horas reales que debe dedicar el estudiante, bajo nivel de exigencia, evaluaciones sencillas, tiempo de recarga de evaluación bajo. Evalúa a una celda de distancia.
Tareas:
* Definir el curso torre con arqueros con sus atributos respectivos(Tarea asignada a Jonathan).
* Calcular el daño de la torre con arqueros(Tarea asignada a Gabriel).
* Definir el alcance de la torre con arqueros (Tarea asignada a Gabriel).
* Definir imagen que represente la torre con arqueros en la interfaz(Tarea asignada a Jonathan).

### Yo como usuario quiero que haya una torre con magos, para que tengan las siguientes características: baja cantidad de créditos, alta cantidad de horas reales que debe dedicar el estudiante, nivel de exigencia intermedio, evaluaciones de nivel intermedio, tiempo de recarga de evaluación bajo. Evalúa a dos celdas de distancia.
Tareas:
* Definir el curso torre con magos con sus atributos respectivos(Tarea asignada a Jonathan).
* Calcular el daño de la torre con magos(Tarea asignada a Gabriel).
* Definir el alcance de la torre con magos (Tarea asignada a Gabriel).
* Definir imagen que represente la torre con magos en la interfaz(Tarea asignada a Jonathan).

### Yo como usuario quiero que haya una torre con artilleros, para que tengan las siguientes características: alta cantidad de créditos, alta cantidad de horas reales que debe dedicar el estudiante, alto nivel de exigencia, evaluaciones de nivel intermedio, tiempo de recarga de evaluación intermedio. Evalúa a dos celdas de distancia.
Tareas:
* Definir el curso torre con artilleros con sus atributos respectivos(Tarea asignada a Jonathan).
* Calcular el daño de la torre con artilleros (Tarea asignada a Gabriel).
* Definir el alcance de la torre con artilleros (Tarea asignada a Gabriel).
* Definir imagen que represente la torre con artilleros en la interfaz(Tarea asignada a Jonathan).

### Yo como usuario quiero que haya una torre con lanza fuego, para que tengan las siguientes características: alta cantidad de créditos, alta cantidad de horas reales que debe dedicar el estudiante, alto nivel de exigencia, evaluaciones de nivel alto, tiempo de recarga de evaluación alto. Evalúa a tres celdas de distancia.
Tareas:
* Definir el curso torre con lanza fuego con sus atributos respectivos(Tarea asignada a Jonathan).
* Calcular el daño de la torre con lanza fuego (Tarea asignada a Gabriel).
* Definir el alcance de la torre con lanza fuego (Tarea asignada a Gabriel).
* Definir imagen que represente la torre con lanza fuego en la interfaz(Tarea asignada a Jonathan).

### Yo como usuario quiero colocar cursos en cada lugar disponible, y cuando seleccione un lugar poder escoger que tipo de curso puedo crear.
Tareas: 
* En interfaz hacer selección de donde quiero el curso(Tarea asignada a Jonathan).
* Al seleccionar el lugar, definir que tipo de curso quiere(Tarea asignada a Jonathan).
* Visualizar colocación del curso seleccionado(Tarea asignada a Jonathan)

### Yo como usuario quiero destruir los curso, para colocar un nuevo curso en ese lugar disponible, adicionalmente cada curso destruido devuelve la mitad de su valor original
Tareas:
* Eliminar curso seleccionado por el usuario(Tarea asignada a Jonathan).
* Habilitar casilla para un nuevo curso (Tarea asignada a Gabriel).
* Calcular cantidad de créditos que se devuelven con respecto al curso eliminado(Tarea asignada a Jonathan)

### Yo como usuario quiero que los estudiantes aparezcan por oleadas, para que cada oleada sea una generación que evoluciona.
Tareas:
* Definir la cantidad de estudiantes por oleada(Tarea asignada a Gabriel).
* Visualizar en interfaz salida de la oleada(Tarea asignada a Jonathan).
* Definir que cada oleada es una generación(Tarea asignada a Jonathan).
* Hacer que cada generación sea mejor que la anterior(Tarea asignada a Gabriel).
* Definir algoritmo genérico(Tarea asignada a Gabriel)
* Aplicar el algoritmo genérico después de cada ronda(Tarea asignada a Jonathan). 

### Yo como usuario quiero que los estudiantes se representan como ogros, con la siguientes características: son los estudiantes más comunes. Son resistentes a los arqueros y débiles contra los magos, artilleros y lanza fuego. Son lentos.
Tareas:
* Definir representación visual del estudiante como ogro(Tarea asignada a Jonathan).
* Definir los atributos de los ogros(Tarea asignada a Gabriel).
* Definir valores de los atributos de los ogros(Tarea asignada a Gabriel).
* Calcular resistencia de los ogros en base a los valores de sus atributos(Tarea asignada a Jonathan).

### Yo como usuario quiero que los estudiantes se representan como elfos oscuros, con la siguientes características:  son resistentes a los arqueros y magos pero débiles a los artilleros y lanza fuego. Tienen una velocidad intermedia.
Tareas:
* Definir representación visual del estudiante como elfos oscuros(Tarea asignada a Jonathan).
* Definir los atributos de los elfos oscuros(Tarea asignada a Gabriel).
* Definir valores de los atributos de los elfos oscuros(Tarea asignada a Gabriel).
* Calcular resistencia de los elfos oscuros en base a los valores de sus atributos(Tarea asignada a Jonathan).

### Yo como usuario quiero que los estudiantes se representan como harpías, con la siguientes características:  solo pueden ser atacados por artilleros y lanza fuego. Tienen una velocidad intermedia.
Tareas:
* Definir representación visual del estudiante como harpías(Tarea asignada a Jonathan).
* Definir los atributos de los harpías(Tarea asignada a Gabriel).
* Definir valores de los atributos de los harpías(Tarea asignada a Gabriel).
* Calcular resistencia de los harpías en base a los valores de sus atributos(Tarea asignada a Jonathan).

### Yo como usuario quiero que los estudiantes se representan como mercenarios, con la siguientes características: Son resistentes a los arqueros, magos y artilleros pero débiles a los lanza fuego. Son muy rápidos. 
Tareas:
* Definir representación visual del estudiante como mercenarios(Tarea asignada a Jonathan).
* Definir los atributos de los mercenarios(Tarea asignada a Gabriel).
* Definir valores de los atributos de los mercenarios(Tarea asignada a Gabriel).
* Calcular resistencia de los mercenarios en base a los valores de sus atributos(Tarea asignada a Jonathan).

### Yo como usuario quiero que los estudiantes tenga los siguientes atributos: vida, velocidad, resistencia los arqueros, magos,artilleros y lanza fuego.
Tareas:
* Definir salud para cada tipo de estudiante(Tarea asignada a Gabriel).
* Definir velocidad para cada tipo de estudiante(Tarea asignada a Jonathan).
* Definir resistencia a las torres para cada tipo de estudiante(Tarea asignada a Jonathan)

### Yo como usuario quiero que en cada generación se seleccione los estudiantes con mejores condiciones, para que atravesar la zona de validación.
Tareas:
* Crear oleada con los mejores individuos de su generación(Tarea asignada a Gabriel).

### Yo como usuario quiero que un algoritmo genético sea el encargado de realizar las generaciones con mejores condiciones, encargándose del cruce, mutación e inversión.
Tareas:
* Definir algoritmo genético(Tarea asignada a Jonathan).
* Escoger mejores individuos para el cruce(Tarea asignada a Gabriel).
* Definir porcentaje de mutación(Tarea asignada a Gabriel)
* Definir porcentaje de inversión (Tarea asignada a Gabriel)
* Seleccionar nueva generación(Tarea asignada a Jonathan).

### Yo  como administrador quiero que los estudiantes seleccionados en cada generación para atravesar por la zona de validación deben de usar el algoritmo de Backtraking para encontrar la ruta más corta.
Tareas:
* Definir algoritmo de Backtraking para la zona de validación(Tarea asignada a Gabriel).
* Asignar la ruta mas corta para cada estudiante(Tarea asignada a Jonathan).

### Yo como administrador quiero que en cada oleada el 10% de los estudiantes escogidos deben de usar el algoritmo Pathfinding A* para encontrar la ruta más corta.
Tareas:
* Seleccionar individuos para el algoritmo A*(Tarea asignada a Gabriel).
* Definir el algoritmo A*(Tarea asignada a Jonathan).
* Asignar la ruta mas corta para cada estudiante seleccionado(Tarea asignada a Jonathan).

### Yo como usuario quiero que el juego termine cuando un estudiante llegue a la zona de aprobación.
Tareas
* Finalizar el juego cuando un estudiante cruce la zona de validación llegando a la zona de aprobación(Tarea asignada a Jonathan).

### Yo como usuario quiero que el juego se ejecute n oleadas y muestre la cantidad de estudiantes aprobaron.
Tareas:
* Finalizar el juego por las oleadas seleccionadas por el usuario(Tarea asignada a Gabriel).
* Visualizar cantidad de estudiantes aprobaron(Tarea asignada a Jonathan).

### Yo como administrador quiero que para todo estudiante que llegue a la zona de aprobación tuvo que haber sido evaluado por un porcentaje de los cursos en la zona de validación.
Tareas:
* Calcular cantidad de cursos mínima que tuvo que pasar el estudiante que llega a la zona de validación, sea considerado como aprobado(Tarea asignada a Jonathan).
* Verificar cada estudiante, cumpla con este requisito(Tarea asignada a Jonathan).

### Yo como usuario quiero un panel donde se vean la estadísticas como generaciones, estudiantes reprobados, fitness de cada estudiante, nivel de curso y la probabilidad y cantidad de mutaciones e inversiones.
Tareas:
* Crear panel para estadísticas(Tarea asignada a Jonathan).
* Calcular estadística de la generación(Tarea asignada a Gabriel).
* Calcular estadística de estudiantes reprobados(Tarea asignada a Gabriel).
* Calcular estadística del fitness de cada estudiante(Tarea asignada a Gabriel).
* Calcular estadística del nivel de cada curso(Tarea asignada a Jonathan).
* Calcular estadística de probabilidad de mutaciones y la cantidad que existen(Tarea asignada a Jonathan).
* Calcular estadística de probabilidad de inversiones y la cantidad que existen(Tarea asignada a Jonathan).








