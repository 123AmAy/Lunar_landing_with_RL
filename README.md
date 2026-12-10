# Lunar Lander – Reinforcement Learning

## Project Overview

This project explores the development and experimentation of Reinforcement Learning agents using the Lunar Lander environment. The objective is to train an intelligent agent capable of controlling a lunar lander and achieving a successful landing through repeated interactions with the environment.

The project covers reward design, implementation of a Deep Q-Network (DQN) agent, and experimentation with different hyperparameter configurations to study their effects on the agent's learning process and performance.

## Project Structure

```text
Lunar_landing_with_RL/
│
├── 01_Reward_Engineering/
│   ├── 01_reward_design.ipynb
│   ├── environment.py
│   └── utils.py
│
├── 02_Deep_Q_Learning/
│   ├── 02_dqn_agent.ipynb
│   ├── agent.py
│   ├── environment.py
│   ├── lunar_lander.py
│   ├── plot_script.py
│   ├── rl_glue.py
│   ├── tests.py
│   └── assets/
│
├── 03_Hyperparameter_Optimization/
│   ├── 03_testing_on_hyperparameters.ipynb
│   ├── agent.py
│   ├── dummy_agent.py
│   ├── dummy_environment.py
│   ├── environment.py
│   ├── rl_glue.py
│   └── assets/
│
├── .gitignore
└── README.md
```

## Project Stages

### 01. Reward Engineering

Exploration of reward design for the Lunar Lander environment, focusing on how rewards and penalties influence the agent's behaviour and guide it towards a successful landing.

### 02. Deep Q-Learning

Implementation and experimentation with a neural network-based reinforcement learning agent. This stage involves agent-environment interaction, action selection, value estimation and learning updates.

### 03. Hyperparameter Optimization

Experimentation with different hyperparameter configurations to study their influence on the learning process and evaluate the experimental workflow.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Author

**123AmAy**

GitHub: [123AmAy](https://github.com/123AmAy)
