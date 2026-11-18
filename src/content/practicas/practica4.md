---
title: "Práctica 4: navegación global con un taxi"
description: "Cálculo de una ruta por las calles y seguimiento hasta el destino."
date: 2026-11-18
draft: false
---

En esta práctica el objetivo es conseguir que un taxi llegue por sí solo a un punto seleccionado en el mapa. Para ello, primero calcula un camino por las calles y después lo sigue hasta alcanzar el destino.

El enunciado está disponible en la [práctica de navegación global de Robotics Academy](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/global_navigation/).

## Cómo he planteado la solución

El programa utiliza el mapa para distinguir las calles de los obstáculos. A partir del destino, va calculando cuánto cuesta llegar desde cada zona, hasta obtener un recorrido desde la posición del taxi.

Para trabajar con el mapa, lo trato como una cuadrícula: las casillas blancas corresponden a las calles y las negras a las zonas por las que no se puede pasar. También convierto la posición del coche y la del destino a esa cuadrícula, para poder relacionar lo que ocurre en el simulador con el camino calculado.

Además de la distancia, he tenido en cuenta la cercanía a los obstáculos. Pasar cerca de ellos tiene un coste mayor, de forma que el camino tiende a separarse de las paredes. También se evita atravesar las esquinas en diagonal.

La búsqueda se va extendiendo desde el destino hacia las casillas vecinas, como una onda. En cada paso se guarda por dónde conviene continuar para llegar al objetivo. Después, basta con seguir esas indicaciones desde la casilla del taxi para reconstruir la ruta y dibujarla sobre el mapa.

Una vez calculada la ruta, el taxi sigue puntos situados un poco por delante de su posición. Esto le permite anticipar los giros sin tener que dirigirse a cada casilla por separado. Cuando necesita corregir mucho la dirección, reduce la velocidad; cuando está bien orientado, avanza más rápido.

En mi solución, ese punto de referencia está hasta cinco casillas por delante. El coche va comprobando su posición y orientación para corregir el giro durante el recorrido. Al quedar a menos de dos metros del destino, se considera que ha llegado y se detiene. También se para si no encuentra un camino o sale de la zona transitable del mapa.

## Resultado y conclusiones

En el vídeo se puede ver el recorrido calculado sobre el mapa y cómo el taxi lo sigue hasta llegar al destino, donde se detiene.

<figure>
  <video controls preload="metadata" playsinline aria-label="Recorrido del taxi hasta el destino en la práctica 4 de navegación global">
    <source src="/robotica_movil/media/practica4/p4.mp4" type="video/mp4" />
    Tu navegador no permite reproducir este vídeo. Puedes abrirlo mediante el enlace situado debajo.
  </video>
  <figcaption>Ruta calculada sobre el mapa y recorrido del taxi hasta el destino.</figcaption>
</figure>

[Abrir el vídeo de la práctica 4](/robotica_movil/media/practica4/p4.mp4).

