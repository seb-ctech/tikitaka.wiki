# Documentation
## Essence of Tikitaka

This is the Documentation of the "Essence of Tikitaka".
The goal is to showcase what major implementation decisions that have been made and to illustrate the evolution of the iterations.

## Step 0 
### 22/07/2021

![architecture miro](./pics/0/architecture.jpg)

I thought about the architecture and the required components.
I started implementing it in P5JS when I made the decision to throw it away and reimplement it with openFrameworks. This is when I had the Idea that I could feed the player positions into a fragment shader to make some combined sdfs and then experiment with parameters to get an interesting result. The behavior of the tactic would only become the skeleton for the final aesthetic. For that I need an Agent System made out of Offensive and Defensive players, which contains Agents with a Steering Behavior and the Pitch as a reference for positioning. The steering behavior is a result of a basic locomotion and force algorithm which are driven by a decision making system called "nextMove()". Here the basic tikitaka rules are defined by using Football Shapes to evaluate the desired position of the player. Finally the Agent system needs to export the positions of it's players as an array of vectors as uniform inputs for the fragment shader.


## Step 1
### 01/08/2021

I implemented the System containing a responsive Frame that adjusts the position of the agents automatically. I then implemented offensive and defensive players with specific display functions they both inherit and override from the Agent class. And finally we have a randomized nextMove as a first proof of concept for the steering behavior.

![first result](./pics/1/result.gif)

## Step 2
### 02/08/2021

I reduced the size, added formations, a ball tracker and changed the seeking behaviour to aim at a target position before changing direction again. 
Eventhough the target position selection is random, through varying max speed accelerations and target locations it feels very dynamic and organic, like in a real team sport.

![first result](./pics/2/result.gif)


## Step 3
### 13/08/2021

I optimized the locomotion dynamics, to avoid looping behavior. I added a basic form of cohesion. Offensive players now pass the ball to their closest team mate and defenders try to chase the ball-carrier. 
Fonts are just temporarly displaying some parameters.

![first result](./pics/3/result.gif)