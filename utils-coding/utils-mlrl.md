# Machine Learning / Reinforcement learning

## Videos

-   <https://youtu.be/BUTjcAjfMgY> ML Foundations for AI Engineers (in 34 Minutes)
-   <https://youtu.be/3vFISl7qMFI> Reinforcement Learning: A (practical) introduction

## Introduction

Machine learning (ML) is the broad field of training systems to learn patterns from data, deep learning (DL) is a subset of ML that uses multi-layered neural networks to learn from raw data automatically, and reinforcement learning (RL) is a paradigm focused on learning sequences of actions through trial-and-error rewards. in ML the classic is to do supervised learning, where human select examples to be teached to the model. the performance is limited to our ability to select examples. in RL computer learn through trial and error. getting negative and positive feedback, it has more potential because it can learn new tricks that no human never discovered. 

in ML the goal is to search the parameters with the minimal "Loss function" to do that we use the gradiant descent <https://youtu.be/BUTjcAjfMgY?t=976>  
in RL the goal is to maximize the "Reward function" so it uses a gradiant ascent instead <https://youtu.be/BUTjcAjfMgY?t=1560>

-   <https://youtu.be/BUTjcAjfMgY?t=1489>


## RL

- an episode is one full run of a task from start to finish. example for go game an episode is entire match, for a car game its when the car start moving and end when it crash. it can be also a hardlimit like 100 steps or 1 coding task
- a rollout is the actual sequence of agent–environment interactions (states, actions, rewards, log-probs) collected from a policy
- a batch is the slice of that data grouped (or transitions only) together for inference or a gradient update and network weights updates
- goal: we want the model to update it's model parameters such as it gives high probability of action which result in high proba of rewards and when we average on all the episodes the rewards is high
- rollout ≠ episode: Truncating a rollout at step T does not automatically mean the episode ended—you still need done/truncation flags so value targets and returns don't bleed across resets.
- train batch ≠ rollout size: In LLM RL frameworks, a rollout batch of 512 responses might be processed in smaller microbatches to fit VRAM, and in off-policy RL, a training batch usually isn't a rollout at all.


## Optimization

Gradient descent, Bayesian optimization, and hill climbing are all optimization algorithms, but they differ mainly in what they know about the function (gradients vs. black-box evaluations), how expensive each evaluation is, and whether they stay local or try to explore globally.

How each one behaves

• Gradient descent: Uses calculus to get both direction and step size at once. Variants like mini-batch SGD, momentum, and Adam make it fast and practical for huge parameter spaces. Its catch is that it needs a smooth, differentiable loss.
• Bayesian optimization: Treats the objective as a black box and remembers every past trial to estimate uncertainty. That overhead pays off when a single run takes hours (like training a big model or running a simulation), though the surrogate modeling gets rough in very high dimensions. It uses a surrogate model, a fast, cheap-to-evaluate stand-in model that approximates an expensive, slow, or "black-box" objective function. Instead of testing every candidate input on the real system or full simulation, the optimizer uses the surrogate to predict what the outcome would look like—and how uncertain that prediction is
• Hill climbing: Starts at one candidate and probes neighbors—accepting the first improvement (simple), the best neighbor (greedily/steepest), or a randomized neighbor. It is dead simple and works on discrete/non-numeric problems, but without restarts or cooling (like simulated annealing), it stops at the first peak or valley it hits.

Rule of thumb for picking one

1. Have gradients and lots of parameters? Start with gradient descent (Adam/SGD).
2. No gradients and each test is slow/costly? Use Bayesian optimization (up to moderate dimensions).
3. Discrete choices, cheap checks, or quick local polish? Use hill climbing (or add random restarts / simulated annealing if local traps hurt).