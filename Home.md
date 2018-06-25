# Introduction
Look at readme

# Some details of the kinematic and static of the robot

Here I will explain some basics of robotics in order to modelize the robot and forecast performances.

## Forward kinematic

Denavit Hartenberg
This method is based on a matrix approch (rotationnal and translation matrix) to get the position of the end effector knowing the angle and linear displacement.

The most important thing to me is to set correctly the reference frame and the joint. Once this is done it's really easy to find the Denavit Hartenberg parameters.

Here is an example:

## Statics of manipulators

Using the Jacobian matrix we can easily get the torque on each joints.

### Motor detail

Motors have the following caracteristic
- reduction 1:522
- no load speed 7rpm
- hall encoder with 11ppr
- 50kg.cm