---
layout: page
permalink: / 
---

<div style="float: right; margin-left: 20px; margin-bottom: 20px;">
    <img src="/assets/img/photo.jpg" alt="Runyu Lu Photo" width="180"/> 
</div>

Hello! I'm **Runyu Lu (陆润宇)**, from the University of Chinese Academy of Sciences (UCAS). I completed my Ph.D. in July 2026, specializing in **Game Theory** and **Multi-Agent Reinforcement Learning** (supervised by **Prof. Dongbin Zhao**). I am currently initiating **Equilibrium Crucible** project ([cover page](/assets/cover_page.pdf)), whose ultimate purpose is to provide potential training environments for any artificial super learners trained from scratch, with multi-agent complexity while fitting traditional RL paradigms.

My research develops equilibrium finding theory with last-iterate convergence guarantees, and policy generalization including **Equilibrium Policy Generalization (EPG)** (NeurIPS 2025), **Robust Real-Time Pursuit Strategies (R2PS)** (ICLR 2026), and a multi-level strategic generalization method. Before the Ph.D., I earned a B.Eng. in Computer Science and Technology from UCAS.

---

## 📰 News

* **[Nov 2026]** I initiated the **Equilibrium Crucible** project, aiming to provide complex multi-agent training environments embedded with equilibrium partners for generating super intelligence.

* **[Jul 2026]** I graduated from UCAS and was honored as **Outstanding Graduate**.

* **[May 2026]** I successfully defended my Ph.D. dissertation, **Equilibrium Finding Theory and Reinforcement Learning for Dynamic Games**, with unanimous excellent ratings from the defense committee.

* **[Apr 2026]** I attended the **14th International Conference on Learning Representations** in Rio de Janeiro, Brazil, and presented the **R2PS** poster.

* **[Jan 2026]** Our paper "**R2PS: Worst-Case Robust Real-Time Pursuit Strategies under Partial Observability**" was accepted to **ICLR 2026**!

* **[Nov 2025]** I attended the **7th International Conference in Distributed Artificial Intelligence (DAI 2025)** at King's College London, UK.
    * Organized the workshop "**LLMs in Games: Reasoning, Strategy, and Distributed Intelligence**" (Nov 21)
    * Gave a talk on "**Divergence-Regularized Reinforcement Learning for Equilibrium Policies in Adversarial Games**" for the workshop.
    * Made an oral presentation for our accepted paper, "**ARAC: Adaptive Regularized Multi-Agent Soft Actor-Critic in Graph-Structured Adversarial Games**" (Nov 24).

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

* **[IEEE TNNLS 2024] Last-Iterate Convergence to Approximate Nash Equilibria in Multiplayer Imperfect Information Games.**
    * **Lu, R.**, Zhu, Y., Zhao D, et al.
    * *IEEE Transactions on Neural Networks and Learning Systems (TNNLS)*, Vol. 36, No. 8, 2024.
    * [ieeexplore.ieee.org/abstract/document/10806634](https://ieeexplore.ieee.org/abstract/document/10806634)
    
    **Summary:** Constructs the continuous-time dynamic **Imperfect-information Exponential-decay Score-based Learning (IESL)** for **multiplayer imperfect information games (IIGs)**. Proves **last-iterate convergence** to approximate Nash equilibria, which is highly beneficial for deep RL implementations. Empirically verified to outperform CFR and RD variants in multiplayer poker.

### Working Paper

* **[Working Paper] Multi-Level Strategic Generalization in Networked Pursuit-Evasion Games.**
    * **Lu, R.**, Shi, R., Zhu Y., Zhao D. (manuscript to be released soon)

    **Summary:** Presents a **multi-level strategic generalization** method for networked pursuit-evasion games, building on EPG and R2PS. One graph representation is trained separately for **sensor allocation** and **pursuit** under imperfect information, with separate parameters and updates at each level. Both policies transfer to held-out metropolitan maps with no per-map retraining: learned sensor layouts outperform random and maximum-degree placement, and the pursuit policy outperforms dynamic programming (DP) strategies with belief inputs on the held-out metropolitan maps.

    The two animations below follow one held-out Big Ben pursuit from step 0 to the end, with no sensors. Navy and teal are the two pursuers, and red is the evader. On the left, dynamic programming (DP) strategies with belief inputs run the whole episode. After the evader leaves sight, the pursuers follow a drifted belief, remain near that mode, and the episode ends in failure at step 128. On the right, the same episode starts from step 0 under the same DP strategies. At step 129 the learned policy takes over from the same positions and belief, sends the two pursuers onto different branches, and continues until capture at step 204. Each animation plays this episode once, from step 0 to its own end.

    <div style="display: flex; gap: 16px; flex-wrap: wrap; margin-top: 12px;">
      <figure style="margin: 0; flex: 1 1 240px;">
        <img class="sync-pursuit" data-src="/assets/pursuit_fail/BigBen_dp_fail.gif" alt="Big Ben: dynamic programming (DP) strategies with belief inputs run from step 0 to the end and fail" width="525" height="525" style="width: 100%; height: auto;"/>
        <noscript><img src="/assets/pursuit_fail/BigBen_dp_fail.gif" alt="Big Ben: dynamic programming (DP) strategies with belief inputs run from step 0 to the end and fail" width="525" height="525" style="width: 100%; height: auto;"/></noscript>
        <figcaption>Dynamic programming (DP) strategies with belief inputs. The episode fails at step 128.</figcaption>
      </figure>
      <figure style="margin: 0; flex: 1 1 240px;">
        <img class="sync-pursuit" data-src="/assets/pursuit_fail/BigBen_dp128_rl.gif" alt="Big Ben: the same episode from step 0, then the learned policy takes over at step 129 and captures" width="525" height="525" style="width: 100%; height: auto;"/>
        <noscript><img src="/assets/pursuit_fail/BigBen_dp128_rl.gif" alt="Big Ben: the same episode from step 0, then the learned policy takes over at step 129 and captures" width="525" height="525" style="width: 100%; height: auto;"/></noscript>
        <figcaption>The same DP opening; the learned policy takes over at step 129 and captures at step 204.</figcaption>
      </figure>
    </div>
    <script>
    (function () {
      var imgs = document.querySelectorAll("img.sync-pursuit");
      if (imgs.length < 2) return;
      function startTogether() {
        imgs.forEach(function (img) {
          if (!img.getAttribute("src")) img.src = img.getAttribute("data-src");
        });
      }
      var left = imgs.length;
      imgs.forEach(function (img) {
        var pre = new Image();
        pre.onload = pre.onerror = function () {
          left -= 1;
          if (left === 0) startTogether();
        };
        pre.src = img.getAttribute("data-src");
      });
    })();
    </script>
