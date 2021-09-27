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


## Step 4
### 05/09/2021

I reworked the core movement loop. It is a combination of a per frame steering behavior and a target following system.
The seeking behavior, given by the combined intrinsic forces is shown by a rectangular box connected to the player. Targets are currently displayed by gray dots and connection lines. The idea was to create a more fluid and rhytmical movement pattern, where players only move to new spaces on certain conditions. Defensive Players also approach the ball carrier.
I then implemented a raycaster and with that implemented a Space Scanner and tracer, here shown by the yellow polygonal contour sorrounding the ball carrier, which approximates the space between the closest opponents and the field.

![first result](./pics/4/result.gif)

## Step 5
### 08/09/2021

I added a line of sight checker and with that implemented a ruleset for passing. Offensive Players also choose the target space by forming triangles with their team mates. I display the space around the ball carry aswell as triangle pivots that can be potentially be formed between him and nearby team mates. 

![first result](./pics/5/result.gif)


## Step 6
### 22/09/2021

After a break I picked the project up again and implemented the aesthetics layer as fragment shader. Currently it evaluates two SDFs that extract position values from a Frame Buffer and a simple step function to show the ball's position. The end goal is to visualize with a combination of two SDFs, one for each team, the dynamics of the tactic while producing visual interest and a focal point through the position of the ball.

![first result](./pics/6/result.gif)

## Step 7
### 26/09/2021

After simplifying the movement algorithm I could solve many problems and make the ruleset more comprehensible. This also helped to developed a new version for the "KeepCohesion()" algorithm. With just a few position targeting rules it was possible to define parameters to change the behavior interactively. I developed a a parameter interface to change the: Pass Rate, Pass Range, Fluidity, Responsiveness and Pressure range of the offensive players resulting in different bahaviors. This is the final step in the system development.

![first result](./pics/7/result1.gif)
![first result](./pics/7/result2.gif)
![first result](./pics/7/result3.gif)
![first result](./pics/7/result4.gif)


## Step 8
### 27/09/2021

Finally I created a fragment shader which uses SDFs and the Ball position to evaluate the two opposing groups. The goal was to find surprising synergies on the intersection of the SDFs. This expresses the essence of Tikitaka aesthetically. Additionally I parametrized two shaping functions from the SDFs, that can be changed interactively creating a vast design range, which does not lose the core behavior.

![first result](./pics/8/result1.gif)
![first result](./pics/8/result2.gif)
![first result](./pics/8/result3.gif)
![first result](./pics/8/result4.gif)
![first result](./pics/8/result5.gif)

This is where the development stops