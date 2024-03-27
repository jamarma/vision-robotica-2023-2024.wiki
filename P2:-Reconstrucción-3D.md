![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P2/portada.png)

## Índice

[1. Introducción](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#1-introducci%C3%B3n)

[2. Metodología y objetivos](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#2-metodolog%C3%ADa-y-objetivos)

[3. Búsqueda de puntos de interés](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#3-b%C3%BAsqueda-de-puntos-de-inter%C3%A9s)

[4. Obtención de la línea epipolar](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#4-obtenci%C3%B3n-de-la-l%C3%ADnea-epipolar)

[5. Búsqueda de los puntos homólogos](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#5-b%C3%BAsqueda-de-los-puntos-hom%C3%B3logos)

[6. Rayo de retroproyección del punto homólogo](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#6-rayo-de-retroproyecci%C3%B3n-del-punto-hom%C3%B3logo)

[7. Intersección de los dos rayos de retroproyección](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#7-intersecci%C3%B3n-de-los-dos-rayos-de-retroproyecci%C3%B3n)

[8. Resultado](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#8-resultado)

## 1. Introducción

El objetivo de la práctica es reconstruir una escena en 3D a partir de un par estéreo de cámaras.

## 2. Metodología y objetivos

Para resolver el problema se seguirán los siguientes pasos:

* Buscar puntos de interés
* Calcular el rayo de retroproyección para cada punto de interés de la imagen izquierda y proyectarlo en la cámara derecha para obtener la _línea epipolar_.
* Buscar los puntos homólogos de los puntos de interés de la imagen izquierda en la imagen derecha . Los homólogos se encontrarán en la _franja epipolar_.
* Calcular el rayo de retroproyección de cada punto homólogo y obtener el punto de intersección con el rayo de retroproyección de su punto parejo en la imagen izquierda.
* El punto de intersección será el punto 3D en la escena correspondiente al punto de interés en la imagen.

## 3. Búsqueda de puntos de interés

Se han usado los bordes como puntos de interés de la escena. Para ello se ha utilizado el algoritmo de detección de bordes Canny de OpenCV.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P2/canny.png)

## 4. Obtención de la línea epipolar

La línea epipolar hace referencia a la proyección (en la imagen derecha) del rayo de retroproyección de un píxel de la imagen izquierda.

Partimos de las coordenadas 2D de un píxel en la imagen izquierda. En primer lugar convertimos este punto 2D a coordenadas del sistema de referencia de la cámara. Después lo retroproyectamos para obtener un punto 3D del rayo de retroproyección en coordenadas de la escena. Con este punto 3D y el foco de la cámara podemos obtener la ecuación del rayo de retroproyección.

```
nuevo_punto = punto1 + (punto2 - punto1) * t
```

`punto1` y `punto2` son conocidos y variando el parámetro `t` podemos obtener cualquier otro nuevo punto del rayo de retroproyección.

Siguiendo esa ecuación, obtenemos un nuevo punto del rayo y proyectamos los dos que conocemos en la cámara derecha. Esto nos da como resultado dos puntos 2D en el sistema de referencia de la cámara, que posteriormente transformamos a coordenadas de la imagen. Finalmente, con estos dos puntos podemos construir la ecuación de la recta de la línea epipolar. He añadido 2 píxeles por arriba y 2 píxeles por debajo.

```
m = (y2 - y1) / (x2 - x1)
b = y1 - m * x1

y = mx + b
```

A continuación muestro un ejemplo donde en la imagen izquierda se pinta en verde un punto de interés y en la imagen derecha se pinta en verde la línea epipolar obtenida a partir del punto de interés.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P2/epipolar_line.png)

## 5. Búsqueda de los puntos homólogos

El punto homólogo en la imagen derecha del punto de interés de la imagen izquierda, se encontrará en la _línea epipolar_. Sin embargo, eso sólo sucedería si las cámaras están calibradas con error 0, cosa que es muy poco probable. Entonces diremos que el punto homólogo se encontrará en la _fraja epipolar_, que no es más que añadir un margen por arriba y por abajo a la _línea epipolar_.

Para buscar el punto en la _franja epipolar_ he creado un parche de 10x10 píxeles del punto de la imagen izquierda, que compararé con todos los posibles parches de 10x10 píxeles de cada uno de los puntos de la franja epipolar en la imagen derecha.

La métrica que he elegido para comparar los parches es la correlación de los canales H y S. Para ello uso los parches en formato HSV y normalizados entre 0 y 1.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P2/correlation.png)

El proceso de búsqueda de puntos homólogos ya está bastante optimizado en cuanto a tiempo de cómputo al usar la hipótesis de que los puntos se encuentran en la _franja epipolar_. Sin embargo, se puede optimizar aún más si usamos la restricción atentiva, que consiste en buscar en los píxeles próximos a lo que podría ser el punto de interés en la _franja epipolar_. En nuestro caso no perseguimos una ejecución rápida del algoritmo, por lo tanto no es necesario.

A continuación muestro un ejemplo del punto homólogo encontrado para un punto de interés.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P2/homologous_point.png)

## 6. Rayo de retroproyección del punto homólogo

Una vez que hemos encontrado el punto homólogo en la imagen derecha, calcularemos su rayo de retroproyección. Es seguir los mismos pasos que hicimos en la [Sección 4](https://github.com/jamarma/vision-robotica-2023-2024/wiki/P2:-Reconstrucci%C3%B3n-3D#4-obtenci%C3%B3n-de-la-l%C3%ADnea-epipolar). Pasamos el punto 2D de la imagen a coordenadas de la cámara y lo retroproyectamos, lo que nos da como resultado un punto 3D del rayo de retroproyección en coordenadas de la escena. Con este punto y el foco de la cámara ya podemos construir la ecuación del rayo.

## 7. Intersección de los dos rayos de retroproyección

Llegados a este punto, tenemos dos rayos de retroproyección: uno para el punto de interés de la imagen izquierda y otro para su homólogo de la imagen derecha. Calculando la intersección de los dos rayos, obtendremos las coordenadas 3D en el sistema de coordenadas de la escena del punto de interés.

Debido a que las cámaras no están calibradas a la perfección, los rayos podrían no cruzarse en un punto exacto. Por lo tanto, se calcula la línea más corta que une los dos rayos, siendo el punto medio de esta línea la intersección. Para calcular esta línea se ha seguido la explicación de [Paul Bourke](https://paulbourke.net/geometry/pointlineplane/).

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P2/3d_lines_intersect.png)

Se ha establecido un umbral de longitud de esa línea para descartar puntos erróneos.

## 8. Resultado

Reconstrucción 3D con todos los puntos de interés.

[![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P2/banner-video.png)](https://www.youtube.com/watch?v=KryFY6JO7jY)