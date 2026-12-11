# El Puente: registro de partidas

Aquí se guardan las partidas y los puntos de cada jugador de **El Puente**, el juego de Android en el que el Marinero pelea contra Brutorro en un puente para rescatar a la Dama.

Este repositorio **no tiene el código del juego**, solo el registro. Lo escribe la propia app al terminar cada partida y cuando se sale de ella a mitad de una.

- **[CLASIFICACION.md](CLASIFICACION.md)**: ranking de todos los jugadores por su mejor puntuación.
- **`jugadores/<nombre>.md`**: resumen de cada jugador (partidas jugadas, terminadas, victorias, mejor puntuación, nivel en el que retomar) y la lista de sus últimas partidas.
- **`jugadores/<nombre>.json`**: los mismos datos en formato JSON, que es lo que lee la app para recuperar el progreso si cambias de móvil.

## Dificultades

Al empezar una partida nueva se elige la dificultad, y queda anotada en cada partida.

- **Normal**: Brutorro va del nivel 1 al 10.
- **Difícil**: Brutorro va del nivel 11 al 20. Con nieve el Marinero resbala el doble de veces y el resbalón lo deja aturdido el doble de tiempo. La bruja sale el doble de veces, pero también el botón de patada y las espinacas, y el Marinero Coloso pega el doble de fuerte.
- **Pesadilla**: Brutorro va del nivel 21 al 30 y todo se multiplica por tres.

## Puntuación

| Acción | Puntos |
|---|---|
| Cada golpe que das en un asalto (o con espinacas) | +10 |
| Cada golpe que te da Brutorro en un asalto | −10 |
| Ganar un asalto | +100 |
| Perder un asalto | −100 |
| Tirar a Brutorro al agua | +1000 |
| Caerte al agua | −1000 |
| Comer espinacas (las del centro o las que te lanza la Dama) | +200 |
| Convertirte en Marinero Coloso (3 latas) | +1500 |
| Súper golpe con las espinacas de la Dama | +500 |
| Puñetazo remolino que alcanza | +300 |
| Combo de patada y gancho | +500 |
| Esquivar un hechizo | +200 |
| Quedarte hechizado | −300 |
| Esquivar el remolino de Brutorro | +200 |
| Que te pille el remolino de Brutorro | −150 |
| Coger una espinaca roja de la Bruja Blanca | +300 |
| Ganar una vida tirando a Brutorro por tu lado | +1000 |
| Un rayo te carga y das el golpe eléctrico | +300 |
| Un rayo carga a Brutorro y te da el golpe eléctrico | −300 |
| El Bebé le tira un ladrillo a Brutorro | +100 |
| Brutorro te pilla al huir | −50 |
| Brutorro tira tus espinacas al mar | −100 |
| Pasar de nivel | +2000 |
| Ganar el nivel 10 | +10000 |

La puntuación de una partida nunca baja de 0.

## Estados de una partida

- **Victoria**: ganaste los 10 niveles.
- **Game over**: perdiste las 3 vidas. Se puede **retomar**.
- **En curso**: saliste de la app a mitad de partida. Se puede retomar.
- **Sin terminar**: la dejaste a medias y empezaste otra nueva (esa ya no se puede retomar).

Al **retomar** se sigue la misma partida tal como estaba: nivel, puntos, vidas (3 si venía de un game over), latas de espinacas, Marinero Coloso, espinaca roja, hora del día y el tiempo que hacía (lluvia, nieve, nubes, tormenta). Cuando termina, se vuelve a anotar como una sola partida marcada «retomada».

Las partidas de prueba (código secreto) no se registran.
