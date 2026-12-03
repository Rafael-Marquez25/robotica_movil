---
title: "Práctica 5: mapeado con láser"
description: "Exploración autónoma de un almacén y construcción de un mapa de ocupación con el láser."
date: 2026-12-03
draft: false
---

En esta práctica el objetivo es que un robot recorra un almacén por sí solo y vaya dibujando un mapa de lo que encuentra. Para ello, utiliza las distancias del láser y su posición y orientación en el simulador.

El enunciado está disponible en la [práctica de mapeado con láser de Robotics Academy](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/laser_mapping).

## Cómo he planteado la solución

El mapa es una cuadrícula que empieza en gris, con todas las casillas por explorar. Para colocar cada rayo en ella, primero corrijo el desfase de 90 grados de los ángulos que entrega HAL. Después utilizo la posición y la orientación del robot para calcular dónde termina el rayo y convierto ese punto en una casilla del mapa.

Las casillas por las que pasa el rayo reciben evidencia de espacio libre. Si el rayo detecta un obstáculo, su última casilla recibe evidencia de ocupación. Esos valores se acumulan con las sucesivas observaciones y se muestran como zonas más claras u oscuras. En un mismo escaneo cada casilla se actualiza una sola vez, dando prioridad a los impactos. El mapa se actualiza cuando llega un escaneo nuevo y el robot se ha desplazado más de 10 centímetros o ha girado más de 10 grados desde la última actualización.

Para recorrer el almacén, el robot intenta avanzar por filas. Al acercarse a un obstáculo frontal, comprueba si puede girar y desplazarse para empezar la siguiente pasada. El espacio necesario para avanzar se mide dentro de la franja que ocupará el robot. Así puede seguir recto junto a una estantería siempre que el frente esté despejado.

## Cómo evito que el robot se atasque

Cuando quedan 65 centímetros libres o menos por delante, el robot da por terminada la fila. Primero comprueba si puede girar 90 grados hacia el lado previsto y desplazarse hasta un metro antes de girar de nuevo para volver en sentido contrario. Si el primer lado está cerrado, prueba el otro. Para girar tiene en cuenta lo que hay a su alrededor, porque las esquinas del chasis necesitan espacio durante la maniobra.

Si no cabe el cambio de fila o el robot vuelve varias veces al mismo punto, compara posibles rumbos en pasos de 10 grados. Para elegir tiene en cuenta cuánto espacio hay en cada dirección, cuánto tendría que girar y cuántas veces ha pasado por las zonas hacia las que se dirigiría. En un pasillo sin sitio para girar, puede retroceder si tiene espacio detrás hasta llegar a un punto más ancho.

También compruebo si el robot se mueve de verdad. Si durante tres segundos le ordeno avanzar o girar y apenas cambia su posición o su orientación, el programa prueba otra maniobra. Si no encuentra una salida libre, se queda quieto y vuelve a comprobar el láser. También se detiene si deja de recibir lecturas válidas y se pone en marcha cuando vuelve a tener datos y encuentra espacio.

## Resultado y conclusiones

En el vídeo se ve cómo el mapa se amplía al recorrer los pasillos. Al principio aparece solo el tramo cercano al robot. A medida que cambia de zona, se van distinguiendo el contorno del almacén y las estanterías. Las partes ocultas detrás de una estantería se van descubriendo cuando el robot pasa por el otro lado y el láser puede verlas desde allí.

<figure>
  <video controls preload="metadata" playsinline aria-label="Exploración del almacén y construcción del mapa con láser en la práctica 5">
    <source src="/robotica_movil/media/practica5/p5.mp4" type="video/mp4" />
    Tu navegador no permite reproducir este vídeo. Puedes abrirlo mediante el enlace situado debajo.
  </video>
  <figcaption>Recorrido por el almacén y evolución del mapa de ocupación.</figcaption>
</figure>

[Abrir el vídeo de la práctica 5](/robotica_movil/media/practica5/p5.mp4).
