# Term Index
This is the file which will be used to keep track of all the terms I encounter while working on this project. It will be updated as I keep learning.
  
### Metaheuristics  
A metaheuristic is a higher-level procedure or heuristic designed to find, generate, tune, or select a heuristic (partial search algorithm) that may provide a sufficiently good solution to an optimization problem or a machine learning problem, especially with incomplete or imperfect information or limited computation capacity. [Wikipedia](https://en.wikipedia.org/wiki/Metaheuristic) 
   
### Holonomic Agent
Relations between the position variables (and possibly time) that can be expressed in the following form:
  
<img width="251" height="52" alt="screenshot_20260713_211840" src="https://github.com/user-attachments/assets/a3c8e453-9811-4f7a-bc62-78f4b3d301e4" />
  
For example, the motion of a particle constrained to lie on the surface of a sphere is subject to a holonomic constraint. [Wikipedia](https://en.wikipedia.org/wiki/Holonomic_constraints).  
I guess lagrange multipliers work on these constraints too?  

### Holonomic Robot
An omnidirectional robot which can move in any direction from any orientation.

### Differential Drive Robot
A mobile robot that moves using two separately driven wheel placed on opposite sides of its body. It steers by changing the relative speed and direction of the wheels. This is robot is non-holonomic as it can't move sideways before steering first.

### Car Robot
Different from differential drive as a car uses a single motor and a mechanical differential to make tires rotate at different speeds during turns while differential drive robots have independent motors for each tire which they can use to change the relative speed of the tires for spinning.

### Hardware Acceleration
Hardware acceleration is the use of computer hardware, known as a hardware accelerator, to perform specific functions faster than can be done by software running on a general-purpose central processing unit (CPU). [Wikipedia](https://en.wikipedia.org/wiki/Hardware_acceleration)  
  
### On-Policy Reinforcement Learning 
Agent learns from its own actions. It changes its policy based on its current action, the reward and the next state-action pair. On-policy methods are straightforward since you're learning from your own trials and errors. However, they can be less efficient since you might be learning from suboptimal actions.  
  
### Off-Policy Reinforcement Learning
Agent learns from policies or observations that it itself is not following. This way it can learn from other agents. It learns from other agents' actions. This is usually harder to implement since you are trying to reconcile what you observe with what you do. [GeeksForGeeks](https://www.geeksforgeeks.org/machine-learning/on-policy-vs-off-policy-methods-reinforcement-learning/)  
  
### Rollout
In On-Policy Reinforcement Learning, a rollout is a sequence of interactions between agent and environment collected under the current policy — not the optimal one. In practice, the size of a rollout refers to how many steps of experience the agent collects before performing a policy update. [Medium](https://medium.com/@sophiezhao_2990/rollout-in-rl-how-its-structured-ca6c106cfc80) 
   
### SARSA 
State–action–reward–state–action (SARSA) is an algorithm for learning a Markov decision process policy, used in the reinforcement learning area of machine learning. This name reflects the fact that the main function for updating the Q-value depends on the current state of the agent "S1", the action the agent chooses "A1", the reward "R2" the agent gets for choosing this action, the state "S2" that the agent enters after taking that action, and finally the next action "A2" the agent chooses in its new state.  [Wikipedia](https://en.wikipedia.org/wiki/State%E2%80%93action%E2%80%93reward%E2%80%93state%E2%80%93action). It is a model-free Temporal-Difference, on-policy learning method.  
  
### Q-Learning
A model-free, temporal difference, off policy learning method. Almost the same as SARSA but a little different.
[Difference between SARSA and Q-Learning](https://stackoverflow.com/questions/6848828/what-is-the-difference-between-q-learning-and-sarsa)
    
### Temporal-Difference Learning
Model-Free method for iteratively learning State-Value Functions $V(s)$ or State-Action Value Functions $Q(s, a)$. TD learning updates value estimates after each time using the Bellman Equation and Temporal Difference error.
[GeeksForGeeks](https://www.geeksforgeeks.org/deep-learning/temporal-difference-td-learning/)  
  
### Model-Free Learning
The agent does not have a model of the environment. It does not have an idea of how the environment will react to an action.  

### Bellman's Equation
### Markov Decision Processes
### Proximal Policy Optimization (PPO)
### Multi Agent Proximal Policy Optimization (MAPPO)
### Dynamic Programming
### Monte Carlo Methods
### Generalized Advantage Estimate
### Surrogate Objective Functions
### Policy Gradient Methods
### Proximal Policy Optimization (PPO)
### Multi Agent Proximal Policy Optimization (MAPPO)
### Independent Proximal Policy Optimization (IPPO)
### Deep Deterministic Policy Gradient (DDPG)
### Multi Agent Deep Deterministic Policy Gradient (MADDPG)
### Deep Q Network (DQN)
### Target Network
### Replay Buffer
### Partially Observable Markov Decision Processes (POMDP)
### Episode
### Exploration vs Exploitation
### Credit Assignment Problem
### World Model
### Sample Efficiency
### Centralized Training Decentralized Execution (CTDE)
### Parameter Sharing
### Actor-Critic
### Inverse RL
### Imitation RL
### Bayesian RL
### Distributional RL