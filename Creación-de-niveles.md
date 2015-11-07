### Creación de niveles

Para crear un nuevo nivel se utiliza la clase _**LevelData**_, en donde están todos los niveles _hardcodeados_.

Un nuevo nivel debe ser añadido en la función _**getLevel**_ de la clase _**LevelData**_.

### 1. Tablero

Un tablero contiene:
* Posición inicial: Posición donde comienza el jugador
* Información del tablero (Entidades): Murallas, tesoros, trampas, monsters, etc.
* Orientaciones: Dirección donde mira cada entidad.

Un tablero es representado por una lista de strings que señalan cuales son las entidades del cuarto. El alto del cuarto se define por la cantidad de strings en la lista, y el ancho por la cantidad de caracteres en cada string.

Todos los strings deben poseer la misma cantidad de caracteres, pero el tamaño del cuarto puede ser cualquiera.

### 2. Entidades

Cada entidad posee un carácter asociado:
* Murallas: #
* Pasillos: ' ' (Espacio en blanco)
* Monstruos: M
* Puerta: D
* Tesoro: T
* Trampa: X
* Cuarto geométrico: G

También hay una lista de entidades señales, que son celdas transitables que emiten sonidos al pasar sobre ellas:
* Separación de caminos: Índica que el camino por el cual va el jugador tiene más de una opción a seguir. Caracter - (guión).
* Condicional Left: Señala que ir a la izquierda en la escena de pasillos es el camino correcto. Caracter 'l'.
* Condicional Right: Lo mismo. Caracter 'r';
* Condicional Up: Lo mismo. Caracter 'u'.
* Condicional Down: Lo mismo. Caracter 'd'.

La posición de partida del jugador necesariamente debe ser un pasillo sin ninguna entidad.

### 3. Orientación de entidades

Las entidades deben estar mirando en cierta dirección, para hacer el juego más atractivo visualmente. Por ello cada una de las entidades, exceptuando murallas y pasillos, debe tener una orientación, que corresponde la dirección hacia donde debe mirar.

Esta orientación se define por la clase _**Orientation**_. Además, para que funcione correctamente, todos los prefabs utilizados en las entidades deben estar mirando hacia el Norte, por lo que se les debe asignar una rotación inicial a los prefabs para que miren hacia esta dirección.

### Modo de uso:

Para definir el nivel 1:

    case 1:
			levelData.hallData = new string[]{
				"       #D##",
				" ##### # ##",
				" #####  - D",
				" ##########",
				" ## M  ####",
				" ## ## ##X#",
				" ##T## ## #",
				" #####-   #",
				" ##### ####",
				"   -   ####",
				"### #######",
				"### #######",
				"### #######"
			};
			levelData.startPosition = new Vector2(3, 12);
			/*Orientations*/
			levelData.addOrientation(8, 0, Orientation.SOUTH);
			levelData.addOrientation(9, 5, Orientation.SOUTH);
			levelData.addOrientation(3, 6, Orientation.NORTH);
			levelData.addOrientation(10, 2, Orientation.WEST);
			levelData.addOrientation(4, 4, Orientation.EAST);
			break;