# Deep Reinforcement Learning for Snake: DQN vs. PPO

A deep-reinforcement-learning comparison of DQN and PPO on a custom Gymnasium Snake environment. Both agents use neural-network policies and are evaluated under the same environment and timestep budget, with a random-policy baseline.

![Best trained Snake agent](best_agent.gif)

## Project highlights

- Custom `SnakeEnv` implemented with the Gymnasium API.
- DQN and PPO training with Stable-Baselines3.
- Equal training budgets and a shared 64×64 network architecture.
- Learning-rate study with three values per algorithm.
- Vector observations compared with a raw-grid representation.
- Deterministic evaluation on held-out episode seeds.
- Reward curves, result tables, a generated report, and a GIF of the best agent.

## Repository contents

- [`Endterm_BDA_2407_Ali Elnur Dinmukhamed.ipynb`](Endterm_BDA_2407_Ali%20Elnur%20Dinmukhamed.ipynb) — runnable project notebook.
- [`best_agent.gif`](best_agent.gif) — recorded episode from the best main agent.
- [`End-Term_DL.zip`](End-Term_DL.zip) — original submitted archive.
- [`requirements.txt`](requirements.txt) — Python dependencies for a local run.

## Environment and experiment

The environment exposes three relative actions: move straight, turn right, or turn left. The vector observation contains local collision danger, heading, and food direction; the grid mode uses three 10×10 planes plus heading features.

Rewards are `+1` for eating food, `-1` for a collision, and a small distance-based shaping reward. Episodes end on collision or after 100 steps without food. The notebook compares DQN and PPO with `γ = 0.99` and evaluates each trained configuration on unseen episode seeds.

## Run in Google Colab

The notebook is designed to run from top to bottom on a free Google Colab CPU. Upload the notebook, select **Runtime → Run all**, and allow the first cells to install the required packages. Set `QUICK = True` in the configuration cell for a short smoke test; the full experiment takes approximately 40–70 minutes according to the notebook.

## Run locally

Python 3.10 or newer is recommended.

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Open the notebook and run all cells from a fresh kernel. Full training is CPU-intensive; use quick mode to verify the environment and pipeline first.

## Generated artifacts

Training creates model checkpoints, figures, JSON results, and a PDF report. These outputs are excluded by `.gitignore`; the included GIF is kept as a lightweight demonstration.

## License

No software license has been selected for this repository. Add one only after the authors decide how the code and generated assets may be reused.
