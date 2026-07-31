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
> How are $Q_{\pi}(s, a)$ and $V_{\pi}(s)$ related?
# Algorithms
## Using Action-Value Function
### Monte-Carlo
A model-free algorithm which learns the rules of the games by playing it many times. After each episode, the value function is refined to better match the observed state-action-return pairs. After each episode, the value function estimates for each state-action pair will be adjusted to be closer to the observed returns.

$$
Q_{\pi}(s, a) \Leftarrow Q_{\pi}(s, a) + \alpha(G_t - Q_{\pi}(s, a))
$$

where $G_t$ is the observed return value.

#### Disadvantages:
- Very sample inefficient
- Policy updates only after the episodes ends. This means this algo is slow if episodes are long. It will not even work if episodes don't end.
#### Advantages:
- Very simple and intuitive
- Model-Free

### SARSA
Uses temporal-difference to fix disadvantages of Monte-Carlo method. Makes return estimates of a state-action pair match return estimates of later state-action pairs.

$$
Q(s, a) \Leftarrow Q(s, a) + \alpha (r_t + \gamma Q(s_{t+1}, a_{t+1}) - Q(s, a))
$$

### Expected SARSA
Same as SARSA but averages the estimates of the next state over all actions.

$$
Q(s, a) \Leftarrow Q(s, a) + \alpha (r_t + \gamma \sum_{a} \pi(a | s_{t+1}) Q(s_{t+1}, a) - Q(s, a))
$$

### Q-Learning
Same as SARSA but chooses the state-action pair which results in the best estimate as a target to move towards.

$$
Q(s, a) \Leftarrow Q(s, a) + \alpha (r_t + \gamma \max_{a}Q(s_{t+1}, a) - Q(s, a))
$$

### Deep Q Networks (DQN)
Instead of using a table for $Q_\pi$, DQN uses a neural network. So the $Q$ function can be denoted as $Q_\pi(s, a, \theta)$, where $\theta$ are the parameters of the neural network. This enables the use of continuous state spaces. The target of the neural network is defined as

$$
y^{DQN} = r_t + \gamma max_{a}Q(s_{t+1}, a)
$$

The neural network will then try to minimize the following loss function.

$$
L_\theta = E[(y^{DQN} - Q_\pi(s_t, a_t, \theta))^2]
$$

#### Some tricks to improve performance:
1. Using something called **Replay Memory Buffer**, we can store the agent's past interactions, and then randomly uniformly sample batches from it to update the neural net. This helps the neural net reduce [Catastrophic Forgetting](https://en.wikipedia.org/wiki/Catastrophic_interference), increase sample reuse and reduce temporal dependence between samples.
2. A seperate network called a **Target network**, which is a copy of the **online network** (value network), can be used as a stable target for the online network. This is done by only copying the online's network paramters to the target network after fix training intervals. During these intervals, the target network does not change so it can be used as a stable target. This stabilizes training.
3. **Dueling Neural Networks** is an approach which break main $Q$ network into two networks: a Value network which approximates $V(s)$, and a Advantage function. This helps increase runtime performance of the algorithm and is also much more sample efficient.
4. **Double Deep Q Network** is an approach which uses a trick to minimize the overestimation caused by the $max$ function in the neural net target $y^{DQN}$.

RainbowDQN uses all of the above tricks and some more to achieve the highest performance. The below image is from the [Main Rainbow DQN paper](https://arxiv.org/abs/1710.02298)

<img width="756" height="706" alt="image" src="https://github.com/user-attachments/assets/736833f7-1563-4722-b719-e386afaa18f3" />

## Policy Gradient With Value Function
## Policy Gradient

## Unorganized notes
1. The circular dependency between value function and policy (policy choose max value estimate and value function uses policy to take actions) causes the policy to improve as value function improves.
2. Value function tells us how good a action is given a state. Initially, this estimate is wrong but it improves and the values average out as more and more episodes are completed. $Q_{\pi}$ converges to $Q_*$, the optimal policy.
3. Policy gradient method change the policy directly (directly change the probabilities) while methods using only value functions take the circular dependence talked above to improve the policy indirectly.
4. The policy gradient methods try to maximize an objective function while using value functions to indicate goodness of an action. This is in contrast with only using action-value function, where we use generalized policy iteration (circular dependency) to indirectly improve the policy.