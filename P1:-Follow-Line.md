![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/portada.png)

## Introducción

El objetivo de la práctica es programar un Fórmula 1 (F1) sigue líneas a partir de información visual captada por una cámara embarcada.

## Metodología y objetivos

Para resolver el problema me he propuesto programar **4 controladores PID** que manejen la velocidad del F1:
* Un controlador PD que maneje velocidad lineal en rectas.
* Un controlador PD que maneje velocidad angular en rectas.
* Un controlador PD que maneje velocidad lineal en curvas.
* Un controlador PD que maneje velocidad angular en curvas.

El **error de los controladores** vendrá dado por la desviación horizontal del F1 respecto a la línea. Para ello se deberá realizar una **detección de la línea.**

Además, para usar unos controladores u otros dependiendo de si estamos en recta o en curva, se deberá **detectar** en cada frame si el F1 se encuentra circulando en **recta o en curva.**

## Detección de la línea

Para detectar la línea se ha realizado un **umbralizado** siguiendo los siguientes pasos:
* Convertir el frame a **HSV** para ser más robustos frente a cambios de iluminación.
* **Filtrar el color rojo** del frame para obtener una máscara binaria de la línea.
* **Eliminar ruido** de la máscara con una operación morfológica de _erosión+dilatación_.
* Buscar el **contorno de mayor área**. Será el contorno que delinee a la línea roja.

A continuación se muestra la línea detectada con el contorno dibujado en verde.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/line_detection.png)

## Detección de rectas y curvas

Para saber si el F1 se encuentra circulando en recta o en curva, se ha diseñado una técnica basada en el _convex hull_ de la línea.

En una **línea recta**, el área del contorno es similar al área del _convex hull_.

En las siguientes imágenes el contorno de la línea está dibujado en verde y el contorno del _convex hull_ en azul, se puede ver que ambos están superpuestos. El algoritmo es capaz de acertar tanto si el coche está encima de la línea como si no está.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/line_straight.png)

En una **línea curva**, el área del contorno es diferente al área del _convex hull_.

En las siguientes imágenes el contorno de la línea está dibujado en verde y el contorno del _convex hull_ en azul, se puede ver que existe diferencia entre ambos contornos. El algoritmo es capaz de acertar tanto si el coche está encima de la línea como si no está.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/line_curve.png)

## Estimación del error

El **error que corrigen** los controladores viene dado por la **diferencia** entre una posición **_x objetivo_** **_(target_x)_** y la posición **_x de la línea_** **_(line_x)_** en la imagen capturada por la cámara del F1.

En mi caso, he decidido que la posición **_line_x_** sea el punto más alejado de la línea detectada. Gracias a esto el F1 tendrá comportamientos menos nerviosos porque el controlador tomará decisiones con la mayor antelación posible. Si elegimos un punto de la línea más cercano, el F1 deberá realizar cambios muy bruscos, sobre todo en las curvas.

En la siguiente imagen se puede ver el punto pintado de azul que se usa como la posición **_line_x_**.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/line_top_point.png)

La posición **_target_x_** la he obtenido mediante un proceso de calibración. He colocado al coche justo en el centro de la línea y he calculado el valor de **_target_x_** que hace que la diferencia entre **_target_x_** y **_line_x_** sea 0.

En la siguiente imagen se puede observar el error calculado dependiendo de la posición del coche en la pista. Si está justo en el medio de la línea el error es 0. La flecha rosa indica la cantidad de error en píxeles desde **_target_x_** a **_line_x_**.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P1/error.png)
