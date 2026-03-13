<div align="center">
<h1>Robustness Evaluation of CIFAR-10 Models: Beyond 8/255</h1>
<em>This project evaluates the structural robustness of five CIFAR-10 models (from RobustBench) against <b>L-inf Adversarial Attacks</b>. Using the <b>AutoAttack</b> ensemble, moving beyond the standard static benchmark (8/255) to stress-test the models across various epsilons.</em>
</div>

<br><div align="center">
  <img src="img/security_evaluation_curve.png" alt="Security Evaluation Curve showing Rank Swaps" width="800">
</div>

---

## Project Highlights

* **Methodology**:
    * **Attack Strategy**: Evaluated under the standard AutoAttack ensemble (APGD-CE, APGD-DLR, FAB, SQUARE) using the Linf norm.
    * **Dynamic Evaluation**: Epsilon (eps) values ranged from 1/255 up to 16/255, instead of relying on the 8/255 leaderboard standard.
* **Key Findings**:
    * **Rank Swaps**: The security evaluation curve proves that the "best" model changes depending on the attacker's budget.
    * **Global Robustness (AUC)**: Calculated the Area Under the Security Curve to understand the average robustness across the full range of perturbations.
    * **Attack Breakdown**: Empirical execution logs revealed that the APGD variants drive the vast majority of the robust accuracy drop.
