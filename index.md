---
layout: page
permalink: / 
---

<div style="float: right; margin-left: 20px; margin-bottom: 20px;">
    <img src="/assets/img/photo.jpg" alt="Runyu Lu Photo" width="180"/> 
</div>

Hello! I'm **Runyu Lu (陆润宇)**, from the University of Chinese Academy of Sciences (UCAS), supervised by **Prof. Dongbin Zhao**. I completed my Ph.D. in July 2026, specializing in **Game Theory** and **Multi-Agent Reinforcement Learning**. I am currently initiating **Equilibrium Crucible** project, whose ultimate purpose is to provide potential training environments for any artificial super learners trained from scratch, with multi-agent complexity while fitting traditional RL paradigms.

My research focuses on **equilibrium learning**, aiming to develop model-based, offline, or online Multi-Agent Reinforcement Learning (MARL) algorithms with **last-iterate convergence guarantees** in dynamic games or multi-agent systems. I proposed **Equilibrium Policy Generalization (EPG)**, **R2PS** for partial observability via belief maintenance, and a working paper on **multi-level strategic generalization**, in which one graph representation, trained separately for sensor placement and pursuit, lets both decisions transfer to an unseen street graph in one forward pass.

Prior to my Ph.D., I earned my B.Eng. in Computer Science and Technology from the University of Chinese Academy of Sciences.

---

## 📰 News

* **[Nov 2026]** I am currently initiating **Equilibrium Crucible** project, whose ultimate purpose is to provide potential training environments for any artificial super learners trained from scratch, with multi-agent complexity, while fitting traditional RL paradigms.

* **[Jul 2026]** I graduated from UCAS and was honored as **Outstanding Graduate**.

* **[May 2026]** I successfully defended my Ph.D. dissertation, **Equilibrium Finding Theory and Reinforcement Learning for Dynamic Games**, with unanimous excellent ratings from the defense committee.

* **[Apr 2026]** I attended the **14th International Conference on Learning Representations** in Rio de Janeiro, Brazil, and presented the **R2PS** poster.

* **[Jan 2026]** Our paper "**R2PS: Worst-Case Robust Real-Time Pursuit Strategies under Partial Observability**" was accepted to **ICLR 2026**!

* **[Nov 2025]** I attended the **7th International Conference in Distributed Artificial Intelligence (DAI 2025)** at King's College London, UK.
    * Organized the workshop "**LLMs in Games: Reasoning, Strategy, and Distributed Intelligence**" (Nov 21)
    * Gave a talk on "**Divergence-Regularized Reinforcement Learning for Equilibrium Policies in Adversarial Games**" for the workshop.
    * Made an oral presentation for our accepted paper, "**ARAC: Adaptive Regularized Multi-Agent Soft Actor-Critic in Graph-Structured Adversarial Games**" (Nov 24).

* **[Sep 2025]** Our paper "**Equilibrium Policy Generalization: A Reinforcement Learning Framework for Cross-Graph Zero-Shot Generalization in Pursuit-Evasion Games**" was accepted to **NeurIPS 2025**!

---

## 📚 Publications (first author)

### Conference Papers

