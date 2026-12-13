# Reinforcement learning labs

Completed notebooks covering dynamic programming, tabular control, and policy-gradient methods.

| Notebook | Topics |
|---|---|
| [01_value_iteration.ipynb](notebooks/01_value_iteration.ipynb) | Value iteration for a grid-world robot MDP, utility convergence, and comparison with policy iteration. |
| [02_q_learning_sarsa.ipynb](notebooks/02_q_learning_sarsa.ipynb) | Q-learning and SARSA on deterministic and slippery FrozenLake, learning curves, many-seed comparisons, and exact-policy references. |
| [03_actor_critic_double_q.ipynb](notebooks/03_actor_critic_double_q.ipynb) | Actor-critic methods and Q-learning versus Double Q-learning. |

The notebooks retain the course scaffolding and include the completed implementations, analysis, and saved figures. Course: Reinforcement Learning, Innopolis University.

## Open the notebooks

```bash
python -m venv .venv
python -m pip install -r requirements.txt
jupyter lab notebooks
```

Activate the virtual environment before installing: `source .venv/bin/activate` on Linux/macOS, or `.venv\Scripts\activate` on Windows.

## Environment notes

- The value-iteration notebook downloads the course transition matrix `T.npy` from the linked course repository. That download needs internet access.
- The FrozenLake notebook preserves its original Gym 0.24 API and package-install cells. Use NumPy 1.x for that notebook; Gym 0.24 predates NumPy 2. Linux display-setup cells are intended for a headless notebook environment.
- The third notebook uses Gymnasium. It can install missing dependencies when executed.
- Outputs show the submitted experiments. Re-running the notebooks retrains agents and may take several minutes; stochastic results can vary.

These exercises are kept together so the standalone project repositories remain easy to browse.
