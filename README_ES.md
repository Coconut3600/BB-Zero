## BB-Zero — Descripción del Proyecto

BB-Zero es un motor estilo AlphaZero para damas españolas, basado en PUCT, Monte Carlo Tree Search (MCTS), ruido Dirichlet, ajuste de temperatura y autoentrenamiento puro (*self-play*) sin heurísticas humanas.

Escrito originalmente en Python, BB-Zero evolucionó hacia una **arquitectura híbrida en Python + bitboards en C++** compatible con Linux y Windows. En su núcleo utiliza una estructura personalizada de árbol persistente (`tt3`) que separa las estadísticas ligeras de búsqueda de los estados del tablero y recicla la memoria, de forma similar al diseño **Structure of Arrays (SoA)**. Gracias a su bajísimo consumo de RAM y CPU, una sola laptop *gamer* (RTX 4060, 16 GB de RAM) puede ejecutar **512–1,024 *workers* simultáneos** las 24 horas del día, reduciendo meses de entrenamiento a semanas.

Mi objetivo es claro: **desafiar y eventualmente derrotar a Profound** —considerado el "Stockfish" de las damas españolas—, documentado en la página **Programas de Damas Clásicas de Herson P. Guier**:  
https://damasclasicas.blogspot.com/

---

## Progreso Actual y Hoja de Ruta

La arquitectura utiliza un espacio unificado de **1024 acciones de política** con enmascaramiento estricto de movimientos legales, aperturas de 2 movimientos para dar variedad al entrenamiento y una **ventana deslizante de 200,000 partidas**.

### Logros hasta ahora (Experimento 1 — Red Pequeña, ~7 MB, *La Marioneta*)
* **50,000 partidas de *self-play*:** Logró derrotar a *Matilde* en partidas de evaluación.
* **480,000 partidas de *self-play*:** Subió de Elo de forma sólida y dio mucha mejor pelea frente a un motor más avanzado que *Matilde*. Aún no se ha enfrentado a **Raptor**.

### Próximos Pasos
1. **Experimento 1 — Rumbo al 1,000,000 de partidas (Inicia el 28 de diciembre de 2026):**  
   El entrenamiento se reanuda el **28 de diciembre de 2026** durante una semana adicional de *self-play* ininterrumpido para alcanzar **1,000,000 de partidas**. Al terminar, se medirá de nuevo para ver si ya está listo para enfrentar a **Raptor** (https://github.com/Coconut3600/Raptor-NNUE), y en un futuro desafiar a **Profound**.
2. **Experimento 2 — Red Grande (~30 MB, *La MarionetaG*):**  
   Ya cuenta con un preentrenamiento basado en una base de datos de partidas clásicas de damas españolas jugadas por grandes maestros y motores fuertes, y está lista para entrar en *self-play* al concluir el Experimento 1.

---

## Plan de Publicación

Una vez terminados los experimentos de entrenamiento, planeo liberar el **cerebro entrenado** junto con un **programa listo para ejecutarse**, para que cualquiera pueda correrlo y jugar contra BB-Zero fácilmente.

---

## Video de la GUI

Aquí puedes ver una demostración corta de la interfaz gráfica de BB-Zero *(Nota: la red neuronal que aparece en este video anterior aún no estaba entrenada correctamente)*:

https://www.youtube.com/watch?v=9LgB3CJ3WV4

---

## Vista Previa de la GUI

A continuación se muestra una captura de pantalla de la GUI *(Nota: tomada con una versión inicial sin entrenar)*:

### Modo de Juego
![Modo de Juego](images/gameplay_es.png)

---

## Agradecimientos

Agradecimientos especiales a **Herson P. Guier**, mi consultor y experto en reglas, cuyo profundo conocimiento de las damas españolas ha sido esencial para este proyecto.

**Autor:** Alberto Cervantes  
**Palabras clave:** damas españolas, Spanish checkers, damas clásicas, motor de damas, AlphaZero, IA, Monte Carlo, reinforcement learning, PUCT, redes neuronales.
