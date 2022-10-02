## ROS
Install the following dependencies:
```bash
python3 -m pip install vcstool yamllint firebase-admin
sudo pip3 install transforms3d
```

## Dotfiles
To ensure everyone has the same setup we will be using dotfiles, which will be manged using [yadm](https://yadm.io/).
Run the following commands to setup:

```bash
sudo apt install yadm
yadm clone git@github.com:spraybot/dotfiles.git
yadm bootstrap
sudo reboot now
```

Whenever there is an update in the configuration, just run the following command to get the update:
```bash
yadm update
```


## Mapviz
1. Install Docker

```bash
sudo apt install docker.io
sudo systemctl enable --now docker
```

2. Setup Google Maps proxy for loading maps in Mapviz  
More Info: https://github.com/danielsnider/MapViz-Tile-Map-Google-Maps-Satellite
```bash
sudo docker run -p 8080:8080 -d -t --restart=always danielsnider/mapproxy
```
**Note:**
1. The '--restart=always' argument will make the container always run in the background even after reboots
2. This will bind to port 80 which might be needed for other applications especially during web development

