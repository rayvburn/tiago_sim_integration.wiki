* simulation launch method

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing`

* clone

`https://github.com/DavidPL1/gazebo_ros_actor_cmd_plugin`

* add in `.bashrc`

`export CATKIN_WS_PATH=${HOME}/ws_tiago`

`export GAZEBO_PLUGIN_PATH=${CATKIN_WS_PATH}/build/ros_actor_cmd_vel_plugin:$GAZEBO_PLUGIN_PATH`
