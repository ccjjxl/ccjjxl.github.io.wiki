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