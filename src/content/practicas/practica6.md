---
title: "Práctica 6: localización Monte Carlo con láser"
description: "Estimación de la posición y la orientación del robot en un mapa conocido mediante un filtro de partículas."
date: 2026-12-22
draft: false
---

En esta práctica el objetivo es averiguar dónde está el robot y hacia dónde apunta mientras se mueve. El mapa ya está disponible y el programa combina la odometría, que da una medida aproximada del movimiento, con las distancias que toma el láser.

El enunciado está disponible en la [práctica de localización Monte Carlo con láser de Robotics Academy](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/montecarlo_laser_loc/).

## Cómo he planteado la solución

Empiezo repartiendo 3000 partículas al azar por las zonas libres del mapa. Cada una representa una posible posición y orientación del robot. Cuando la odometría indica un avance de más de 5 centímetros o un giro de más de 5 grados desde la última actualización, aplico ese movimiento a todas las partículas. Añado un poco de ruido a cada una para tener en cuenta que la medida puede desviarse.

Para comprobar qué hipótesis encajan mejor, proyecto 45 lecturas del láser desde la posición y la orientación de cada partícula. También tengo en cuenta que el sensor está algo adelantado respecto al centro del robot. Si los extremos de los rayos caen cerca de las paredes del mapa, la partícula recibe más peso. Calculo de antemano la distancia de cada píxel a la pared más cercana para poder consultarla al evaluar cada hipótesis.

Estimo la posición y la orientación a partir de las partículas que quedan a menos de 30 centímetros de la de mayor peso. Después vuelvo a formar la nube dando más posibilidades de repetirse a las partículas con más peso. En cada actualización añado 600 partículas al azar por el mapa. Así el filtro puede volver a considerar otras zonas si la estimación se concentra en un lugar equivocado.

## Cómo se mueve el robot

El robot avanza mientras tiene despejada la franja que ocupa. Cuando el láser detecta un obstáculo a menos de 35 centímetros por delante dentro de esa franja, se detiene y gira sobre sí mismo durante un tiempo aleatorio de uno a tres segundos. Los cambios de posición y orientación le permiten observar las paredes desde distintos ángulos.

## Resultado y conclusiones

En el vídeo se ve cómo la nube se concentra en distintas zonas durante el recorrido. La marca azul indica la posición estimada y permite compararla con la del simulador. Hay momentos en los que las marcas se acercan y otros en los que quedan separadas. Ver la nube junto a la estimación ayuda a distinguir cuándo las lecturas encajan con una zona concreta y cuándo siguen apareciendo hipótesis en otras partes del mapa.

<figure>
  <video controls preload="metadata" playsinline aria-label="Localización del robot y evolución de las partículas en la práctica 6">
    <source src="/robotica_movil/media/practica6/p6.mp4" type="video/mp4" />
    Tu navegador no permite reproducir este vídeo. Puedes abrirlo mediante el enlace situado debajo.
  </video>
  <figcaption>Evolución de la nube de partículas y de la posición estimada durante el recorrido.</figcaption>
</figure>

[Abrir el vídeo de la práctica 6](/robotica_movil/media/practica6/p6.mp4).
