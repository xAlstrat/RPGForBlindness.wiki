### Transiciones de escenas

Para realizar transiciones suaves de escenas de debe utilizar el script _**SceneFadeInOut**_ en conjunto con _**SceneLoader**_.

Como _SceneLoader_ se encarga de cargar las escenas, también se encarga de administrar las transiciones. Como _SceneLoader_ es persistente entre escenas (según lo diga _Persistent Scenes_), todos los cambios de escenas poseerán transiciones hasta que el _SceneLoader_ sea destruido. Si se destruye, entonces hay que asegurarse de que la nueva escena cree un nuevo _SceneLoader_ para administrar las transiciones en el nuevo scope de escenas.

### Modo de uso:

Basta con crear un gameObject que contenga ambos scripts y un _**GUITexture**_ con el color negro. _Ver HallState_.

Nota: TODAS las escenas deben poseer una _**FadeCamera**_ situada en la carpeta _**Prefab/**_