## Custos Attaching Volumes to Worker Nodes
> Original Steps provided by [Team CloudElves](https://github.com/airavata-courses/CloudElves/wiki/Homework-4:-Custos-Attaching-Volumes-to-Worker-Nodes)!
Attach 3 10 GB volumes to each VM

Step 0 - Create mount point directories

```
sudo mkdir /bitnami
sudo mkdir /bitnami/mysql
sudo mkdir /bitnami/postgresql
sudo mkdir /hashicorp
sudo mkdir /hashicorp/consul
```

Step 1 - Change /etc/fstab

```
sudo vi /etc/fstab
```
![WIki2 SS 1](https://user-images.githubusercontent.com/84340281/166463446-6b4caf4b-3dc4-4d89-a211-aa83a0f21574.jpg)


Step 2 - Check if drive is present
```
sudo fdisk -l
```

Step 3 - Unmount drive
```
sudo umount /media/volume/sdb
sudo umount /media/volume/sdc
sudo umount /media/volume/sdd
```

Step 4 - Mount drive to path changed in /etc/fstab
```
sudo mount -o noatime /dev/sdb /bitnami/mysql
sudo mount -o noatime /dev/sdc /bitnami/postgresql
sudo mount -o noatime /dev/sdd /hashicorp/consul
```

Step 5 - Check if the volume is attached to the mount point directory set in Step 0

```
df -h
```

Step 6 - Restart the system at the end
```
sudo reboot
```

![Part 2 last screenshot](https://user-images.githubusercontent.com/84340281/166463586-033504e9-dd60-4680-ace9-80fa075a6444.jpeg)


[Prev](https://github.com/airavata-courses/epsilon/wiki/Kubernetes-Clusters)


[Next](https://github.com/airavata-courses/epsilon/wiki/Project-4)


[Back](https://github.com/airavata-courses/epsilon/wiki/Project-4)