## BB‑Zero — Descripción del Proyecto

BB‑Zero es un motor estilo AlphaZero para damas españolas, que utiliza PUCT, Monte Carlo Tree Search (MCTS), ruido Dirichlet, temperatura y autoentrenamiento puro (*self‑play*) sin heurísticas. El primer prototipo completo del programa se terminó el 16 de enero de 2026 y, tras meses de optimización, el motor ya está finalizado y entrando en la fase de entrenamiento a gran escala.

Escrito originalmente al 100 % en Python, BB‑Zero ha evolucionado hacia una **arquitectura híbrida en Python + bitboards en C++**, aumentando drásticamente su velocidad y manteniendo la compatibilidad tanto con Linux como con Windows. En su núcleo utiliza una **estructura personalizada de árbol persistente (`tt3`)** que separa las estadísticas ligeras de búsqueda de los estados pesados del tablero y recicla la memoria en lugar de desperdiciarla. Esto ahorra una enorme cantidad de **RAM y CPU**, permitiendo que una laptop *gamer* estándar ejecute cientos de *workers* en paralelo, cada uno construyendo su propio árbol persistente de manera simultánea. Para ser completamente honesto, cuando vi por primera vez lo poca RAM y CPU que consumía, por un momento pensé que había inventado algo totalmente nuevo que superaba al árbol de Leela Zero. Al investigar más a fondo, me di cuenta de que, aunque mi implementación es propia, había llegado de forma independiente a algo muy parecido a una técnica clásica de organización en memoria de los años 70 llamada **Structure of Arrays (SoA)**, que logra un nivel muy similar de eficiencia en memoria. BB‑Zero incluye tres modos integrados: Modo de Juego, Modo de Creación de Datasets y Modo de Entrenamiento.

Mi objetivo a largo plazo es claro: **desafiar y eventualmente derrotar a Profound**, uno de los motores más fuertes de damas españolas documentado en la página **Programas de Damas Clásicas de Herson P. Guier**:  
https://damasclasicas.blogspot.com/

Se estima que el proyecto estará terminado alrededor de **enero de 2027**.

---

## Estado Actual

Durante 2026, continué refinando y depurando toda la canalización de entrenamiento de BB‑Zero. Un avance decisivo fue identificar y corregir un error incompleto de inversión de signos durante las transformaciones del tablero según la perspectiva del jugador, el cual había estancado el aprendizaje anteriormente.

El 1 de noviembre de 2026 también completé una actualización importante en la representación de políticas de BB‑Zero. La salida de la red fue ampliada a un espacio unificado de **1024 acciones de política** con enmascaramiento estricto de movimientos legales en la inferencia, el MCTS y el entrenamiento, eliminando código heredado de versiones anteriores del motor.

En noviembre, BB‑Zero realizó una prueba preliminar de apenas **25,000 partidas de self‑play** durante casi dos días —con varias interrupciones y sin limpiar partidas con errores iniciales—. Aun bajo esas condiciones imperfectas, la red pequeña ya alcanzó un **nivel medio (justo debajo de avanzado)**, logrando superar ligeramente a *Matilde 1.18b* en partidas de evaluación.

Gracias a la velocidad y al bajo consumo de RAM y CPU del nuevo núcleo de bitboards en C++ y de la **arquitectura de búsqueda `tt3`**, el motor escala ahora de 4–8 *workers* hasta **512–1,024 *workers* simultáneos** en una RTX 4060 (16 GB de RAM), manteniendo el consumo de memoria bajo y estable. Debido a esta enorme aceleración, lo que antes requería meses ahora puede completarse en **un par de semanas**.

### Plan de Entrenamiento (Comienza el Domingo 13 de Diciembre de 2026)

El entrenamiento ininterrumpido a gran escala comienza **el domingo 13 de diciembre de 2026 (tarde/noche)** y correrá sin detenerse durante **1 semana** (hasta el **20 de diciembre de 2026**), utilizando una **ventana deslizante de 200,000 partidas** (eliminando automáticamente las partidas más antiguas conforme se acumulan nuevas) y ejecutando **512 *workers* concurrentes las 24 horas del día** para mantener una estabilidad térmica óptima:

1. **Experimento 1 — Red Pequeña (~7 MB, *La Marioneta*):** Concluyó con **500,000 partidas de self‑play**. Además, agregué aperturas de 2 movimientos y ajuste de ruido a las partidas de *self‑play* para darle más fuerza. Hoy lo mediré en un enfrentamiento a 2 movimientos contra un motor más fuerte que *Matilde*; si le gana, lo pondré una semana más hasta **1 millón de partidas**, y una vez que logre ganarle ya lo mediré contra **Raptor**. Si no, pasaré al Experimento 2.
2. **Experimento 2 — Red Grande (~30 MB, *La MarionetaG*):** Preentrenada con una base de datos de partidas clásicas de damas españolas jugadas entre los mejores motores y grandes maestros —convertida mediante mi herramienta personalizada **`txt2npz`** (adaptada a partir de *verifikator*)—, seguida de autojuego continuo.

### Evaluación y Sparring

Al concluir esta semana de entrenamiento continuo, BB‑Zero volverá a ser puesto a prueba frente a su nuevo sparring, **Raptor SIMP** (https://github.com/Coconut3600/Raptor-NNUE), para medir su progreso real. Si Raptor aplasta a BB‑Zero, le daré **una semana adicional de entrenamiento** para llevarlo a un nivel superior, preparándolo para enfrentarse a todos los programas de Damas Españolas y ver si logra derrotar a **Profound**.

---

## Video de la GUI

Aquí puedes ver una demostración corta de la interfaz gráfica de BB‑Zero.  
(Nota: la red neuronal mostrada aquí aún no ha sido entrenada correctamente.)

https://www.youtube.com/watch?v=9LgB3CJ3WV4

---

## Plan de Publicación

Una vez completado el entrenamiento, se liberará el código fuente de la **GUI de BB‑Zero** y del **motor de bitboards en C++** para que cualquier persona pueda compilarlo y jugarlo, incluyendo ya la red neuronal pequeña entrenada (*La_Marioneta*, ~7 MB).

---

## Agradecimientos

Agradecimientos especiales a **Herson P. Guier**, mi consultor y experto en reglas, cuyo profundo conocimiento de las damas españolas ha sido esencial para este proyecto.

**Autor:** Alberto Cervantes  
**Palabras clave:** damas españolas, Spanish checkers, damas clásicas, motor de damas, AlphaZero, IA, Monte Carlo, reinforcement learning, PUCT, redes neuronales.

---

## Vista Previa de la GUI

A continuación se muestra una captura de pantalla de la GUI actual.
(Nota: la red neuronal mostrada aquí aún no ha sido entrenada correctamente.)

### Modo de Juego

![Modo de Juego](images/gameplay_es.png)
