![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P3/portada.png)

## 1. Introducción

El objetivo de la práctica es programar un algoritmo de autolocalización visual basado en balizas que estime la posición de una cámara en tiempo real respecto a una baliza Aruco.

## 2. Metodología y objetivos

Para resolver el problema se seguirán los siguientes pasos:

* Enviar los frames de la cámara del móvil al ordenador en tiempo real.
* Calibrar la cámara.
* Detectar el marcador Aruco.
* Calcular la posición y orientación de la cámara respecto del marcador.
* Representar en 3D la posición y orientación de la cámara respecto del marcador.

## 3. Enviar los frames de la cámara del móvil al ordenador en tiempo real.

Se ha usado la aplicación móvil [DroidCam](https://www.dev47apps.com/) para enviar los frames de la cámara a través de una conexión WIFI, y se leen en el ordenador conectándose con `cv2.VideoCapture()` a la IP determinada por DroidCam.

## 4. Calibrar la cámara

Como plantilla de calibración se ha utilizado un tablero de ajedrez 9x6 y se han tomado 14 imágenes desde diferentes ángulos con una resolución de 640x480 píxeles, que es el tamaño de los frames enviados por DroidCam.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P3/calibration-images.png)

Se ha desarrollado un script de Python para calibrar la cámara usando las funciones proporcionadas por OpenCV que sigue los siguientes pasos:

1. Generar un array de puntos 3D del tablero para un sistema de referencia conocido en la escena. Estos puntos serán las esquinas.

2. Detectar los puntos 2D en cada una de las imágenes que se corresponden con los puntos 3D generados en el paso anterior, para ello usamos `cv2.findChessboardCorners`.

3. Opcionalmente refinamos las detecciones del paso anterior usando `cv2.cornerSubPix`.

4. Usamos `cv2.calibrateCamera()` para estimar los parámetros de calibración. Esta función resolverá un sistema de ecuaciones dados los puntos 3D en la escena y sus correspondientes puntos 2D en la imagen.

Para asegurarnos de que se están detectando correctamente los puntos 2D de las esquinas del tablero podemos usar `cv2.drawChessboardCorners()`.

![](https://github.com/jamarma/vision-robotica-2023-2024/blob/main/wiki/P3/calibration-images-points.png)

Y para comprobar que la calibración ha resultado exitosa vigilamos el valor resultante de Root Mean Square error (`rms`), que es el error entre los puntos proporcionados por el usuario y los proyectados con la cámara calibrada. En mi caso obtenemos un valor de `0.26`, que es bastante bueno.

Finalmente, la calibración nos da como resultado los parámetros intrínsecos de la cámara, los coeficientes de distorsión de lente y los parámetros extrínsecos de la cámara para cada una de las imágenes. En nuestro caso nos guardaremos los parámetros intrínsecos que contienen la _distancia focal_ en píxeles y el _punto principal_ en píxeles, y los coeficientes de distorsión de lente. Los parámetros extrínsecos no nos servirán para nada porque contienen la matriz de rotación y el vector de traslación de la cámara respecto al mundo en cada frame, y para frames nuevos esos parámetros van a variar.

```
Matriz de intrínsecos:
[[457.92473572   0.         324.70145344]
 [  0.         458.32458625 237.07828866]
 [  0.           0.           1.        ]]

Coeficientes de distorsión:
[[ 2.71357738e-01 -2.07556302e+00 -1.52848928e-03  8.12399338e-04 4.69694632e+00]]
```

## 5. Detectar el marcador Aruco
