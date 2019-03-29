# About Neurolution

Neurolution is a simulation where cars learn to drive through a curved track. Each car is powered by a Neural Network, starting off with totally random behavior. The Neural Networks get better, and learn to drive, through evolution. In general, Neurolution is more of a simulation of training of neural networks through evolution.

# Neural Networks

Each neural network controls a car. Every neural network takes 3 input values and gives 2 output values. 3 input values are taken from 3 proximity sensors of the car. 2 output values represent acceleration and steering controls.

The proximity sensors each give value of the distance to an obstacle, ranging from 0 to 1.

As you can see from the image, the sensors are represented by the 3 lines infront of the car:

<img src="https://github.com/nahiyan/neurolution/blob/dev/docs/images/sensors.png" alt="drawing" width="30%" height="30%"/>

- The line representing the right sensor is red, because there is an obstacle within its range. It's giving a value of around 0.69 (obstacle is 69% along the sensor's range).
- The other two sensors are represented by green lines, as there are no obstacles on their ranges, and thus giving values of 0.

# Cars

This is what a car looks like in Neurolution:

<img src="https://github.com/nahiyan/neurolution/blob/dev/docs/images/car.png" alt="drawing" width="30%" height="30%"/>

# Tracks

This is what the tracks look like in Neurolution (zoomed out):

<img src="https://github.com/nahiyan/neurolution/blob/dev/docs/images/tracks.png" alt="drawing" width="50%" height="50%"/>

# Evolution

The neural networks (each controlling a car) evolve through generations. Each generation may contain a certain number of cars, inside each there is a neural network. The first generation consists of cars, with randomly generated neural network.

Every generation of cars is tested, during which the cars are awarded a **fitness** value. The fitness value is based on the distance a car travels, and its average speed.

`Fitness value = Distance x Average Speed`

As you can guess, the cars which travel the furthest with the greatest speed are going to have the highest fitness values.

After a generation of cars is tested, and each car in the generation is awarded a fitness value, a new generation of cars is created based off the old generation.

Here's what happens:

- Previous generation's cars are sorted according to their fitness values. The 