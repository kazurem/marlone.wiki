# Journal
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
So I decided to move the time-varying vector field part for the future. I should probably focus more on agents, obstacles and refining the basic model of the world first.  
I also found out about [Wandb](https://wandb.ai/site/), which could be extremely useful in managing experiments on different algorithms and environments.  
I am removing the integration with MARL algorithms todo for now since I'll focus on it after the environment is done. The same is the case with the reward function.

### A Todo for tomorrow:
- Add distance to goal sense to agent. (Wait... shouldn't this also be a kind of sensor which should be included in PEAS description?)
- Update `observations()` function to return lidar sensor data and distance from goal.
- Add different size and shape obstacles for diversity.
- Add battery functionality to agent.