Reinforcement Learning for Resource Allocation in a Wireless Network

This project explores the application of Q-Learning to resource allocation in a wireless network with limited capacity and multiple user classes.

Project Overview

The simulation models a resource management system involving two classes of primary users (PU1 and PU2) and secondary users (SU). A Q-Learning-based decision-making framework is used to manage incoming requests, resource availability, and allocation decisions.

Simulation Results

![Simulation Profit Across Cases](wireless_simulation_profit.png)

Key Features

- Event-driven simulation of user arrivals and service completions
- Q-Learning-based decision-making
- Separate Q-tables for different user classes
- Epsilon-greedy exploration strategy
- Resource allocation under capacity constraints
- Accept, slowdown, and reject decisions for primary users
- Resource leasing decisions for secondary users
- Parameter variation and simulation result analysis

Methodology

The simulation models stochastic user arrivals and service durations using exponential distributions. The learning process updates Q-values based on immediate rewards and future expected values.

System parameters, including resource capacity, arrival rates, service rates, rejection costs, slowdown costs, and secondary-user demand, are varied across simulation scenarios.

Technologies

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

Repository Contents

- "q_learning_sim_v8.ipynb" – Main simulation and Q-Learning implementation.
- "simulation20241105.ipynb" – Additional simulation notebook.

Purpose

The project was developed as a practical application of Reinforcement Learning to a resource allocation and optimization problem in wireless communication networks.
