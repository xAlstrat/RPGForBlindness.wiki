### Sistema de colisiones y sonidos de choque en pasillos

### 1. Collisiones

Cada vez que el jugador colisiona con una entidad del pasillo, un trigger debe cambiar el estado del juego, resetéando la partida, pasando al siguiente nivel, entrando al modo de batalle, etc.

Cada entidad por defecto tiene su propio trigger, definido dentro de la entidad del objeto, de las cuales hay 5:

Entidades disponibles:
* MonsterEntity
* DoorEntity
* GeometricEntity
* TrapEntity
* TreasureEntity

El tablero al iniciarse, crea automáticamente una entidad para cada objeto del juego, excluyendo murallas y pasillos comunes.

_**CollisionManager**_ se encarga de activar los triggers de cada entidad cuando el jugador colisiona con uno de ellos. Además se encarga de eliminar dichas entidades del Room.

Al chocar con cualquier entidad, esta emite un sonido para identificarla, y además cambia el estado según indice su trigger.

Los triggers de cada entidad se definen en la función _handleCollision()_ de la entidad. EJ: _TrapEntity.handleCollision()_ que se activa cuando un jugador toca una trampa.

#### Modo de uso:

Como la vida de las entidades es manejada por el CollisionManager, solo debemos especificar el cambio específico que realizará una entidad.

En este ejemplo, al chocar con un monstruo, este trasladará al jugador a otra escena:

    public class MonsterEntity : RoomEntity
    {
	public override void handleCollision(){
		SceneLoader loader = SceneLoader.GetInstance();
		loader.load("BattleState");
	}
    }

### 2. Sonidos de colisión

Al chocar con una entidad (o con una muralla), se puede emitir un sonido. Los sonidos están ya especificados para cada entidad del _Room_.

En la carpeta **resources/** hay una serie de clips de sonido con el prefijo **crash**, cada uno de estos sonidos es el que será emitido al chocar con la entidad señalada en el sufijo.