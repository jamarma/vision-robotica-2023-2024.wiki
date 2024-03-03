![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/portada.png)

## Índice

[1. Introducción](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#1-introducci%C3%B3n)

[2. Metodología y objetivos](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#2-metodolog%C3%ADa-y-objetivos)

[3. Detección de la línea](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#3-detecci%C3%B3n-de-la-l%C3%ADnea)

[4. Detección de rectas y curvas](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#4-detecci%C3%B3n-de-rectas-y-curvas)

[5. Estimación del error](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#5-estimaci%C3%B3n-del-error)

* [5.1. Nuevo enfoque](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#51-nuevo-enfoque)

[6. Resultados](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#6-resultados)

* [6.1. Versión 1](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#61-versi%C3%B3n-1)

* [6.2. Versión 2](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#62-versi%C3%B3n-2)

* [6.3. Versión 3](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#63-versi%C3%B3n-3)

    * [6.3.1. Situación sin línea](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#631-situaci%C3%B3n-sin-l%C3%ADnea)

    * [6.3.2. Circuito Nürburgring](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#632-circuito-n%C3%BCrburgring)

    * [6.3.3. Circuito Montmelo](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#633-circuito-montmelo)

    * [6.3.4. Circuito Monteral](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#634-circuito-monteral)

## 1. Introducción

El objetivo de la práctica es programar un Fórmula 1 (F1) sigue líneas a partir de información visual captada por una cámara embarcada.

## 2. Metodología y objetivos

Para resolver el problema me he propuesto programar **4 controladores PID** que manejen la velocidad del F1:
* Un controlador que maneje velocidad lineal en rectas.
* Un controlador que maneje velocidad angular en rectas.
* Un controlador que maneje velocidad lineal en curvas.
* Un controlador que maneje velocidad angular en curvas.

![image](https://github.com/jamarma/vision-robotica-2023-2024/assets/60138801/a6acd415-0e02-4fea-867d-43e665059e74)

El **error de los controladores** vendrá dado por la desviación horizontal del F1 respecto a la línea. Para ello se deberá realizar una **detección de la línea.**

Además, para usar unos controladores u otros dependiendo de si estamos en recta o en curva, se deberá **detectar** en cada frame si el F1 se encuentra circulando en **recta o en curva.**

## 3. Detección de la línea

Para detectar la línea se ha realizado un **umbralizado** siguiendo los siguientes pasos:
* Convertir el frame a **HSV** para ser más robustos frente a cambios de iluminación.
* **Filtrar el color rojo** del frame para obtener una máscara binaria de la línea.
* **Eliminar ruido** de la máscara con una operación morfológica de _erosión+dilatación_.
* Buscar el **contorno de mayor área**. Será el contorno que delinee a la línea roja.

A continuación se muestra la línea detectada con el contorno dibujado en verde.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/line_detection.png)

## 4. Detección de rectas y curvas

Para saber si el F1 se encuentra circulando en recta o en curva, se ha diseñado una técnica basada en el _convex hull_ de la línea.

En una **línea recta**, el área del contorno es similar al área del _convex hull_.

En las siguientes imágenes el contorno de la línea está dibujado en verde y el contorno del _convex hull_ en azul, se puede ver que ambos están superpuestos. El algoritmo es capaz de acertar tanto si el coche está encima de la línea como si no está.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/line_straight.png)

En una **línea curva**, el área del contorno es diferente al área del _convex hull_.

En las siguientes imágenes el contorno de la línea está dibujado en verde y el contorno del _convex hull_ en azul, se puede ver que existe diferencia entre ambos contornos. El algoritmo es capaz de acertar tanto si el coche está encima de la línea como si no está.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/line_curve.png)

## 5. Estimación del error

El **error que corrigen** los controladores viene dado por la **diferencia** entre una posición **_x objetivo_** **_(target_x)_** y la posición **_x de la línea_** **_(line_x)_** en la imagen capturada por la cámara del F1.

En mi caso, he decidido que la posición **_line_x_** sea el punto más alejado de la línea detectada. Gracias a esto el F1 tendrá comportamientos menos nerviosos porque el controlador tomará decisiones con la mayor antelación posible. Si elegimos un punto de la línea más cercano, el F1 deberá realizar cambios muy bruscos, sobre todo en las curvas.

En la siguiente imagen se puede ver el punto pintado de azul que se usa como la posición **_line_x_**.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/line_top_point.png)

La posición **_target_x_** la he obtenido mediante un proceso de calibración. He colocado al coche justo en el centro de la línea y he calculado el valor de **_target_x_** que hace que la diferencia entre **_target_x_** y **_line_x_** sea 0.

En la siguiente imagen se puede observar el error calculado dependiendo de la posición del coche en la pista. Si está justo en el medio de la línea el error es 0. La flecha rosa indica la cantidad de error en píxeles desde **_target_x_** a **_line_x_**.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/error.png)

Sin embargo, siguiendo esta técnica he tenido problemas en las curvas. La posición **_target_x_** no me servía como referencia, la posición **_line_x_** esta muy desviada hacia el lado de la curva y, por lo tanto, cuando el coche estaba encima de la línea el error no era 0. La siguiente imagen muestra un ejemplo.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/error-curve-top-point.png)

Para resolverlo intenté usar un **_target_x_** exclusivo en las curvas, pero no podía estimar ninguno con precisión. Dependiendo de la posición del coche en la curva (entrando en la curva, a mitad de la curva o saliendo de la curva) **_line_x_** tenía una desviación diferente y, por lo tanto, esta no era una solución viable.

### 5.1. Nuevo enfoque

He decidido cambiar la posición **_line_x_** por otra que, cuando está el coche encima de la línea, el error sea mínimo independientemente de la zona del circuito.

La nueva posición **_line_x_** será el centroide de una Region of Interest (ROI) superior del contorno extraído de la línea, dibujado en azul en la siguientes imágenes.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/error-line-roi.png)

Exactamente esa ROI y su centroide, han sido el punto que minimizaba el error respecto a **_target_x_** en cualquier lugar del circuito, ya sea en recta o curva (hacia la derecha y hacia la izquierda) , tal como se puede observar en las imágenes anteriores.

## 6. Resultados

Aquí se muestran los resultados finales de cada una de las versiones programadas.

### 6.1. Versión 1

> **Tiempo de simulación (1 vuelta):** 46 segundos.

> **Velocidad máxima:** 10 m/s

Se han usado únicamente 2 controladores: un PD para la velocidad angular y un P para la velocidad lineal. No se tiene en cuenta si el coche está en recta o en curva.  
Se ha usado la técnica descrita en la [Sección 5.1](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#51-nuevo-enfoque) para estimar el error de los controladores.

[![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/banner-video-v1.png)](https://www.youtube.com/watch?v=uSGhV0QNEcs)

### 6.2. Versión 2

> **Velocidad máxima en recta:** 20 m/s  
> **Velocidad máxima en curva:** 15 m/s

Se tiene en cuenta si el coche está en recta o curva usando la técnica descrita en la [Sección 4](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#4-detecci%C3%B3n-de-rectas-y-curvas).

Se ha programado un controlador PD para la velocidad angular en las rectas y otro controlador PD para la velocidad angular en las curvas.

Para la velocidad lineal en curvas y rectas, en vez de usar un controlador P o PD se ha usado la función matemática `max_velocity / (1 + abs(angular_velocity))` que depende de la velocidad angular del coche (_angular_velocity_) y una velocidad máxima deseada (_max_velocity_). De esta manera no hace falta ajustar nuevos controladores y además he conseguido una respuesta más suave.

El problema de esta versión es que el coche se suele pasar de largo cada vez que va a entrar a una curva porque viene muy rápido de las rectas y empieza de golpe en funcionamiento el controlador de las curvas. También sale bastante inestable de las curvas cada vez que tiene que coger una nueva recta porque empieza de golpe en funcionamiento el controlador para las rectas.

[![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/banner-video-v1.png)](https://youtu.be/qClztwfs-7g)

### 6.3. Versión 3

> **Tiempo de simulación (1 vuelta):** 39 segundos.

> **Velocidad máxima en recta:** 20 m/s  
> **Velocidad máxima en curva:** 15 m/s

El control de velocidad angular y lineal es el mismo que en la [Versión 2](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P1:-Follow-Line#62-versi%C3%B3n-2).

Se han solucionado los problemas que había al entrar y salir de las curvas. Para ello se ha añadido una fase de desaceleración justo antes de entrar a una curva y una fase de aceleración justo después de salir de una curva. Gracias a esto se ha conseguido un control mucho más robusto y suave del coche. También se usa la fase de aceleración cuando el coche arranca desde parado, así la salida es mucho más estable.

Esto se ha programado usando una máquina de estados con los estados: STOP, ACCELERATION, DECELERATION, CURVE y STRAIGHT.
El estado STOP hace referencia a cuando el coche está parado, el estado ACCELERATION incrementa 0.5 la velocidad lineal en cada iteración hasta la velocidad máxima deseada y hace uso de los controladores para rectas, el estado DECELERATION decrementa 1.2 la velocidad lineal en cada iteración hasta la velocidad mínima deseada y hace uso de los controladores para curvas, el estado STRAIGHT hace uso de los controladores para rectas y el estado CURVE hace uso de los controladores para curvas.

Además, me di cuenta de que a veces fallaba el detector de curvas y rectas. Por ejemplo, para 10 frames consecutivos me podía encontrar las siguientes detecciones: _straight_, _straight_, _straight_, _straight_, _straight_, _straight_, _curve_, _straight_, _straight_, _straight_. La detección de curva en esa situación claramente es errónea. Por culpa de esto muchas veces se me desestabilizaba el coche y no fue sencillo dar con el fallo y la solución. Finalmente, lo que hice fue guardarme la detección de los últimos 5 frames en una cola y utilizar, como detección válida del frame actual, el valor más repetido en la cola. De esta manera consigo ignorar las detecciones erróneas.

El texto verde de la zona inferior izquierda del frame indica el estado en el que se encuentra el código.

[![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/banner-video-v1.png)](https://youtu.be/tiwsdsEJHk0)

#### 6.3.1. Situación sin línea

He añadido un estado más a la máquina de estados para que en caso de no tener una línea a la vista se ponga a girar hasta que tenga la línea en el campo de visión y que el error sea el mínimo posible.

En el siguiente ejemplo el coche se encuentra encima de la línea, pero está girado para que no la vea.

[![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/banner-video-v1.png)](https://youtu.be/N_tCu7GMj10)

En este otro ejemplo se demuestra que el coche también es capaz de encontrar la línea y volver a ella de manera estable aunque no esté encima de ella. Gracias al estado de aceleración consigue retomar la línea sin apenas oscilaciones.

[![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/banner-video-v1.png)](https://youtu.be/VdQ4E1zjQgk)

#### 6.3.2. Circuito Nürburgring

[![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/banner-video-v1.png)](https://youtu.be/efF-QzatI-0)

#### 6.3.3. Circuito Montmelo

[![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/banner-video-v1.png)](https://youtu.be/dtGC1ILfiDY)

#### 6.3.4. Circuito Monteral

Es un mapa muy grande y no me funcionaba en mi ordenador, iba a tirones el simulador.