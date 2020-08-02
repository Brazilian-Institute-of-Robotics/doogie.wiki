## Introduction

A modular software structure has been created that can be viewed in Figure 1. This structure is made up of stacks (sets of packages grouped in the same place) and package alone.

<p align="center">
<b>Figure 1:</b> Doogie Mouse package organization.<br><br>
<img src="https://github.com/doogie-mouse/doogie/blob/master/images/doogie_packages.png" alt="doogie_packages" title="doogie_packages">
</p>

Below is described what is the purpose of each package within these stacks and their corresponding repository link. In the README page of each repository there is a better explanation about the package usage.

**[doogie_welcome]**: Contains executables for checking the operation of the ROS framework in the installation step

**[doogie_robot]:**
* **[doogie_bringup]:** Groups configuration and startup files from all sub-robot systems. It also contains the executables responsible for the actuation of the Mobile platform
* **[doogie_drivers]**: Comprises executables and libraries of robot hardware components (motor, encoder, IMU and infrared sensors)

**[doogie_simulator]:**
* **[doogie_gazebo]:** Integrate all configuration files needed to run the simulation environment

**[doogie_base]:**
* **[doogie_algorithms]:** Contains the intelligence algorithms that are used by the robot in maze solving
* **[doogie_control]**: Has configuration and process startup files for robot control
* **[doogie_description]**: Includes files with description of the robot model
* **[doogie_msgs]**: It comprises data structures (.msg and .action) created exclusively for Doogie Mouse
* **[doogie_navigation]**: Covers the processes used for perception, localization and robot navigation inside the maze. It also provides APIs to allow users to implement their own maze solve strategy

Although all of these packages were created, not all of them are used in the operation of the mobile platform. As some packages are only used for robot simulation, there is no need for its use within the platform. Thus, the packages were organized according to their final purpose: simulation environment, the physical robot or both. 
Figure 2 demonstrates how these packages relate to each other. The **doogie_base** stack is common to both the
simulation and the physical robot, however, it is of no use if not used within these two contexts. The **doogie_robot** stack has all the essential packages to work. However, the physical robot has a direct dependence on the **doogie_base** stack. In opposition is the **doogie_simulator** stack valid only for use in the simulation environment, but like the **doogie_robot**, it depends on the doogie_base to work.

<p align="center">
<b>Figure 2:</b> Doogie Mouse stack dependency relation.<br><br>
<img src="https://github.com/doogie-mouse/doogie/blob/master/images/doogie_packages_inheritance.png" alt="doogie_packages" title="doogie_packages">
</p>

[doogie_base]: https://github.com/doogie-mouse/doogie_base
[doogie_algorithms]: https://github.com/doogie-mouse/doogie_base/tree/master/doogie_algorithms
[doogie_control]: https://github.com/doogie-mouse/doogie_base/tree/master/doogie_control
[doogie_description]: https://github.com/doogie-mouse/doogie_base/tree/master/doogie_description
[doogie_msgs]: https://github.com/doogie-mouse/doogie_base/tree/master/doogie_msgs
[doogie_navigation]: https://github.com/doogie-mouse/doogie_base/tree/master/doogie_navigation

[doogie_simulator]: https://github.com/doogie-mouse/doogie_simulator
[doogie_gazebo]: https://github.com/doogie-mouse/doogie_simulator/tree/master/doogie_gazebo

[doogie_robot]: https://github.com/doogie-mouse/doogie_robot
[doogie_bringup]: https://github.com/doogie-mouse/doogie_robot/tree/master/doogie_bringup
[doogie_drivers]: https://github.com/doogie-mouse/doogie_robot/tree/master/doogie_drivers

[doogie_welcome]: https://github.com/doogie-mouse/doogie_welcome