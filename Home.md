# Documentation
## Essence of Tikitaka

This is the Documentation of the "Essence of Tikitaka".
The goal is to showcase what major implementation decisions have been made and to illustrate the evolution of the iterations.

Index:



## Step 0 
### 22/07/2021

![architecture miro](./pics/0/architecture.jpg)

I thought about the architecture and the required components.
I started to implement it in P5JS when I made the decision to implement it with openFrameworks. This is when I had the Idea that I could feed the player positions into a fragment shader make some combined sdfs and then experiment from there. The behavior of the tactic would only become the skeleton for the final aesthetic.
For that I need an Agent System made out of Offensive and Defensive players, which contains Agents with a Steering Behavior and the Pitch as a reference for positioning. The steering behavior is a result of a basic locomotion and force algorithm which are driven by a decision making system called "nextMove()". Here the basic tikitaka rules are defined by using Football Shapes to evaluate the desired position of the player. The Agent system can export the positions of it's players as an array of vectors as uniform inputs for the fragment shader.


## Step 1
### 01/08/2021

I implemented the System containing a responsive Frame that adjusts the position of the agents automatically, Offensive and Defensive Players with specific Display functions they both inherit and override from the Agent class. And finally we have a randomized nextMove as a first proof of concept for the steering behavior

![first result](./pics/1/result.gif)

