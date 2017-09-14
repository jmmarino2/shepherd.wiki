La estructura de un electrificador la podríamos resumir en los siguientes bloques:
* Alimentación.
* Circuito de carga y almacenamiento de energía.
* Temporización.
* Circuito de disparo.
* Transformador de salida.

De estos bloques, y de las diferentes necesidades, surgirán diferentes diseños:
* En función del tipo de alimentación tendremos que adaptarnos a ella. Si nos vamos a alimentar a 240VAC nos puede servir perfectamente para realizar la carga, sin tener que realizar ninguna adaptación. Si nos vamos a alimentar a 12VDC tendremos que disponer de un circuito que permita realizar la carga a una tensión suficiente para poder acumular toda la energía que se necesita para el disparo. Y todo ello dependiendo de cuánta energía queremos acumular para el disparo, claro está. Además si necesitamos circuitería de control, tendremos adecuar los 240VAC para obtener un suministro de energía en DC, o podemos utilizar los 12VDC en caso de que sea ésta nuestra alimentación.
* El circuito de carga y almacenamiento también está ligado al tipo de alimentación que vayamos a utilizar. Podremos tener un simple rectificador, o a lo sumo un doblador de tensión, si nos alimentamos a 240VAC. Pero si nos alimentamos de una fuente de DC (normalmente de baja tensión, como una batería de coche) habrá que añadir circuitería para poder realizar la carga hasta las altas tensiones que se necesitan para el disparo.
* La temporización puede ser todo lo sofisticada que queramos. Puede tratarse de una simple red RC, o podemos realizarla con algún integrado que nos permita unos tiempos más precisos. El uso de circuitos más elaborados nos permitirá realizar disparos en ráfaga, en lugar de un único disparo con una cadencia fija que es lo que nos permitiría una red RC.
* El transformador o bobina de salida es común a todos los diseños, y dependerá de la tensión de salida que queramos alcanzar, así como de la tensión y cantidad de energía que hemos almacenado para el disparo.

En muchos de los casos, los bloques arriba mencionados se unen, simplifican, o desaparecen. Por ejemplo, el circuito de alimentación en un electrificador a 240VAC podría desaparecer, ya que cargaríamos directamente de la red. De igual forma, el circuito de temporización y el de disparo serían el mismo si usásemos una red RC con DIAC para disparar un tiristor o un triac, ya que la misma red RC que establece la cadencia de disparo es la misma que almacena la energía para disparar el conjunto DIAC/Tiristor.

Sobra decir que además de los bloques básicos, se pueden añadir otras funciones al electrificador, como detección de fugas en la cerca, aviso de fallo (detector de ausencia de descargas), etc...
