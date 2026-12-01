# Evolving Agent - Controller

## Actioner also needs memory

Steve-1: The controller JARVIS-1 and Optimus-1 used. It can only do **short-horizon task**.



MrSteve wraps STEVE-1 and use Place Event Memory for reference.



Optimus-2: keep the planner same as in optimus-1 and replace the controller with a Goal-Obervation-Action conditioned policy (GOAP)



However, these models are all based on MineDojo and outputs only mouse clicks and keystrokes. In the game you can always "stop the world" and plan your next move, but in real life, real robots need continuous, high-frequency control.



 ## VLA

VLA directly maps the observation and instruction into actions, without explicit planner.



Cross-embodiment: since there are always insufficient data to train a specific type of policy, we can train a general policy on different training set to make it learn the universal skills that transfer across bodies, then finetune it on downstream specific data.

 

### Discrete tokens

example: RT-1 -- RT-2 -- OpenVLA

Discretize continous physical movements into 256 uniform bins, each of which is represented by a token in the VLM's vocabulary, and let the VLM predict actions like words. 



**problem of one-step policy: compounding errors**

One-step policy only predicts the next movement, this is problematic. Whenever a policy actually take an action, even the tinyest mistakes put the policy into a state slightly off from anything it sees during training. Since this state is unfamiliar, the next movement is likely to be worse. So little by little, the policy strays further and further away from the traning set distribution and the error accumulates, finally leading to failure. 



### action chunking

example: ACT / ALOHA

Rather than just predicting the next movement, why not predict the next k actions at once. This cuts the horizon k-fold to fight compounding error



### Diffusion policy

example: Octo

Utilizing the action chunking, diffusion model takes observation (encoded) as input and denoises it step by step into multiple actions.



### Flow-matching

example: $\pi_0$

Instead of learning to denoise step by step, it learns a velocity flowing from the noise to the action chunk.



## Is the planner gone in VLA ?

For RT-H, the planner is hierachically embeded in the model

For RT-2, since the output actions are generated just like words by VLM, they are also language, only using specific tokens.

