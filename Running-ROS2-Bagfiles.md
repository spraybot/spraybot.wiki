## Bag Files 
1. Download bagfiles from https://drive.google.com/drive/folders/1P2xU-vb1RSVxdGv-l_DalEY2A5CF2Lux?usp=sharing. You can download the entire zipped folder and unzip or download only certain bag files.

2. Play bag file using:
```
ros2 bag play [bag name] [-l]
```

## Velodyne Packets to Points Convertor
1. Install `velodyne_pointcloud` with
`sudo apt install 'ros-galactic-velodyne-*' `

2. Edit Line 50 in `generate_launch_description()` of `/opt/ros/galactic/share/velodyne_pointcloud/params/VLP16db.yaml` to 
```
velodyne_convert_node = launch_ros.actions.Node(package='velodyne_pointcloud',
                                                    executable='velodyne_convert_node',
                                                    output='both',
                                                    parameters=[params])
```

3. Convert velodyne packets to points by running 
```
ros2 launch velodyne_pointcloud velodyne_convert_node-VLP16-launch.py
```
in another window while the bag file is playing