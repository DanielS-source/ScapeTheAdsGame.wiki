Este repositorio corresponde al código de los elementos jugables del proyecto ScapeTheAds. Está basado en Unity y esta es su documentación:

# Arquitectura:

![unityArchiteecture drawio](https://github.com/DanielS-source/ScapeTheAdsGame/assets/71868889/aeb3aac4-2eb5-4cff-9eb5-972cec1bd8f1)


Hay dos elementos que son gestionados como singletons e incluidos en la sección DontDestroyOnLoad de Unity: "BombTimer" (gestor del tiempo de cuenta atrás) y "GameHandler" (código que administra la siguiente escena a cargar en el modo infinito; carga los niveles singulares en el modo de selección  de nivel; y que se comunica con la app para recibir la orden de qué modo/nivel cargar y mandar las puntuaciones de vuelta a la aplicacion).

Las demás escenas consisten en los distintos niveles, nombradas como "GameN", donde N es el número que tienen asociado a la pantalla de selección de niveles. Cuando la escena de un nivel se carga, este nivel se mantiene hasta que sucede una de dos cosas: o bien el nivel es superado y su script llama a la función Win(score) de la isntancia de GameHandler, o bien el tiempo se agota y el jugador pierde. Es GameHandler el elemento que decide qué hacer tanto cuando se supera un nivel, como cuando se acaba el tiempo, en función del modo de juego que haya sido seleccionado.