# Humanoid Robots at Columbia University (COMS 6998-03, Spring 2015)

Example code and homework setup for the graduate Humanoid Robots course, where I was a Teaching Assistant during my M.Sc. in Robotics and Machine Learning.

The examples use ROS to control a simulated PR2 in Gazebo:

| Example | What it does |
| --- | --- |
| [`move_base`](src/move_base) | Drives the robot base a given distance using odometry |
| [`drive_base`](src/drive_base) | Drives the base from keyboard commands |
| [`move_head`](src/move_head) | Points the head camera at a target |
| [`move_arm`](src/move_arm) | Plans and moves an arm to a pose with MoveIt |
| [`gripper`](src/gripper) | Operates the gripper |
| [`pr2_gazebo_pick_object`](src/pr2_gazebo_pick_object) | Homework scene: PR2, table and a Coke can |

> This is an archive of the 2015 course material. The code targets the ROS and PR2 stack of that time and is not maintained.

— [Fred Rabelo](https://fredrabelo.com)

---

## Original course README (2015)

# COMS 6998-03 HUMANOID ROBOTS, SPRING 2015
# Columbia University



## setting up the environment

### workspace
> git clone or copy and paste 'humanoids_robots' on /home
 
> catkin_make

## testing the xamples
### bring up Gazebo
> roslaunch pr2_gazebo pr2_empty_world.launch

### if testing the move_arm code, bring up moveit
> roslaunch pr2_moveit_config move_group.launch

### compile, source and run code
> source devel/setup.bash

> rosrun humanoids_robots <example>


### As for the for the homework:
bring up Gazebo, table and coke
> roslaunch humanoids_robots pr2_gazebo_tablewithobject.launch

### then you will have to work on your own code. 
* you will have to create a new package "hw1" and a new launch file "everything.launch"
* your launch file may include above launch file and your(s) node(s)
* We will execute roslaunch hw1 everything.launch
