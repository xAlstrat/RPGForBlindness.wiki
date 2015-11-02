### Menú inicial y menú de carga

Debido a que estos menús no necesitan persistencia de _**GameObjects**_, no utilizan _**SceneLoader**_ y realizan transiciones normales desde una escena a otra.

Dichas transiciones están definidas en el script _**MenuEvents.cs**_. Este script modela cada uno de los eventos que deben ser ejecutados por cada una de las opciones de los menús disponibles.

_**MenuEvents.cs**_ es el lugar el común donde se une la funcionalidad de los menús. Por tanto, en caso de querer añadir una opción extra en algún menú, o una nueva escena que utilice la funcionalidad de uno de los menús anteriores, es recomendable utilizar esta clase. Un prefab de este script se encuentra en _**Prefab/MenuEvents.cs**_ en caso de requerir su uso en una nueva escena.

También puede utilizarse este script para definir los sonidos que deben emitir los eventos con cada interacción con el usuario.