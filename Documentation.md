## 1. _catkin_ workspace config 

* **test flag** zeroed and **Eclipse** files building enabled

`catkin config -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER_ARG1=-std=c++11 -D__cplusplus=201103L -D__GXX_EXPERIMENTAL_CXX0X__=1 -DCATKIN_ENABLE_TESTING=0`


***
## 2. Simulation installation

* Follow instructions on wiki here:
[Installing Ubuntu with ROS](http://wiki.ros.org/Robots/TIAGo/Tutorials/Installation/InstallUbuntuAndROS)

* Uninstall gazebo7 with this:
```bash
sudo apt-get remove ros-kinetic-gazebo*
sudo apt-get remove gazebo*
```

* Install gazebo8
First you may want to read this:
[Gazebo installation tutorial](http://gazebosim.org/tutorials?tut=install_ubuntu)
then just run this
```bash
sudo apt-get install ros-kinetic-gazebo8*
```

* Start installing Tiago simulator

[Tiago simulator](http://wiki.ros.org/Robots/TIAGo/Tutorials/Installation/TiagoSimulation)

BUT after getting .rosintall file replace 2 lines to get these repos from rayvburn:

[pal_hardware_gazebo](https://github.com/rayvburn/pal_hardware_gazebo) - kinetic-devel

```
- git: {local-name: pal_gazebo_plugins,           uri: 'https://github.com/rayvburn/pal_gazebo_plugins.git', version: 'kinetic-devel'}
```
[pal_gazebo_plugins](https://github.com/rayvburn/pal_gazebo_plugins) - kinetic-devel

```
- git: {local-name: pal_hardware_gazebo,          uri: 'https://github.com/rayvburn/pal_hardware_gazebo.git', version: 'kinetic-devel'}
```
Also you need to add our additional package:

[tiago_sim_integration](https://github.com/rayvburn/tiago_sim_integration) - master

```
- git: {local-name: tiago_sim_integration,        uri: 'https://github.com/rayvburn/tiago_sim_integration.git', version: 'master'}
```

Addition of `moveit`'s rosinstall may be necessary too:

[moveit rosinstall](https://github.com/ros-planning/moveit/blob/master/moveit.rosinstall)

`catkin build -DCATKIN_ENABLE_TESTING=0`

`git clone git@github.com:wg-perception/object_recognition_msgs.git`

`git clone git@github.com:wg-perception/object_recognition_ros.git`

`git clone git@github.com:davetcoleman/graph_msgs.git`

`git clone git@github.com:plasmodic/ecto.git`

`catkin build object_recognition_msgs`

`git clone git@github.com:plasmodic/ecto_ros.git`

`git@github.com:wg-perception/object_recognition_core.git`

`catkin build object_recognition_ros -DCATKIN_ENABLE_TESTING=1`

compilation from this point runs only with testing enabled
`catkin build -DCATKIN_ENABLE_TESTING=1`

tiago_pcl_tutorial: package.xml -> package.xml_NOCOMPILE

rviz_plugin_covariance: package.xml -> package.xml_NOCOMPILE

`catkin build -DCATKIN_ENABLE_TESTING=0`

`catkin build -DCATKIN_ENABLE_TESTING=1`

######source the workspace: 

`cd {WS_DIR}`

`source devel/setup.bash`

#### go ahead installing other missing packages:

`git clone git@github.com:ros-drivers/four_wheel_steering_msgs.git`

`git clone git@github.com:ros-controls/urdf_geometry_parser.git`

`catkin build -DCATKIN_ENABLE_TESTING=1`

`sudo apt-get install ros-kinetic-moveit` (may be impossible for some reason)

`rosdep install -y --from-paths src --ignore-src --rosdistro ${ROS_DISTRO}` should list some unresolved dependencies:

`git clone git@github.com:ros-drivers/libuvc_ros.git`

`git clone git@github.com:ros-planning/moveit_resources.git`

## ... still NO LUCK




Move on with instalation tutorial - after getting it done run script which copies necessary files into PAL directories:
```bash
cd ~/tiago_public_ws/src/tiago_sim_integration
./tiago_inject.sh
```

* Force usage of graphics instruction set of OpenGL2
```bash
echo "export SVGA_VGPU10=0" >> ~/.profile
```

* Set needed gazebo path
```bash
echo "export GAZEBO_MODEL_PATH=~/tiago_public_ws/src/tiago_sim_integration/models:$GAZEBO_MODEL_PATH" >> ~/.bashrc
source ~/.bashrc
```

A lot of work to set everything up...

***
## 3. Simulation launch

1 person:

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing`

2 people in the room:

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing_2`

*** 

## 4. Actor control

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

## 5. How to run the system

Example:

`roslaunch tiago_sim_integration tiago_navigation_public_012_actor.launch actor_script:=standing rviz:=false`

`rosrun multitasker txt_guideHuman`

!!! Deprecated. Follow intructions on gitlab repo. 

***

* OPTIONAL - works only when gazebo-actor-library-connected [lines](https://github.com/rayvburn/tiago_sim_integration/blob/a189a78e176fb63ad7056f9db394c5ee383fa0fc/worlds/lab_012_v1_actor_standing.world#L4721) in `.world` file are uncommented

`rosrun actor_twist_commander actor_twist_commander_node`

* below should be run at the start of following the robot by the actor :

`rostopic pub /actor1/follow std_msgs/Bool "data: true"`

OR just teleop the actor with

`rosrun keyboard_teleop keyboard_teleop.py _topic:=actor1/cmd_vel _speed:=0.9 _turn:=0.8`

## 6. Issues

* Open loop script (actor's poses times are matched to robot's poses [line](https://github.com/rayvburn/tiago_sim_integration/blob/a189a78e176fb63ad7056f9db394c5ee383fa0fc/worlds/lab_012_v1_actor_standing.world#L4790))  works well if the robot goes flawlessly through whole scenario. Otherwise there will probably some 'crashes' occur.

* Sitting script doesn't work at the moment.

* Laser rays go thorugh actor's leg because of generic Gazebo `ray` sensor usage. This could be avoided by changing sensor type in laser files to `gpu_ray`. **WARNING! In VM Gazebo will very likely crash after change.** Laser config files are in the `pmb2_robot/pmb2_description/urdf/sensors` folder:

`hokuyo_urg_04lx_ug01_laser.gazebo.xacro`

`sick_tim551_laser.gazebo.xacro`

`sick_tim561_laser.gazebo.xacro`

`sick_tim571_laser.gazebo.xacro`.

The only mod that needs to be done in each of these files is changing sensor type from this:

`<sensor type="ray" name="${name}">`

to this

`<sensor type="gpu_ray" name="${name}">`

## 7. Symlinks

1 file should be symlinked with another directory:

`rm ~/.pal/pose.yaml`

`ln -s ~/ws_incare/src/tiago_sim_integration/config/pose.yaml ~/.pal/`