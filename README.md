# SARSA Reinforcement Learning - Cliff Walking

## 📌 Project Overview
This project implements the SARSA (State-Action-Reward-State-Action) algorithm using the Cliff Walking environment from OpenAI Gym.

The agent learns how to navigate a grid while avoiding the cliff (high penalty states) and reaching the goal safely.

---

## 🧠 What is SARSA?
SARSA is an **on-policy reinforcement learning algorithm** that updates its Q-values based on the action actually taken by the agent.

---

## ⚙️ Tech Stack
- Python
- NumPy
- OpenAI Gym

---

## 🔄 How it Works
1. Initialize Q-table
2. Select actions using epsilon-greedy policy
3. Take action and observe reward + next state
4. Update Q-values using SARSA update rule
5. Repeat for multiple episodes

---

## 📊 Results
- The agent learns to avoid the cliff over time
- Chooses a safer path instead of the shortest risky path
- Rewards improve with training

---

## ▶️ How to Run
```bash
pip install -r requirements.txt
jupyter notebook SARSA.ipynb
```

---

## 📁 Project Structure
```
SARSA-CliffWalking/
│
├── SARSA.ipynb
├── README.md
├── requirements.txt
├── explanation.md
└── images/
```

---

## 🚀 Future Improvements
- Add visualization of policy
- Compare with Q-Learning
- Plot reward vs episodes
