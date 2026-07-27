# What is Reinforcement Learning
Rather than data already being provided, as in the case with Supervised and Unsupervised Learning, the data is generated at runtime as the agent interacts with the environment. The target goal is usually learning the strategy which will help it perform a defined task in the environment.
# Components
## Agent
What we can directly control in an environment
## Environment
What we cannot directly control but interact with indirectly through the agent.

<img width="654" height="411" alt="image" src="https://github.com/user-attachments/assets/2819afa5-df22-4531-a41a-424a3a869ada" />

# State Action Reward Cycle
The agent observes the its _state_ using _sensors_ and then performs _actions_ on the environment through _actuators_. After each action, the agent gets a reward, which indicates how good or bad the action was relative to the desired to goal. The reward can come from both the agent itself (e.g Human deciding for themselves what is good or bad) or the environment (e.g Training a dog, in which case, the reward of food is provided externally). Conventionally, the reward is considered to be coming from the environment.
<img width="940" height="243" alt="image" src="https://github.com/user-attachments/assets/c915efd3-3e67-472d-8f9e-3a95697a2464" />

# Markov Decision Process
Discrete, repeating, one after the other, sequence of state, action and reward which satisfies the Markov Property, which means that the current state only depends only on its previous state. 

$$
s_{0},\ a_{0},\ r_{0},\ s_{1},\ a_{1},\ r_{1},\ ...,\ s_{n},\ a_{n},\ r_{n}\
$$

Traditional RL algorithms assume that the problem space is an MDP. MDP is the framework used to model RL problems.
The Markov Property is violated when the action that causes a reward is removed in time or space from the doing of that action.

# Policy
The strategy that outputs an action given a state, is called a policy. It is a function/mapping of states to actions. It is represented by the symbol $π$.

$$
π: s →a
$$

Often, the policy is written differently such that it provides probabilities of actions given states. This allows for randomness which is important for exploration.

$$
π(a | s) = probability
$$

The above says “Probability of action $a$, given a state $s$”.

# Return or Cumulative Reward
This is represented by symbol $G_{t}$, where t is the timestep.

$$
G_{t}\ =\ r_{t}\ +\ \ \mathrm{\gamma }r_{t+1\ }+\ {\gamma }^{2}r_{t+2}\ \cdots 
$$
$$
0 ≤ γ≤ 1
$$


Where $γ$ is the discount factor. It represents how significant future rewards are. The return is the discounted sum of all future rewards starting from the timestep $t$. $G$ can be taken to stand for Gain

# Goal of Agent
Find the policy which maximizes the return.

# State Transition Function
Function which describes the probability of moving to a next state $s_{next}$ given that action $a$ is performed while in state $s$. For deterministic environments, an action always leads to the same next state while for stochastic, there is a probability distribution over possible next states due to environmental noise or randomness. It could also be due to unawareness of the environment.

$$
P\left(\acute{s}\ \middle| s,a\right)
$$

This is also sometimes called the World Model. 
Agents which do not have world models are model-free while those that do are called model-based. 
[Reddit](https://www.reddit.com/r/reinforcementlearning/comments/1o47jxx/ok_but_how_can_a_world_model_actually_be_built/)

# Value Function
## State-Value Function
Keep track of average return ($G_{t}$) expected when following a certain policy (π) in a certain state (s).

$$
V_{\pi }(s)
$$

## Action-Value Function
Keep track of average return ($G_{t}$) expected when taking a action $a$ in state $s$ and then following the policy $\pi$.

$$
Q_{\pi }(s,\ a)
$$

# Algorithms
## Using Action-Value Function
### Monte-Carlo
### SARSA
### Expected SARSA
### Q-Learning
### Deep Q Networks (DQN)

## Policy Gradient With Value Function
## Policy Gradient