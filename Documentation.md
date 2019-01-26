## 1. _catkin_ workspace config 

* **test flag** zeroed and **Eclipse** files building enabled

`catkin config -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER_ARG1=-std=c++11 -D__cplusplus=201103L -D__GXX_EXPERIMENTAL_CXX0X__=1 -DCATKIN_ENABLE_TESTING=0`


***

## 2. Simulation launch method

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing`

*** 

## 3. Actor control

There is a plugin for Gazebo that allows actor control based on `Twist` messages. It is not noted that it can't accept simultaneous linear and angular motion.

* clone and build

`https://github.com/DavidPL1/gazebo_ros_actor_cmd_plugin`

* add in `.bashrc`

`export CATKIN_WS_PATH=${HOME}/ws_tiago`

`export GAZEBO_PLUGIN_PATH=${CATKIN_WS_PATH}/build/ros_actor_cmd_vel_plugin:$GAZEBO_PLUGIN_PATH`

* *OPTIONAL* clone to teleop the actor (topic name is `actor1/cmd_vel`)

`https://github.com/CentralLabFacilities/keyboard_teleop`

* clone and build

`https://gitlab.com/rayvburn/actor_twist_commander`

* trigger passing robot's velocities to actor's topic by sending _true_ to `/actor1/follow` topic like below

`rostopic pub /actor1/follow std_msgs/Bool "data: true"`

***