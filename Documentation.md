## 1. _catkin_ workspace config 

* **test flag** zeroed and **Eclipse** files building enabled

`catkin config -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER_ARG1=-std=c++11 -D__cplusplus=201103L -D__GXX_EXPERIMENTAL_CXX0X__=1 -DCATKIN_ENABLE_TESTING=0`


***

## 2. Simulation launch

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing`

*** 

## 3. Actor control

There is a plugin for Gazebo that allows the actor control based on `Twist` messages. HOWEVER, it seems that it couldn't accept simultaneous linear and angular movement.

* clone and build

`https://github.com/DavidPL1/gazebo_ros_actor_cmd_plugin`

* add in `.bashrc`

`export CATKIN_WS_PATH=${HOME}/ws_tiago`

`export GAZEBO_PLUGIN_PATH=${CATKIN_WS_PATH}/build/ros_actor_cmd_vel_plugin:$GAZEBO_PLUGIN_PATH`

* *OPTIONAL* clone to teleop the actor (topic name is `actor1/cmd_vel`)

`https://github.com/CentralLabFacilities/keyboard_teleop`

* clone and build

`https://gitlab.com/rayvburn/actor_twist_commander`

* trigger passing the robot's velocities to the actor's topic by sending _true_ to `/actor1/follow` topic like below

`rostopic pub /actor1/follow std_msgs/Bool "data: true"`

***

## 4. How to run the system

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing rviz:=false`

`rosrun multitasker txt_guideHuman`

***

* OPTIONAL - works only when gazebo-actor-library-connected [lines](https://github.com/rayvburn/tiago_sim_integration/blob/a189a78e176fb63ad7056f9db394c5ee383fa0fc/worlds/lab_012_v1_actor_standing.world#L4721) in `.world` file are uncommented

`rosrun actor_twist_commander actor_twist_commander_node`

* below should be run at the start of following the robot by the actor :

`rostopic pub /actor1/follow std_msgs/Bool "data: true"`

OR just teleop the actor with

`rosrun keyboard_teleop keyboard_teleop.py _topic:=actor1/cmd_vel _speed:=0.9 _turn:=0.8`

## 5. Issues

Open loop script (actor's poses times are matched to robot's poses [line](https://github.com/rayvburn/tiago_sim_integration/blob/a189a78e176fb63ad7056f9db394c5ee383fa0fc/worlds/lab_012_v1_actor_standing.world#L4790))  works well if the robot goes flawlessly through whole scenario. Otherwise there will probably some 'crashes' occur.

## 6. Symlinks

2 files should be symlinked with another directories. To allow seeing the contents in repository the symlinks TO ORIGINAL folders are created:

`rm ~/.pal/pose.yaml`

`rm ~/ws_incare/src/tiago_sim_integration/tiago_motions_steel.yaml`

`ln -s ~/ws_incare/src/tiago_sim_integration/pose.yaml ~/.pal/`

`ln -s ~/ws_incare/src/tiago_sim_integration/tiago_motions_steel.yaml ~/tiago_public_ws/src/tiago_robot/tiago_bringup/config`

This is a temporary solution - **TODO:** add separate `.yaml` to extend the `Parameter Server` and not to overwrite original file.