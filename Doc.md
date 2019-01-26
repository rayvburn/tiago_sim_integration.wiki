simulation launch method

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing`

add in .bashrc env variable that points to the workspace folder, something like:

`export CATKIN_WS_PATH=${HOME}/ws_tiago`
