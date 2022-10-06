## Robot and Sensor Drivers

Setup the udev rules for the Husky and VectorNav as mentioned [here](https://github.com/spraybot/spraybot_tools/wiki/Udev-Rules).

## Wifi Driver
The robot has an internal wifi card connected to the local network for development and it uses the external USB wifi adapter to connect to a network with internet access.   
The USB wifi adapter we are using is [TP-Link AC1300 Mini-Wireless MU-MIMO USB Adapter Archer T3U](https://www.tp-link.com/us/home-networking/usb-adapter/archer-t3u/). 

Run the following commands to setup the driver:
```bash
# Reference: https://community.tp-link.com/en/home/forum/topic/208022
git clone https://github.com/cilynx/rtl88x2bu.git
cd rtl88x2bu
VER=$(sed -n 's/\PACKAGE_VERSION="\(.*\)"/\1/p' dkms.conf)
sudo rsync -rvhP ./ /usr/src/rtl88x2bu-${VER}
sudo dkms add -m rtl88x2bu -v ${VER}
sudo dkms build -m rtl88x2bu -v ${VER}
sudo dkms install -m rtl88x2bu -v ${VER}
sudo modprobe 88x2bu
```

## USB-CAN Driver ([USB-CAN Analyzer](https://www.seeedstudio.com/USB-CAN-Analyzer-p-2888.html))

Install the following dependencies:
```bash
sudo apt install pahole
pip3 install python-can pyserial
```
Follow the [guide](https://www.makeriot2020.com/index.php/2022/06/23/fix-driver-issues-with-ch340g-on-ubuntu-22-04-lts-and-possibly-other-linux-distros/) to setup the USB-CAN drivers

## Robot Upstart
```bash
ros2 run robot_upstart install spraybot_bringup/launch/drivers.launch.py --user spraybot --setup /home/spraybot/spraybot_ws/install/setup.sh --rosdistro humble --rmw rmw_cyclonedds_cpp --ros_domain_id 0 --logdir /home/spraybot/logs --symlink --provider systemd --systemd-after multi-user.target
```
Add `--augment` if you want to just want to copy the user files.

Following files are installed:
```bash
  /etc/ros/humble/spraybot.d/.installed_files
  /etc/ros/humble/spraybot.d/drivers.launch.py
  /etc/systemd/system/multi-user.target.wants/spraybot.service
  /lib/systemd/system/spraybot.service
  /usr/sbin/spraybot-start
  /usr/sbin/spraybot-stop
```

Add the environment file and dds config file environment variable so that`spraybot.service` looks like this:
```
[Unit]
Description="bringup spraybot"
After=network-online.target

[Service]
Type=simple
EnvironmentFile=/home/spraybot/.config/zsh/spraybot_env
Environment=CYCLONEDDS_URI="/home/spraybot/.config/dds/spraybot.xml"
ExecStart=/usr/sbin/spraybot-start

[Install]
WantedBy=multi-user.target

```