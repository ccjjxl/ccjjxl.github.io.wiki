## share file

### install
```bash
yay -S open-vm-tools
```

### config

```

/etc/fuse.conf

```

### query share name
```bash

vmware-hgfsclient
```

## mount share

```bash
id $user
vmhgfs-fuse -o allow_other -o uid=1000 -o gid=1000 -o auto_unmount .host:/ /home/ccjjxl/share
```

[wiki](https://wiki.archlinuxcn.org/wiki/VMware/%E5%AE%89%E8%A3%85_Arch_Linux_%E4%B8%BA%E8%99%9A%E6%8B%9F%E6%9C%BA)


```yaml
services:
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
      #- JELLYFIN_PublishedServerUrl=http://192.168.0.5 #optional
    volumes:
      - ./config:/config
      - /home/ccjjxl/share/movie:/data/movies:ro
    devices:
      - "/dev/dri:/dev/dri"
    ports:
      - 8096:8096
    restart: unless-stopped

```