# 🩺 DialySafe: Safer Dialysis with Reinforcement Learning (Double DQN + Integrated Gradients)

A reinforcement learning agent that learns how to set **ultrafiltration (fluid removal) during
dialysis** for chronic kidney disease patients: removing enough excess fluid while avoiding
dangerous drops in blood pressure (intradialytic hypotension). The agent's decisions are then
explained with **Integrated Gradients**, so you can see which patient signals drove each action.

University group project (Group 2) by **Zeyad Gebril, Gomana Hossam Eldine and Yousef Mohamed Hasabo**.

## How it works

1. **Simulator (`env.py`):** a dialysis session environment. Patient profiles come from the
   real UCI Chronic Kidney Disease dataset (400 patients).
2. **Agents (`agents.py`, `train.py`):** a Double DQN (our model) and a standard DQN baseline,
   each trained on 5 random seeds.
3. **Evaluation (`evaluate.py`):** compared with tabular Q-learning and rule-based baselines on
   held-out patients (reward, remaining fluid overload, hypotension episodes, stability).
4. **Explainability (`xai_ig.py`):** Integrated Gradients (Captum) on the approved model, against
   two baselines (per-state and the average training patient).

## Run it

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python main.py           # full pipeline, about 2 minutes on CPU
python main.py --quick   # quick smoke test
pip install pytest && pytest   # unit tests
```

## Results

Trained models are in `models/`, and metrics and plots in `results/` (`metrics.csv`, `loss_curves.png`).
Both deep agents clearly beat tabular Q-learning on reward and on hypotension safety. The full
presentation is in [`slides/CKD_DDQN_IG.pdf`](slides/CKD_DDQN_IG.pdf).

## Data

[UCI Chronic Kidney Disease](https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease)
(CC BY 4.0). It's included as `data/ckd.csv`, and `data/README.md` explains how it's used.

## Tech stack

Python · PyTorch · Captum · NumPy · Matplotlib · pytest

## License

[MIT](LICENSE)
