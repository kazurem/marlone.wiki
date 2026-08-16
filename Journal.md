To keep track of daily thoughts regarding project, tasks and todos.
## 13 July, 2026
### What I did
- Read [VMAS](https://arxiv.org/abs/2207.03530) paper.
- Implemented a basic environment in python using VMAS with the help of gemini and provided collab notebooks from [Github](https://github.com/proroklab/VectorizedMultiAgentSimulator).
- Made [Terms Github Wiki Page](https://github.com/kazurem/marlone/wiki/Terms) to keep track of each term I come across.
- Made [Resources Github Wiki Page](https://github.com/kazurem/marlone/wiki/Resources) to keep track of useful resources.
- Made [Journal Github Wiki Page](https://github.com/kazurem/marlone/wiki/Journal) to keep track of daily ongoings regarding the project.
- Watched [Youtube: RL Overview](https://www.youtube.com/watch?v=i7q8bISGwMQ)
### Some thoughts
Many multi-robot coordination problems can be solved optimally by exact algorithms, solutions are often not scalable in the number of robots. 
### A Todo for tomorrow 
1. Make a class of time varying wind vector field functions.
2. Make a target which agents will try to find.
3. Make a reward function which takes into account time taken and area coverage.
4. Integrate already made MARL algorithms into VMAS.
## 14 July, 2026
### What I did
- Read [Simulation and Training in VMAS and BenchMARL](https://colab.research.google.com/github/proroklab/VectorizedMultiAgentSimulator/blob/main/notebooks/Simulation_and_training_in_VMAS_and_BenchMARL.ipynb). I realized how hard this project can actually be:).
- Added PEAS description to main branch's README.
- Added lidar sensors to agents.
- Added target (green color).

### Some thoughts
- So I decided to move the time-varying vector field part for the future. I should probably focus more on agents, obstacles and refining the basic model of the world first.  
- I found out about [Wandb](https://wandb.ai/site/), which could be extremely useful in managing experiments on different algorithms and environments.  
- I am removing the integration with MARL algorithms todo for now since I'll focus on it after the environment is done. The same is the case with the reward function.

### A Todo for tomorrow
- Add distance to goal sense to agent. (Wait... shouldn't this also be a kind of sensor which should be included in PEAS description?)
- Update `observations()` function to return lidar sensor data and distance from goal.
- Add different size and shape obstacles for diversity.
- Add battery functionality to agent.

## 15 July, 2026
### What I did:
- Add wind vector field visualization.
- Add battery to agent.

### Some thoughts
- Pygame suddenly decided to be a pain by the giving me a `partial initialization error` for no apparent reason at all. The library I used for gif creation ([moviepy](https://pypi.org/project/moviepy/)) depeneded on Pygame. After spending 1.5 hour trying to find what the problem was, I just decided to move from moviepy to [imageio](https://github.com/imageio/imageio).
- I learnt you can just... give python objects attributes their classes have not defined
```python
class Example:
   pass

ex1 = Example()
ex1.x = 1 # not an error
ex1.y = 3 # not an error
print(ex1.x, ex1.y) # Output: 1 3
```
- In VMAS, the `process_action` method seems to run first, then the `pre_step` method. Once the simulation has been stepped, the `post_step` method is called. The actions can be preprocessed in the `process_action` function. Through those actions, the forces will be calculated, which will then be used to step the environment forward. This action to force conversion can be seen in [VMAS/dynamics](https://github.com/proroklab/VectorizedMultiAgentSimulator/tree/main/vmas/simulator/dynamics)

### Todo for tomorrow
- Refactor code such that each function is in a cell of it's own. Like this:
```python
# ============================== Cell 1 ==============================
class WindNavScenario(BaseScenario):
    def make_world(self, batch_dim, device):
        pass
    def reset_world_at(self, env_index):
        pass

# ============================== Cell 2 ==============================
def make_world(self, batch_dim, device):
    pass
WindNavScenario.make_world = make_world

# ============================== Cell 3 ==============================
def reset_world_at(self, env_index):
    pass
WindNavScenario.reset_world_at = reset_world_at
```
- Make the wind related utilities (calculation and visuzalization) less duplicated and more modularized.
- I added the behavior that the drones drift with the wind once they stop moving on their own. I should probably add a toggle for it which makes it easy to turn this behavior on and off.
- Maybe change the name of the scenario class?
- Add markdown cells for more explaination.
- Add previously not completed todos to queue.
- Make a plan for the upcoming 4 days. I want to focus heavily on theory for the first three days and pytorch on the fourth day.

## 16 July, 2026
### What I did
- Reorganize and refactor the notebook by makeing markdown cells and seperating the methods into individual cells.

### Some thoughts
- It seems `agent.action.u` is the force enacted by the agent itself while the `agent.state.force` is the net force.
- The distance from goal won't be used to take actions, it will only be used to simulate the target detection behavior.

### A todo for tomorrow
- Use `agent.action.u` instead of `agent.state.force` for calculating battery drainage.
- Remove drone drift when drone have no battery left.
- Remove duplication from wind related utlities.

## 17 July, 2026
### What I did
- Completed all the todos
- Added a time varying vector field
- Added color to the wind vectors (red for high magnitude and blue for low magnitude)

### Todo for tomorrow
- Think through the whole workflow again.

## 20 July, 2026
### What I did
- Learnt the basics of pytorch through [this](https://docs.pytorch.org/tutorials/beginner/basics/intro.html). I coded the basic example they provide there.

### Todo for tomorrow
- Learn more about pytorch. This includes experimentation, reading open source code and some basic projects.

## 22 July, 2026
### What I did
- Read [PPO Algorithm Paper](https://arxiv.org/abs/1707.06347) and [REINFORCE Algorithm](https://cs229.stanford.edu/notes2020fall/notes2020fall/cs229-notes14.pdf).

### Some thoughts
- The papers gave me some needed exposure to the reinforcement learning field but to be honest, I understood only 20-40%.

## 26 July, 2026
### What I did
- Watched [Fastest Introduction to Reinforcement Learning](https://www.youtube.com/watch?v=VnpRp7ZglfA) and made a pdf of notes.

### Some thoughts
- I should probably try the learning something and sleeping on it.

## 27 July, 2026
### What I did
- Made the [Theory Wiki Page](https://github.com/kazurem/marlone/wiki/Theory). Moved the notes from pdf to there.
- Refined understanding of basic RL algorithms.

### Some thoughts
- The dots are starting to connect. I was previously having difficulty making connections between topics since the topics themselves hadn't settled properly in the mind. This was the reason I was reading papers far above the level of my own understanding: so that I could get more exposure to the terminologies, concepts and the various contexts in which they are used. This helped in cementing the concepts.
- For now only the basic understanding of the algorithms and the field has been achieved. Implementing these algorithms will further deepen the understanding. All of these algorithms are not that different from each other so implementing one of them will make implementing others easier.
- I should probably play around with already made environments and try to use various algorithms to solve those environments. This will not only give me experience with pytorch but also intricacies of the algorithms.
- This week I should just focus on the algorithms and the theory. Play around with environments and algorithms.
- When learning about an algorithm, learn the theory, implement it, play around with it, study disadvantages and advantages, assumptions, variants.

### Todo for tomorrow
- Implement Monte-Carlo and SARSA. Play around with them.

## 28 July, 2026
### What I did
- Implemented [Monte Carlo algorithm](https://github.com/kazurem/marlone/wiki/Theory#monte-carlo). The first try failed but the second try succeeded.

### Some thoughts
- I still haven't eradicated the changing things without a long term plan habit :(

### Todo for tomorrow
- Implement SARSA and Q-Learning.

## 29 July, 2026
### What I did
- Implemented [SARSA](https://github.com/kazurem/marlone/wiki/Theory#sarsa) and [Q-Learning](https://github.com/kazurem/marlone/wiki/Theory#q-learning) algorithms.
- Added plotting functionality to compare performance.

### Todo for tomorrow
- Implement DQN
- Refactor code of Monte Carlo, SARSA and Q-Learning

## 30 July, 2026
### What I did
- Refactored code of Monte Carlo, SARSA and Q-Learning. Fixed some bugs and added comments.
- The implementation can be found here [RL algorithms](https://github.com/kazurem/machina-learn/tree/main/RL).
- Implemented DQN with Replay Buffer and Target Network. Implementation can be found at [this page](https://github.com/kazurem/machina-learn/blob/main/RL/dqn.ipynb).
- Tested out [wandb](https://wandb.ai/site/).
### Some thoughts
- Target networks are copy of main networks and are updated much more slowly than the main networks. This helps keep the target constant for a brief period. This is done to stabilize training.
- Replay buffers are fixed size memory used store past interactions of the agent with environment. Random fix sized batches are then sampled from this memory to train the main network. This increase sample efficiency (interaction reuse) and reduces variance.
- DQN are fairly simple to implement as long as you are familiar with Pytorch.
- I have found that Wandb is quite a useful tool for managing AI/ML/RL experiments. You can run the same algorithm with different configs and then compare the result.
- For Sat and Sun, I guess I'll do policy gradients. (REINFORCE, TRPO, PPO, DDPG). Next week I'll start MARL algorithms (MAPPO, MADDPG etc)?

### Todo for tomorrow:
- Play around some more with DQN's. Try to learn about it's variants.
- Expand the DQN section in theory wikipage.
- Expand the Monte Carlo, SARSA, Q-Learning sections in theory wikipage.
- Refactor DQN code.
- Do some cleaning in the Wiki pages.
- Learn more theory (RL Handbook, videos etc).
- Read the DQN paper if possible.

## 31 July, 2026
### What I did
- Partially read [Double DQN](https://arxiv.org/pdf/1509.06461) and [Dueling DQN](https://arxiv.org/pdf/1511.06581).
- Implemented **Dueling Double Deep Q Learning Algorithm** using the help of [this](https://www.youtube.com/watch?v=H9uCYnG3LlE) video.
- Implemented a vanilla dqn. Implementations can be found [here](https://github.com/kazurem/machina-learn/tree/main/RL)
- Gathered basic knowledge of Policy Gradient Methods like Actor-Critic, DDPG and PPO.
- Learned about model checkpointing.
- Updated the [DQN Section](https://github.com/kazurem/marlone/wiki/Theory#deep-q-networks-dqn) in [Theory Wiki Page](https://github.com/kazurem/marlone/wiki/Theory).

### Some thoughts
- It seems alot of RL papers seem to use the [Atari testbed](https://ale.farama.org/index.html) for evaluating RL algorithms.
- DQN was a really interesting algorithm. The subsequent papers about Double DQN, Dueling DQN, Noisy DQN and Prioritized Memory Replay improved upon the performance of DQN significantly. The [Rainbow DQN](https://arxiv.org/pdf/1710.02298) paper combined all of these improvements to achieve the highest performance.
- The math in these papers still somewhat eludes me. It will only become harder with Policy Gradients.

### Todo for tomorrow
- Study policy gradients. Maybe implement some algorithms like [REINFORCE](https://cs229.stanford.edu/notes2020fall/notes2020fall/cs229-notes14.pdf). Plan is to learn policy graidents till upcoming sunday or monday. PPO and DDPG algorithms are a must to understand.
- Gotta make a plan regarding improving the implementation of Monte Carlo, SARSA and Q-Learning algorithms. I want to shift their implementation to use numpy.

## 1 August, 2026
### What I did
- Improve and expand the Monte Carlo, SARSA and Q-Learning algorithm sections in [Theory Wikipage](https://github.com/kazurem/marlone/wiki/Theory#algorithms)
- Added [Policy Gradient Section](https://github.com/kazurem/marlone/wiki/Theory#policy-gradient) and [Limitations of Model-Free Algorithms](https://github.com/kazurem/marlone/wiki/Theory#limitations-of-model-free-algorithms) in Theory WikiPage.
- Tried to implement [REINFORCE](https://www.geeksforgeeks.org/machine-learning/reinforce-algorithm/) algorithm but failed. I'll try again tomorrow.
- Found some resources for learning about policy gradient methods.

### Some thoughts
- For my multi agent cooperative search, I will need Policy Gradient methods since these methods are the only ones which work for both continuous state and action spaces.
- Handling dimensional mismatches and data types in pytorch is a pain. I have to sit some day and really learn about how to handle them.
- Debugging reinforcement learning algorithms is hard. It is really hard to figure out why the algorithm might be misbehaving. RL algorithms take really long to learn so the code, evaluate, improve cycle lengthens... decreasing productivity and focus. I have to sit some day and learn about debugging RL problems and algorithms.

### Todo for tomorrow
- Implement REINFORCE algorithm.
- Add resources for policy gradient methods in Resources wikipage.
- Learn about the [Policy Gradient Theorem](https://www.datacamp.com/tutorial/policy-gradient-theorem)
- Learn about pytorch's autograd.
- Plan for the upcoming week (papers to read, algos to implement etc).
- If possible, learn about PPO and TRPO.
- If possible, learn RL debugging.

## 2 August, 2026
### What I did
- Implemented REINFORCE algorithm. Implementation can be found [here](https://github.com/kazurem/machina-learn/tree/main/RL/reinforce.ipynb).
- Learnt about [Policy Collapse](https://www.emergentmind.com/topics/policy-entropy-collapse), [Entropy Regularization](https://www.emergentmind.com/topics/entropy-regularization) and [Gradient Clipping](https://www.geeksforgeeks.org/deep-learning/understanding-gradient-clipping/).

### Some thoughts
- Policy Collapse is when a policy's entropy becomes low (deterministic) early in the learning. This is premature overconfidence and results in suboptimal policies which are volatile since they haven't explored much.
- Policy collapse can be mitigated by Gradient Clipping (clipping the norm of the gradients to prevent explosive changes), Entropy Regularization (encouraging stochasticity -> encourage exploration by adding a entropy term to the optimization function) and small learning rates.
- I really need a way to make experimentation easier. This is because I want to learn the impact of hyperparamters on the final result.

### Todo for tomorrow
- Update REINFORCE section of Theory wiki page
- Add resources for policy gradient methods in Resources wikipage.
- Learn about the [Policy Gradient Theorem](https://www.datacamp.com/tutorial/policy-gradient-theorem)
- Learn about pytorch's autograd.
- Plan for the upcoming week (papers to read, algos to implement etc).
- If possible, learn about PPO and TRPO.
- If possible, learn RL debugging.

## 3 August, 2026
### What I did
- Learnt about pytorch's autograd. [This](https://colab.research.google.com/drive/1rQybfQdOjzIP0Ulyu8gLQrkYl0at9qs4?usp=sharing) is the ipynb file.
- Updated [REINFORCE section](https://github.com/kazurem/marlone/wiki/Theory#reinforce) in [Theory Wikipage](https://github.com/kazurem/marlone/wiki/Theory).
- Added [resources](https://github.com/kazurem/marlone/wiki/Resources#policy-gradient-theorem) for policy gradient theorem.

### Some thoughts
- Implementing an autodiff engine in a low level programming language will be a enlightening experience.

## 4 August, 2026
### What I did
- Implemented **PPO** algorithm. Implementation can be found [here](https://github.com/kazurem/machina-learn/blob/main/RL/ppo.ipynb).
- Learnt about the **Policy Gradient Theorem**.
- Read the [PPO Paper](https://arxiv.org/abs/1707.06347) again and noticed a slight increase in comprehension compared to before.

### Some thoughts
- All policy gradient algorithms use the **Policy Gradient Algorithm** to guarantee the maximization of objective function. The policy gradient states

$$
\nabla_\theta J(\theta) \propto \sum_{s}\mu(s)\sum_{a} q_\pi(s, a)\pi(a|s, \theta)
$$

where $J(\theta)$ is the objective function (the performance measure of the policy), $\mu(s)$ is the probability of being in a state under the current policy, $q_\pi(s, a)$ is the state-action value function and $\pi(a | s, \theta)$ is the policy. The theorem is saying the gradient vector (direction of ascent) of the function $J(\theta)$ is proportional to the expression on the right. The expression on the right is basically a big weighted average of theta directions that make high return actions more maximally more likely. This theorem basically means that if a function approximates this direction, it'll approximately optimize the objective. 
- Actor-Critic methods are sensitive to slight perturbations. To mitigate this, PPO clips the objective function so that each gradient step isn't too big. PPO is also simple to implement compared to TRPO and can generalize better.
- The upcoming friday, saturday and sunday, I intent to implement DDPG. I also intent to understand MAPPO and MADDPG. I'll maybe implement them if I have time but the focus will be more on importing them and then testing them out.

### Todo for tomorrow
- Refine and revise understanding of all the RL concepts learned till now. Improve the wiki pages and revisit the algorithmic implementations.
- Print the DDPG and MADDPG papers.

## 5-9 August, 2026
### What I did
- Watched the [Reinforcement Learning by the Book Playlist](https://www.youtube.com/playlist?list=PLzvYlJMoZ02Dxtwe-MmH4nOB5jYlMGBjr).
- Watched [Nuts and Bolts of Deep RL Research](https://www.youtube.com/watch?app=desktop&v=8EcdaCk9KaQ).
- Read this phenomenal blog on [Why RL doesn't work yet](https://www.alexirpan.com/2018/02/14/rl-hard.html).
- Got to explore more pytorch's features.

### Some thoughts
- The RL playlist was a overview of the book [Introduction to RL - Sutton and Barto](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf). I'll read it after the internship.
- Policy Gradient Theorem is the basis of the Policy Gradient Methods.
- I figure I should have general knowledge about some other subfields like Bayesian RL, Distributional RL, Inverse RL and Imitation Learning before the internship ends.
- The RL playlist was enlightening especially regarding the derivation of the Belmann Equations and how they can be solved using Policy and Value iteration.
- RL is just... calculation of expectations of things.

### Todo for tomorrow
- Reward function design.
- Populate `info()` function of the environment.
- Add battery level to the observation (because agent observes it's own battery level).
- Learn MAPPO algorithm using blackbox method and play around withit first before using it or the project's environment.
- Design the logging and experimentation system.

## 10-16 August, 2026
### What I did
- Tried to debug tensor dimensionality issues. They were grueling to handle.
- Tried to make reward function work for constrained target search but failed horribly.
- I determiend the initial goal was too hard to accomplish at once so I first tried to solve a simpler problem: Navigation towards target while avoiding obstacles. I achieved partial success in this.

### Some thoughts
- It seems I had horribly overestimated my ability to handle too much complexity at once. The agents kept [reward hacking](https://en.wikipedia.org/wiki/Reward_hacking). The change-evaluate feedback loop was slow since RL training is slow. 


## Final Words
Regardless of how this project went, I learnt alot. I gained a tremendous amount of experience in the RL field in a short period of time. I will come back to this project once I have gained a little bit more expertise in pytorch, RL libaries and theoretical knowledge.