* **[ICLR 2026] R2PS: Worst-Case Robust Real-Time Pursuit Strategies under Partial Observability.**
    * **Lu, R.**, Shi, R., Zhu Y., Zhao D.
    * *The 14th International Conference on Learning Representations (ICLR)*, 2026.
    * [openreview.net/pdf?id=zqA7Q9Q21L](https://openreview.net/pdf?id=zqA7Q9Q21L)

    **Summary:** Extends EPG via **belief maintenance** to unify perfect- and imperfect-information **adversarial** decision-making in graph-based PEGs under **partial observability** and **asynchronous moves**. Learns robust, real-time GNN policies against asynchronous-move evasion strategies, achieving superior zero-shot generalization.

* **[NeurIPS 2025] Equilibrium Policy Generalization: A Reinforcement Learning Framework for Cross-Graph Zero-Shot Generalization in Pursuit-Evasion Games.**
    * **Lu, R.**, Zhang, P., Shi, R., et al.
    * *The 39th Annual Conference on Neural Information Processing Systems (NeurIPS)*, 2025.
    * [openreview.net/pdf?id=z67on2D0j1](https://openreview.net/pdf?id=z67on2D0j1)

    **Summary:** Proposes the **Equilibrium Policy Generalization (EPG)** framework, aiming to find robust policy representation across changing game dynamics. Under pursuit-evasion games (PEGs), EPG enables **cross-graph zero-shot generalization** of policies by training against the opponents generated from a near-optimal equilibrium oracle. Establishing the first two generalizability properties in this domain. Designing a grouping mechanism and a sequence model for scalability.

* **[ICML 2025] Constrained Exploitability Descent: An Offline Reinforcement Learning Method for Finding Mixed-Strategy Nash Equilibrium.**
    * **Lu, R.**, Zhu Y., Zhao D.
    * *The 42nd International Conference on Machine Learning (ICML)*, 2025.
    * [openreview.net/pdf?id=unUW6MC7Su](https://openreview.net/pdf?id=unUW6MC7Su)

    **Summary:** Introduces **Constrained Exploitability Descent (CED)**, a model-free **offline RL** algorithm for adversarial Markov games (MGs). Theoretically proves that CED converges to a stationary point where the min-player policy exhibits the **mixed-strategy Nash equilibrium** property. CED significantly outperforms existing pessimism-based and self-play methods in offline equilibrium finding.

* **[ICLR 2025] Divergence-Regularized Discounted Aggregation: Equilibrium Finding in Multiplayer Partially Observable Stochastic Games.**
    * **Lu, R.**, Zhu Y., Zhao D.
    * *The 13th International Conference on Learning Representations (ICLR)*, 2025.
    * [openreview.net/pdf?id=KD5nJUgeW4](https://openreview.net/pdf?id=KD5nJUgeW4)

    **Summary:** Presents **Divergence-Regularized Discounted Aggregation (DRDA)**, a multi-round learning system for **Multiplayer Partially Observable Stochastic Games (POSGs)**. Extends discounted FTRL theory to POSGs, proving last-iterate convergence to Nash distribution in a single round, and convergence to an **exact Nash Equilibrium (NE)** over multiple rounds.

### Journal Paper

* **[IEEE TNNLS 2025] Last-Iterate Convergence to Approximate Nash Equilibria in Multiplayer Imperfect Information Games.**
    * **Lu, R.**, Zhu, Y., Zhao D, et al.
    * *IEEE Transactions on Neural Networks and Learning Systems (TNNLS)*, Vol. 36, No. 8, 2025.
    * [ieeexplore.ieee.org/abstract/document/10806634](https://ieeexplore.ieee.org/abstract/document/10806634)
    
    **Summary:** Constructs the continuous-time dynamic **Imperfect-information Exponential-decay Score-based Learning (IESL)** for **multiplayer imperfect information games (IIGs)**. Proves **last-iterate convergence** to approximate Nash equilibria, which is highly beneficial for deep RL implementations. Empirically verified to outperform CFR and RD variants in multiplayer poker.

### Working Paper

* **[Working Paper] Multi-Level Strategic Generalization in Networked Pursuit-Evasion Games.**
    * **Lu, R.**, Shi, R., Zhu Y., Zhao D. (manuscript to be released soon)

    **Summary:** A security team on a street graph has two decisions: where a few sensors should stand, and how pursuers should move after a detection, often while the evader is out of sight. The street network changes the dynamics with the map, so a policy for one city is not yet a policy for the next. One graph representation, trained separately for the two decisions, lets both transfer to an unseen graph in one forward pass. Cooperative pursuit, an adversarial game and imperfect information are reduced in that order by sequential decisions, a fixed equilibrium opponent and a belief, and the same sequential decisions choose the sensor layout.
