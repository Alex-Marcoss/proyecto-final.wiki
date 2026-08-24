#Juego de supervivencia y recoleccion de recursos
## 1. introduccion
## 1.1	Objetivo	
## 1.2	Alcance	
## 2. Descripción de la propuesta	
## 2.1 Tácticas de trabajo	
## 2.2 Gráficos o bocetos ilustrativos	
## 2.3 Otros aspectos a tener en cuenta	
## 3 Aportes	


### **introduccion**
Se propone desarrollar un videojuego 2D del género supervivencia, exploración y recolección de recursos. El jugador comenzará la partida en una isla desconocida y deberá sobrevivir la mayor cantidad de días posible mientras explora el entorno, consigue materiales, fabrica herramientas y construye estructuras que le permitan avanzar.
Antes de comenzar la partida, el jugador podrá elegir entre distintos personajes inspirados en los integrantes del grupo, cada uno con características propias que influirán en la forma de jugar. A medida que avance, deberá tomar decisiones constantes sobre cómo administrar sus recursos, enfrentarse a enemigos y prepararse para los distintos desafíos que presentará el entorno.

### **Objetivo**
El objetivo principal del proyecto es diseñar y desarrollar un videojuego 2D aplicando los conceptos aprendidos en Programación Orientada a Objetos. Para ello se implementarán distintos sistemas que funcionarán de manera integrada, como el inventario, la recolección de recursos, la fabricación de herramientas, el combate, la construcción de estructuras y la supervivencia del personaje.
El desarrollo se realizará utilizando **Java** como lenguaje de programación y el framework **LibGDX** para la creación del videojuego.

### **Alcance**
**Versión mínima:** un personaje jugable que pueda explorar una isla dividida en tres zonas, desplazarse e interactuar con el entorno mediante un sistema de colisiones, recolectar recursos, administrar su vida, hambre y energía, utilizar un inventario y una barra rápida, fabricar herramientas y estructuras básicas, combatir contra al menos un tipo de enemigo y completar un ciclo de día y noche. El objetivo final será encontrar un templo, derrotar a un jefe, obtener una gema y utilizarla para activar un mecanismo que permita escapar de la isla. El juego contará además con condiciones de victoria y derrota.
**Ampliaciones:** selección de personajes, múltiples enemigos y jefes, varios templos y gemas, agricultura, sistema de habilidades, sed, sistemas climáticos avanzados, mayor variedad de recursos, herramientas y estructuras, y contenido adicional podrán incorporarse posteriormente dependiendo del tiempo disponible.

### **Descripción de la propuesta**
El desarrollo del videojuego se realizará de forma modular, separando cada una de las mecánicas en clases independientes para facilitar la organización del código y futuras mejoras. Se utilizará Java junto con el framework LibGDX para implementar la lógica del juego, las colisiones, el movimiento, las animaciones y la interfaz gráfica.
Durante el desarrollo será necesario investigar el funcionamiento de distintas herramientas de LibGDX, especialmente aquellas relacionadas con el manejo de mapas, sprites, animaciones, audio y detección de colisiones. También se utilizarán recursos gráficos y sonoros gratuitos o de libre uso para agilizar el desarrollo del proyecto.
Además, se realizarán pruebas periódicas durante el desarrollo para corregir errores, ajustar el balance del juego y asegurar que todas las mecánicas funcionen correctamente antes de incorporar nuevas características.

El videojuego contará con las siguientes características:

