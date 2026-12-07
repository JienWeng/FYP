<p align="center"><img src="docs/banner.svg" alt="FYP" width="100%"></p>

<p align="center">
![topic](https://img.shields.io/badge/topic-reinforcement_learning-0ea5e9?style=flat-square) ![method](https://img.shields.io/badge/method-Q----learning_vs_Double_Q----learning-6366f1?style=flat-square) ![diagrams](https://img.shields.io/badge/diagrams-draw.io-F08705?style=flat-square&logo=diagramsdotnet&logoColor=white) ![status](https://img.shields.io/badge/status-archived-6b7280?style=flat-square) ![year](https://img.shields.io/badge/year-2025-0ea5e9?style=flat-square)
</p>

> **Archived.** Planning diagrams from my final year project for the BSc (Hons) Applied Mathematics with Computing at UTAR. The experiment code continued in my later multi-agent research.

## Empirical Evaluation of Overestimation Bias in Q-Learning and Double Q-Learning

Q-learning tends to **overestimate** action values, because it uses the same noisy estimates both to pick the best next action and to score it. Double Q-learning keeps two value tables and separates those two steps, which reduces the bias. This project compares the two empirically, with agents playing a **public goods game**, where each player chooses how much to contribute to a shared pot that is multiplied and split equally.

```mermaid
flowchart LR
    A[Public goods game<br/>environment] --> B[Q-learning agents]
    A --> C[Double Q-learning agents]
    B --> D[Compare value estimates,<br/>contributions and rewards]
    C --> D
    D --> E[Measure<br/>overestimation bias]
```

## Files

All diagrams open in [draw.io](https://app.diagrams.net) (File > Open from > Device):

| File | Shows |
|---|---|
| `public_goods_game.drawio` | the game set-up |
| `flow.drawio` | the overall project flow |
| `method_1.drawio`, `method_2.drawio`, `method_3.drawio` | the three experiment methods |
| `Untitled Diagram.drawio` | early sketch |
