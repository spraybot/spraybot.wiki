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