**Selección de personajes:** Antes de comenzar la partida, el jugador podrá elegir entre varios personajes, cada uno con diferentes atributos, como velocidad, cantidad de vida y daño de ataque.
**Mapa:** El mundo estará dividido en tres biomas principales: un desierto, donde el calor afectará al personaje; una zona de frío extremo, donde será necesario protegerse de la hipotermia; y un bioma templado, que no tendrá efectos climáticos negativos. Algunas zonas solo podrán explorarse con el equipamiento adecuado.
**Supervivencia:** El jugador deberá controlar cuatro necesidades básicas: hambre, sed, temperatura corporal y cansancio que será necesario para realizar acciones como correr o utilizar un desplazamiento rápido (dash).
**Ciclo de día y noche:** El juego tendrá un sistema de día y noche que modificará el comportamiento de los enemigos y las condiciones del entorno, haciendo que algunas situaciones sean más peligrosas durante la noche.
**Recolección de recursos y agricultura:** Será posible obtener distintos materiales como madera, piedra, hierro, oro, hojas, cuero, plumas y alimentos. También habrá un sistema de cultivo que permitirá sembrar y cosechar vegetales como una alternativa para conseguir comida.
**Fabricación y procesamiento:** El jugador podrá construir estaciones de trabajo, como mesas de crafteo, fogatas y hornos. Los hornos necesitarán distintos tipos de combustible para poder funcionar.
**Habilidades y progresión:** A medida que avance en la partida, el jugador obtendrá puntos que podrá utilizar para mejorar distintas habilidades, como aumentar la resistencia, la energía, el daño de ataque o la durabilidad de las herramientas.
**Objetivo final:** En el mapa habrá tres templos antiguos distribuidos entre los distintos biomas. Cada uno estará protegido por un jefe con habilidades propias. Al derrotarlos, el jugador obtendrá una gema especial. Cuando reúna las tres gemas y reconstruya el Templo del Rayo utilizando distintos materiales, podrá activar una señal que llamará a un helicóptero de rescate, completando así el juego.

## **Tácticas de trabajo**
El proyecto se desarrollará por etapas, comenzando por las mecánicas principales y luego agregando funciones más complejas.
El orden de desarrollo será el siguiente:
-Diseño general del juego y planificación de clases.
-Creación del mapa y movimiento del jugador.
-Implementación del sistema de recolección de recursos.
-Desarrollo del inventario y sistema de fabricación de objetos.
-Programación de los enemigos y del sistema de combate.
-Implementación del ciclo de día y noche.
-Desarrollo de la construcción de estructuras.
-Incorporación de habilidades, jefes finales y objetivo del juego.
-Pruebas, corrección de errores y mejoras generales.
Durante todo el desarrollo se realizarán pruebas para detectar posibles errores y mejorar la experiencia de juego.

## **Gráficos o Bocetos Ilustrativos**
En esta etapa se presentarán algunos bocetos simples del mapa y de la distribución de los biomas para representar la idea general del proyecto.
También se incluirán ejemplos de la apariencia de los recursos principales, herramientas, estructuras y personajes, con el objetivo de mostrar el estilo gráfico que tendrá el videojuego.
Como referencia visual, el proyecto tomará inspiración en videojuegos de supervivencia en 2D, adaptando las mecánicas a una propuesta propia.

## **Otros aspectos a tener en cuenta**
Se buscará que el videojuego mantenga una dificultad progresiva, permitiendo que el jugador aprenda las mecánicas básicas durante los primeros días de supervivencia y enfrentando desafíos cada vez mayores a medida que avance.
También se intentará mantener un buen rendimiento del juego para que pueda ejecutarse correctamente en computadoras con recursos limitados.
En caso de que el tiempo de desarrollo no sea suficiente para implementar todas las funcionalidades previstas, se dará prioridad a las mecánicas principales del juego, como la supervivencia, el sistema de recursos, el crafteo, el combate y el objetivo final de escapar de la isla.

## **Aportes**
Este proyecto busca combinar distintas mecánicas de supervivencia dentro de un mismo videojuego, integrando exploración, administración de recursos, combate, construcción y progresión del personaje.
A diferencia de otros juegos de supervivencia más simples, se propone incorporar un sistema de biomas con efectos diferentes sobre el jugador, un ciclo de día y noche que modifica el comportamiento de los enemigos, un árbol de habilidades para mejorar al personaje y un objetivo final que le dé un cierre a la partida, evitando que el juego se base únicamente en sobrevivir el mayor tiempo posible.
Desde el punto de vista de la programación, el desarrollo permitirá aplicar los conceptos de Programación Orientada a Objetos mediante la creación de clases independientes que interactúan entre sí, favoreciendo un código organizado, reutilizable y fácil de mantener.
Además, el proyecto representará un desafío importante por la cantidad de sistemas que deberán funcionar de manera conjunta, poniendo en práctica los conocimientos adquiridos durante la materia y permitiendo desarrollar nuevas habilidades relacionadas con la programación de videojuegos.


