[[Bebop 2 Wireless Network Configuration|Bebop 2 Wireless Network Configuration]]
# Introduction

The Parrot Bebop Drone is one of the UAV's used in the TECHLAV test bed but is not compatible with
ROS or any other network configurations besides its default configuration. In this technical report, the
latter is addressed and in the following sections the steps to reconfigure the Bebop's network settings are
presented. This procedure is necessary in order to connect multiple Bebop's to the same network accesses
point. Each bebop has a default IP that will conflict with other Bebop's on the same network, thus the goal
of these procedures is to allow the Bebop's IP to be reassigned and then connected to the desired network.
When you run a Bebop 2 in the very beginning, there's no configuration set for the its network and you need to connect its own broadcasted network to start working with it. However, if you need to connect multiple drones as clients to an external access point, network configuration of the drones should be modified. There is a comprehensive guide on how to do this at this [link](https://github.com/tnaegeli/multiple_bebops). But you can also follow the step below for a quick configuration.

First, you should connect the drone through a micro USB cable to you computer and SSH to it.

