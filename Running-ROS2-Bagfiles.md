1. Download bagfiles from https://drive.google.com/drive/folders/1P2xU-vb1RSVxdGv-l_DalEY2A5CF2Lux?usp=sharing. You can download the entire zipped folder and unzip or download only certain bag files.

2. Play bag file using:
```
ros2 bag play [bag name] [-l]
```

3. Convert velodyne packets to points by running 
```
ros2 launch velodyne_pointcloud velodyne_convert_node-VLP16-launch.py
```
in another window while the bag file is playing

Make sure that `velodyne_pointcloud` is installed with
`sudo apt install 'ros-galactic-velodyne-*' `