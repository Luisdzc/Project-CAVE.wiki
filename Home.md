# Bitacora de seguimiento del proyecto Cave

## Primera semana
* Se define un enfoque inicial para la elaboración del componente de visualización.
  * Se considera el uso de OpenGL para la elaboración de la cueva debido a su alta flexibilidad, aun así, la complejidad percibida a la hora de crear interfaces entre algunos periféricos y la librería hizo replantear el uso de otros medios de visualización.
  * Se considera así el uso de un motor gráfico, el cual ofrece la alternativa de un entorno de visualización y facilidades para la construcción de interfaces tales como controles y captura de movimiento.
  * Se tienen en cuenta Unity y el Unreal Engine como candidatos potenciales para entornos de visualización.
  * Se definen interfaces potenciales, se tienen en cuenta controles de consolas, mandos Kinect y Data Gloves.

## Segunda semana
* Se inicia la investigación sobre qué tipo de aplicación se desea realizar.
  * Un observatorio astronómico virtual.
  * Un ambiente de manipulación de imágenes médicas.
  * Un videojuego inmersivo que haga uso de técnicas con realidad aumentada.
* Se escoge realizar un ambiente de manipulación de imágenes tridimensionales haciendo uso de gestos capturados con Data Gloves y posiblemente usando un Kinect para lograr una mayor cantidad de combinaciones de gestos.

## Tercera semana
* Se hace una investigación sobre que motor gráfico es más propicio para construir interfaces con periféricos.
  * Unity tiene soporte de librería con los Data Gloves y los mandos de consolas.
  * Unreal tiene soporte directo con múltiples mandos de consolas, y posee una implementación propia de un VRPN para la implementación de interfaces para una gran cantidad de periféricos.
  * Se decide que Unreal tendrá prioridad debido a que se utiliza C++ para la construcción de nuevos componentes.

## Cuarta semana
* Se inicia la fase de exploración para entender cómo funcionan los Data Gloves.
  * Se instalan las librerías las cuales permiten que el sistema operativo Ubuntu detecte las entradas que proporcionan los guantes.
  * Se obtiene una noción más clara sobre el funcionamiento de los sensores de los Data Gloves, métodos y constantes útiles a la hora de implementar funcionalidades.
  * Se construye un demo basado en los ejemplos proveidos por 5DT para observar las capacidades de los Data Gloves.
  * Las instrucciones se deben correr como super usuario.

## Quinta semana
* Se inicia la fase de exploración para determinar el mejor método para construir las interfaces con el guante.
  * Una investigación previa determino que para el Unreal Engine se podía hacer uso de un VRPN, sin embargo, se tomó en consideración que este método requería demasiados componentes extras y que el Unreal Engine tiene soporte para la construcción de extensiones, haciendo el uso del VRPN fuera cuestionable.
  * Para Unity, se encontró un wrapper que se encarga de acceder al API proveído por el fabricante del guante, en algunos sitios web se aclaraba que este wrapper solo funcionaba si se tenía la versión “Pro” de Unity, pero finalmente esto resulto no teniendo validez para las nuevas versiones de Unity.

## Sexta semana
* Se inicia la construcción de un escenario de prueba usando el Unreal Engine.
  * A la hora de construir escenarios, Unreal Engine presenta herramientas para la construcción de objetos geométricos, manejo de terrenos, manejo de luces, manejo de ambientes, entre otros.
  * Presenta una interfaz intuitiva, además, es compatible con el mando de Xbox One sin necesidad de más configuraciones.
  * Posee una herramienta para configurar el mapeo de acciones entre teclas de mandos y teclados.

## Séptima semana
* Se inicia la construcción de un escenario de prueba usando Unity.
  * A la hora de construir escenarios, Unity presenta herramientas para la construcción de objetos geométricos, manejo de terrenos, manejo de luces, manejo de ambientes, entre otros.
  * Presenta una interfaz intuitiva, además, es compatible con el mando de Xbox One sin necesidad de más configuraciones.
  * Posee una herramienta para configurar el mapeo de acciones entre teclas de mandos y teclados.
  * Se investiga cómo realizar transformaciones de objetos en tiempo de ejecución.

## Octava semana
* Se presentan los componentes de la cueva sin ensamblaje.
* Se sigue trabajando sobre los dos motores gráficos, ambos poseen capacidades muy similares, pero la comunidad de Unity tiene un mayor soporte sobre el uso de código, Unreal se centra más en el uso del sistema blueprint.
  * Este sistema permite la generación de código sin necesidad de tener conocimientos en programación.

## Novena semana
* Se inicia la construcción de las interfaces para el uso de controles de Xbox One
  * Se realizan pruebas dentro del Unreal Engine, la complejidad para crear nuevo código es mayor que la complejidad percibida sobre Unity.
  * El mando de Xbox One tiene soporte out-of- the-box tanto para Unity como para Unreal.

## Decima semana
* Se empieza a investigar métodos para incluir estereoscopia dentro de los motores gráficos.
  * Unreal Engine necesita tener dos cámaras para emular estereoscopia, usando la opción -emulatestereo al ejecutar el escenario.
  * Unity tiene modo estereoscópico nativo y plugins que mejoran el modo estereoscópico.

## Decimoprimera semana
* Se inicia el desarrollo para la inclusión del guante en los motores gráficos
  * Se escoge Unity para la inclusión del guante, la complejidad percibida para hacer código en Unreal se tiene en cuenta para tomar esta decisión.

## Decimosegunda Semana
* Se evalúa la posibilidad de incluir el Kinect dentro del ambiente CAVE.
  * Se debe ofrecer un escenario de alto contaste lumínico para que la detección del Kinect sea lo más efectiva posible.
  * Debido al retraso de la entrega de la cueva, se evalúa un curso más sencillo de acción, haciendo uso de los guantes y los mandos de Xbox One.

## Decimocuarta semana
* Se realiza el demo de la cueva.
  * Debido al uso de una tarjeta Nvidia Quadro, hay problemas de compatibilidad con Unreal.
  * Se intenta instalar una Nvidia 980 Ti, pero esta requiere un componente adicional para emular estereoscopia.
* Se revisan detalles del desarrollo en Unity.
  * ¿Qué modelos se presentarán?
* Se descarta el uso del ambiente CAVE, se presentará las interacciones propuestas haciendo uso de un computador de escritorio sin usar estereoscopia.
* Se avanza en un demo haciendo uso del Unreal Engine utilizando el mando de Xbox One

## Decimosexta semana
* Se pulen detalles de uso de modelos y de interacción en ambos demos.
  * El demo en Unreal no hace uso de Blueprints.
  * Se hace entrega de los demos y de esta bitácora.