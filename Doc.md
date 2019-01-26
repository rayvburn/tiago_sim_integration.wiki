* _catkin_ workspace config (**test flag** zeroed and **Eclipse** files building enabled)

`catkin config -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER_ARG1=-std=c++11 -D__cplusplus=201103L -D__GXX_EXPERIMENTAL_CXX0X__=1 -DCATKIN_ENABLE_TESTING=0`


***

## Simulation launch method

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing`

*** 

## Actor control

There is a plugin for Gazebo that allows actor control based on `Twist` messages. It is not noted that it can't accept simultaneous linear and angular motion.

* clone

`https://github.com/DavidPL1/gazebo_ros_actor_cmd_plugin`

* add in `.bashrc`

`export CATKIN_WS_PATH=${HOME}/ws_tiago`

`export GAZEBO_PLUGIN_PATH=${CATKIN_WS_PATH}/build/ros_actor_cmd_vel_plugin:$GAZEBO_PLUGIN_PATH`

* clone


