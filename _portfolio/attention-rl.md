---
title: "Attention for scalable reinforcement learning in autonomous driving"
excerpt: "Master's thesis at KIT's Institute of Measurement and Control Systems (MRT), 2021 to 2022. Attention lets a driving policy handle any number of surrounding vehicles."
collection: portfolio
order: 1
---

Master's thesis, Institute of Measurement and Control Systems (MRT), Karlsruhe Institute of Technology, Aug 2021 to Feb 2022.

A reinforcement learning policy for driving has to reason about a changing number of nearby vehicles. A plain MLP needs a fixed-size input, so it either truncates the scene or pads it. In this thesis I built an attention-based framework that encodes each vehicle separately and lets the ego vehicle attend to the ones that matter.

- Wrote the attention framework and combined it with deep reinforcement learning
- Evaluated it on highway exit and merge scenarios in simulation
- Compared it with Deep Sets and MLP baselines

Tools: Python, PyTorch, [highway-env](https://github.com/Yabing67/highway-env), [stable-baselines3](https://github.com/Yabing67/stable-baselines3), [rl-agents](https://github.com/Yabing67/rl-agents).
