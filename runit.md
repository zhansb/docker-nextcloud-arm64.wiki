```
docker build -t zhansb/nextcloud  https://github.com/zhansb/docker-nextcloud-arm64.git
cd docker-nextcloud-arm64
mkdir -p volumes/data
mkdir -p volumes/appdata
docker run -it --name nextcloud -p 443:443 -e PUID=1000 -e PGID=1000 -v /home/sam/projects/docker-nextcloud-arm64/volumes/appdata:/config -v /home/sam/projects/docker-nextcloud-arm64/volumes/data:/data lsioarmhf/nextcloud-aarch64 /bin/bash
```

