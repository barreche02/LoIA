# LoIA

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Estado](https://img.shields.io/badge/Estado-En_desarrollo-F2B705?style=flat-square)

Un mini-MOBA 2D en el que dos inteligencias artificiales aprenden a jugar desde cero, sin que nadie les diga cómo. Es también un experimento: **si las entrenas por separado, ¿acaban jugando igual?**

**[Ver la página del proyecto](https://barreche02.github.io/LoIA/)**, con el diseño completo y los resultados.

![Plano de la arena, con un nexo en cada extremo, cuatro obstáculos y dos héroes](docs/img/arena.png)

## El juego

Es un 1 contra 1 al estilo de League of Legends. Cada equipo tiene un héroe y un nexo, y gana quien destruye el nexo rival antes de 3 minutos.

| Héroe | Estilo | Vida | Alcance | Habilidades |
|---|---|---|---|---|
| Guerrero | Cuerpo a cuerpo y aguante | 150 | 1,5 | Golpe, Embestida, Escudo |
| Arquero | Distancia y movilidad | 90 | 7 | Disparo, Salto atrás, Flecha lenta |
| Mago | Área y control | 110 | 5 | Bola de fuego, Ralentizar, Explosión en área |

De momento se puede jugar con el Arquero. El Guerrero y el Mago están diseñados y llegarán en la fase 4.

## Cómo aprende la IA

Al principio actúa al azar. Después de cada tanda de partidas, el algoritmo PPO ajusta su red neuronal para repetir lo que le dio premio y evitar lo que le dio castigo.

![Unity envía observaciones y premios a Python, y Python devuelve acciones](docs/img/bucle.png)

- **Qué ve:** 54 números por decisión, como su posición, la vida de cada uno o los proyectiles cercanos.
- **Qué hace:** moverse, atacar, usar habilidades y decidir si va a por el héroe o a por el nexo.
- **Qué la premia:** sobre todo, ganar. El resto son pistas pequeñas y con tope, para que cualquier victoria valga más que cualquier derrota.

## Primeros resultados

En la fase 1, la IA aprende a encontrar el nexo rival y destruirlo. El modelo A lo consiguió en 2,2 millones de pasos, 22 minutos en un portátil. La gráfica muestra cuánto dura cada partida: cuanto menos, mejor.

![La duración media de la partida baja de 180 a 83 segundos durante el entrenamiento](docs/img/fase1.png)

El modelo B entrenó igual, pero con otra semilla aleatoria, y ya juega algo distinto: sus partidas duran 94 segundos, frente a los 83 de A.

## Estado

- [x] Juego base: arena, nexos, Arquero y partidas completas
- [x] Agente, recompensas, métricas y bot de reglas fijas
- [x] **Fase 1:** aprender a destruir un nexo sin defensa
- [ ] **Fase 2:** pelear contra el bot
- [ ] **Fase 3:** jugar contra sí mismas y, a veces, contra la otra
- [ ] **Fase 4:** los tres héroes
- [ ] Comparar los estilos de A y B con varias semillas

## Tecnología

| Parte | Con qué |
|---|---|
| Juego | Unity 6.4 y C#, con unas 9.600 líneas |
| Entrenamiento | Unity ML-Agents, Python y PyTorch |
| Seguimiento | TensorBoard y un CSV con los datos de cada partida |
| Pruebas | 225 tests automáticos con Unity Test Framework |

Este repositorio contiene la página del proyecto. El código todavía no está publicado.

## Autor

Roberto Fernández Sánchez, estudiante de Desarrollo de Aplicaciones Multiplataforma en Málaga. [GitHub](https://github.com/barreche02) · [LinkedIn](https://www.linkedin.com/in/roberto-fern%C3%A1ndez-s%C3%A1nchez)
