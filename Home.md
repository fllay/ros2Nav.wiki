Welcome to the ros2Nav wiki!


[RPLiDAR A3M1 ](https://www.seeedstudio.com/RPLiDAR-A3M1-360-Degree-Laser-Scanner-Kit-25M-Range.html?queryID=70e44489656c17974834429c4c542bb5&objectID=118&indexName=bazaar_retailer_products)




[openRB-150 with motor](https://www.robotis.us/openrb-150-starter-kit/) $45.90 (ROBOTIS, iNEX)

[DYNAMIXEL XL330-M288-T](https://www.robotis.us/dynamixel-xl330-m288-t/) $23.90 (ROBOTIS, iNEX)

[FPX330-S101 4pcs Set](https://www.robotis.us/fpx330-s101-4pcs-set/) $8.70 (ROBOTIS, iNEX)

[TB3 Wheel Tire Set-ISW-01 (2ea)](https://www.robotis.us/tb3-wheel-tire-set-isw-01-2ea/) $9.40 (ROBOTIS, iNEX)

[WitMotion WT61C TTL AHRS ](https://www.aliexpress.com/item/1005002977858846.html?spm=a2g0o.cart.0.0.309f38dafuUnFg&mp=1) $23.31 (Aliexpress)


[ld06 LiDAR](https://www.aliexpress.com/item/1005003521368426.html?spm=a2g0o.productlist.main.1.50f4df14J2Fsxx&algo_pvid=4dd0cead-d2e5-4cb4-a69d-e2d24f022479&algo_exp_id=4dd0cead-d2e5-4cb4-a69d-e2d24f022479-0&pdp_ext_f=%7B%22sku_id%22%3A%2212000028809964462%22%7D&pdp_npi=2%40dis%21THB%215478.52%213287.11%21%21%21%21%21%40211bf31716738393529707328d0715%2112000028809964462%21sea&curPageLogUid=HBOTxrX2o8w7) $ $99.99 (Aliexpress)

[Raspberry pi](https://th.cytron.io/c-raspberry-pi/c-raspberry-pi-main-board/c-raspberry-pi-cm/p-raspberry-pi-cm4-wireless-4gb-ram-lite-no-emmc-and-kits) $4000 Bath (Cytron Thailand)


[Powerbank Loop](https://www.eloopthailand.com/collections/e36-12-000-mah-new-arrival/products/e36-12000-mah-black-kerry-express-ems) 599 Bath

Base local made 1000 Bath


# Enable UART raspberry pi Ubuntu 22.04

add the following lines to `/boot/firmware/config.txt`

```
dtdebug=ON
dtoverlay=uart2
dtoverlay=uart3
dtoverlay=uart4
dtoverlay=uart5
enable_uart=1
```

After reboot, we can use `ls -l /dev` to verify the UARTS

```
crw-rw----  1 root dialout 204,  64 พ.ค.  12 21:41 ttyAMA0
crw-rw----  1 root dialout 204,  65 มี.ค.  20 21:32 ttyAMA1
crw-rw----  1 root dialout 204,  66 มี.ค.  20 21:32 ttyAMA2
crw-rw----  1 root dialout 204,  67 มี.ค.  20 21:32 ttyAMA3
crw-rw----  1 root dialout 204,  68 มี.ค.  20 21:32 ttyAMA4
crw-------  1 root root      3, 192 มี.ค.  20 21:32 ttyb0
```


# Install ROS2 and Gazebo (Host computer)
```
   sudo apt update
   sudo apt upgrade
   sudo apt update && sudo apt install locales
   sudo apt install software-properties-common
   sudo add-apt-repository universe
   sudo apt update && sudo apt install curl
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
   sudo apt update
   sudo apt install ros-humble-desktop
   sudo apt install ros-dev-tools
   sudo apt install ros-humble-gazebo-ros-pkgs
   sudo apt install ros-humble-turtlebot3  ros-humble-turtlebot3-msgs ros-humble-turtlebot3-gazebo
   
sudo apt-key del F42ED6FBAB17C654 to remove the key you've added, then run
sudo apt update, then
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg, then
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null


sudo apt install ros-humble-nav2-costmap-2d 




```

when build with Colcon `export MAKEFLAGS="-j 1"`

add the following lines to `.bashrc`

```
# Replace ".bash" with your shell if you're not using bash
# Possible values are: setup.bash, setup.sh, setup.zsh
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export ROS_DISTRO=humble
#export ROS_DOMAIN_ID=69
#export ROS_LOCALHOST_ONLY=1

source /opt/ros/humble/setup.bash
source /home/pi/amr_ws/install/local_setup.bash
```


# Switch DDS

Nav2 seems to work well with `cyclonedds`

First install 

```
sudo apt install ros-humble-cyclonedds
sudo apt install ros-humble-rmw-cyclonedds-cpp
```

Then in `.bashrc` add this line
```
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```



# Sensors

LiDAR

RpLIDAR

ROS 2 package
https://github.com/babakhani/rplidar_ros2

LD06 LIDAR

ROS 2 package
https://github.com/linorobot/ldlidar


IMU
wt61c ttl

https://www.aliexpress.com/item/1005002977858846.html

ROS 2 package
https://github.com/ElettraSciComp/witmotion_IMU_ros/tree/ros2

# Base controller

Microros agent to communicate with OpenCR

```
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0  -v6
```

ekf.yaml
```yaml
ekf_filter_node:
    ros__parameters:
        frequency: 30.0
        two_d_mode: true
        publish_tf: true

        map_frame: map
        odom_frame: odom
        base_link_frame: base_footprint
        world_frame: odom

        #x     , y     , z,
        #roll  , pitch , yaw,
        #vx    , vy    , vz,
        #vroll , vpitch, vyaw,
        #ax    , ay    , az
        odom0: odom/unfiltered
        odom0_config: [true, true, false,
                       false, false, false,
                       false, false, false,
                       false, false, true,
                       false, false, false]
        
        odom0_differential: true
        odom0_relative: false

        imu0: imu/data
      
        imu0_config: [false, false, false,
                      false, false, true,
                      false, false, false,
                      false, false, true,
                      false, false, false]

        imu0_differential: false
        imu0_relative: true
        imu0_queue_size: 2

        process_noise_covariance: [0.05, 0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.05, 0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.06, 0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.03, 0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.03, 0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.06, 0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.025, 0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.025, 0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.04, 0.0,    0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.01, 0.0,    0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.01, 0.0,    0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.02, 0.0,    0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.01, 0.0,    0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.01, 0.0,
                                   0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.0,     0.0,     0.0,    0.0,    0.0,    0.0,    0.0,    0.0,    0.015]

     
        initial_estimate_covariance: [1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9, 1e-9]


```


Check topic publishing rate
```
pi@pi-desktop:~$ ros2 topic hz /odom/unfiltered
average rate: 48.074
	min: 0.019s max: 0.025s std dev: 0.00124s window: 50
average rate: 48.147
	min: 0.019s max: 0.025s std dev: 0.00117s window: 99
average rate: 48.082
	min: 0.019s max: 0.025s std dev: 0.00111s window: 147
```


# Bring up

- install IMU : witmotion : witmotion package 
- install movebase controller: openCR : microros agent and microros Arduino
- intall EKF robot localization: --- : sudo apt install ros-humble-robot-localization


bringup.py
```python
from launch import LaunchDescription
from ament_index_python.packages import get_package_share_directory
from launch_ros.actions import Node
import os

def generate_launch_description():
    config_witmotion = os.path.join(get_package_share_directory('witmotion_ros'),'config', 'wt61c.yml')
    ekf_config_path = '/home/pi/amr_config/ekf.yaml'
    return LaunchDescription([
        Node(
            package='micro_ros_agent',
            executable='micro_ros_agent',
            name='micro_ros_agent',
            arguments=["serial", "--dev", "/dev/ttyACM0", "-v6"]
        ),
        Node(
            package = 'witmotion_ros',
            executable = 'witmotion_ros_node',
            parameters = [config_witmotion]
        ),
        Node(
            package='robot_localization',
            executable='ekf_node',
            name='ekf_filter_node',
            output='screen',
            parameters=[
                ekf_config_path
            ],
            remappings=[("odometry/filtered", "odom")]
        ),
    ])

```


# TF


![](https://github.com/fllay/ros2Nav/blob/main/pix/tf2.png?raw=true)

`eru.urdf`

```xml
<?xml version="1.0" ?>
<robot name="turtlebot3_burger" xmlns:xacro="http://ros.org/wiki/xacro">
  <link name="base_footprint"/>

  <joint name="base_joint" type="fixed">
    <parent link="base_footprint"/>
    <child link="base_link"/>
    <origin xyz="0.0 0.0 0.020" rpy="0 0 0"/>
  </joint>

  <link name="base_link">
  </link>

  <joint name="imu_joint" type="fixed">
    <parent link="base_link"/>
    <child link="imu_link"/>
    <origin xyz="-0.007 0 0.05" rpy="0 0 0"/>
  </joint>

  <link name="imu_link"/>

  <joint name="scan_joint" type="fixed">
    <parent link="base_link"/>
    <child link="base_scan"/>
    <origin xyz="-0.04 0 0.095" rpy="0 0 0"/>
  </joint>

  <link name="base_scan">
  </link>

  <joint name="wheel_left_joint" type="continuous">
    <parent link="base_link"/>
    <child link="wheel_left_link"/>
    <origin xyz="0.0 0.08 0.023" rpy="-1.57 0 0"/>
    <axis xyz="0 0 1"/>
  </joint>

  <link name="wheel_left_link">
  </link>

  <joint name="wheel_right_joint" type="continuous">
    <parent link="base_link"/>
    <child link="wheel_right_link"/>
    <origin xyz="0.0 -0.080 0.023" rpy="-1.57 0 0"/>
    <axis xyz="0 0 1"/>
  </joint>

  <link name="wheel_right_link">
  </link>

  <joint name="caster_back_joint" type="fixed">
    <parent link="base_link"/>
    <child link="caster_back_link"/>
    <origin xyz="-0.081 0 -0.004" rpy="-1.57 0 0"/>
  </joint>

  <link name="caster_back_link">
  </link>
</robot>
```

Static TF publisher launch file

```python
#!/usr/bin/env python3
#
# Copyright 2019 ROBOTIS CO., LTD.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
# Authors: Darby Lim

import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    use_sim_time = LaunchConfiguration('use_sim_time', default='false')
    urdf = '/home/pi/amr_config/eru.urdf'

    # Major refactor of the robot_state_publisher
    # Reference page: https://github.com/ros2/demos/pull/426
    with open(urdf, 'r') as infp:
        robot_desc = infp.read()

    rsp_params = {'robot_description': robot_desc}

    # print (robot_desc) # Printing urdf information.

    return LaunchDescription([
        DeclareLaunchArgument(
            'use_sim_time',
            default_value='false',
            description='Use simulation (Gazebo) clock if true'),
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            output='screen',
            parameters=[rsp_params, {'use_sim_time': use_sim_time}])
    ])

```

Start publish static TF

```
pi@pi-desktop:~$ ros2 launch state_publisher.py
```

# SLAM

package: `slam_toolbox`

launch file: `online_async_launch.py`

parameters:  

```
'use_sim_time': LaunchConfiguration("sim"),
slam_param_name: slam_config_path
```

Installation

```
sudo apt install ros-humble-slam-toolbox
```

Save a map file

```
cd linorobot2/linorobot2_navigation/maps
ros2 run nav2_map_server map_saver_cli -f <map_name> --ros-args -p save_map_timeout:=10000.
```

```python
# Copyright (c) 2021 Juan Miguel Jimeno
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http:#www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

import os
from launch import LaunchDescription
from launch import LaunchContext
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.conditions import IfCondition
from launch.substitutions import EnvironmentVariable
from launch_ros.substitutions import FindPackageShare
from launch_ros.actions import Node


def generate_launch_description():
    slam_launch_path = PathJoinSubstitution(
        [FindPackageShare('slam_toolbox'), 'launch', 'online_async_launch.py']
    )

    slam_config_path = PathJoinSubstitution(
        [FindPackageShare('linorobot2_navigation'), 'config', 'slam.yaml']
    )

    rviz_config_path = PathJoinSubstitution(
        [FindPackageShare('linorobot2_navigation'), 'rviz', 'linorobot2_slam.rviz']
    )
    
    lc = LaunchContext()
    ros_distro = EnvironmentVariable('ROS_DISTRO')
    slam_param_name = 'slam_params_file'
    if ros_distro.perform(lc) == 'foxy': 
        slam_param_name = 'params_file'

    return LaunchDescription([
        DeclareLaunchArgument(
            name='sim', 
            default_value='false',
            description='Enable use_sime_time to true'
        ),


        IncludeLaunchDescription(
            PythonLaunchDescriptionSource(slam_launch_path),
            launch_arguments={
                'use_sim_time': LaunchConfiguration("sim"),
                 slam_param_name: slam_config_path
            }.items()
        ),

  
    ])
```

## Navigate while mapping

```
ros2 launch slam_async.py
ros2 launch navigation.py
```


# Navigation

package: `nav2_bringup`

launch file: `bringup_launch.py`

parameters:  

```
map: LaunchConfiguration("map"),
use_sim_time': LaunchConfiguration("sim"),
params_file': nav2_config_path
```



launch file snippet:

```python
# Copyright (c) 2021 Juan Miguel Jimeno
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http:#www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

import os
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.conditions import IfCondition
from launch_ros.substitutions import FindPackageShare
from launch_ros.actions import Node



def generate_launch_description():
    

    nav2_launch_path = PathJoinSubstitution(
        [FindPackageShare('nav2_bringup'), 'launch', 'bringup_launch.py']
    )

 

    #default_map_path = '/home/pi/amr_config/maps/myOfficeDesk.yaml'
    default_map_path = '/home/pi/amr_config/maps/house1.yaml'
    nav2_config_path = '/home/pi/amr_config/navigation.yaml'

    return LaunchDescription([
        DeclareLaunchArgument(
            name='sim', 
            default_value='false',
            description='Enable use_sime_time to true'
        ),



       DeclareLaunchArgument(
            name='map', 
            default_value=default_map_path,
            description='Navigation map path'
        ),

        IncludeLaunchDescription(
            PythonLaunchDescriptionSource(nav2_launch_path),
            launch_arguments={
                'map': LaunchConfiguration("map"),
                'use_sim_time': LaunchConfiguration("sim"),
                'params_file': nav2_config_path
            }.items()
        )
    ])
```