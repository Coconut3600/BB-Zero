## BB-Zero — Project Overview

BB-Zero is an AlphaZero-style engine for Spanish checkers (*damas españolas*), built on PUCT, Monte Carlo Tree Search, Dirichlet noise, temperature scaling, and pure self-play reinforcement learning with no human heuristics.

Originally written in Python, BB-Zero evolved into a **hybrid Python + C++ bitboard architecture** compatible with both Linux and Windows. At its core is a custom persistent tree structure (`tt3`) that separates lightweight search statistics from board states and recycles memory—similar to a **Structure of Arrays (SoA)** layout. Thanks to its low RAM and CPU footprint, a single gaming laptop (RTX 4060, 16 GB RAM) can run **512–1,024 concurrent workers** 24/7, compressing months of training into weeks.

My goal is clear: **to challenge and eventually defeat Profound** — widely considered the "Stockfish" of Spanish checkers — documented on **Herson P. Guier’s Spanish Checkers Programs** page:  
https://damasclasicas.blogspot.com/

---

## Current Progress & Roadmap

The architecture uses a unified **1024-action policy space** with strict legal-move masking, 2-move openings for training diversity, and a **200,000-game sliding window**.

### Milestones So Far (Experiment 1 — Small Network, ~7 MB, *La Marioneta*)
* **50,000 self-play games:** Defeated *Matilde* in evaluation matches.
* **480,000 self-play games:** Achieved a solid Elo increase and put up a much stronger fight against a more advanced engine than *Matilde*. It has not faced **Raptor** yet.

### Next Steps
1. **Experiment 1 — Road to 1,000,000 Games (Starting December 28, 2026):**  
   Training resumes on **December 28, 2026** for one additional week of uninterrupted self-play to reach **1,000,000 games**. Once completed, BB-Zero will be benchmarked again to see if it is ready to face **Raptor** (https://github.com/Coconut3600/Raptor-NNUE), and eventually challenge **Profound**.
2. **Experiment 2 — Large Network (~30 MB, *La MarionetaG*):**  
   Already pre-trained on a database of classical Spanish checkers games from grandmasters and top engines, and ready to enter self-play once Experiment 1 concludes.

---

## Release Plan

Once the training experiments are completed, I plan to release the **trained neural network** along with a **ready-to-run program** so anyone can easily run and play against BB-Zero.

---

## GUI Video

A short demonstration of the BB-Zero GUI is available here *(Note: the neural network shown in this older video was not yet properly trained)*:

https://www.youtube.com/watch?v=9LgB3CJ3WV4

---

## GUI Preview

Below is a screenshot of the GUI *(Note: captured with an early untrained network)*:

### Gameplay Mode
![Gameplay Mode](images/gameplay_en2.png)

---

## Acknowledgments

Special thanks to **Herson P. Guier**, my consultant and rules expert, whose deep knowledge of Spanish checkers has been essential to this project.

**Author:** Alberto Cervantes  
**Keywords:** Spanish checkers, Spanish draughts, classical draughts, Spanish draughts engine, AlphaZero, AI, Monte Carlo, reinforcement learning, PUCT, neural networks.
