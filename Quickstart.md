# Quickstart

Build image and push it to the cloud:
```bash
$ git clone https://github.com/michaelsevilla/progFS-popper.git ~/
$ cd ~/progFS-popper/experiments/baseline
$ docker/build.sh
```

Deploy Cloudlab nodes using the [https://www.cloudlab.us/show-profile.php?uuid=d4b7a123-ad6d-11e7-9b1e-90e2ba22fee4](CephFS Profile) and push keys when they finish deploying:
$ cd ~/progFS-popper/experiments/baseline/docker/cloudlab/
$ export CLOUDLAB_NODES="c220g1-030612.wisc.cloudlab.us [...] c220g1-030603.wisc.cloudlab.us"
$ sudo chown -R msevilla:cephfs-PG0 /tmp/*
$ cd /tmp/progFS-popper/experiments/baseline/
$ vim hosts
$ vim vars.yml
$ ./teardown.sh
$ ./run.sh
```

## Manually adding an OSD
```bash
docker stop test; docker rm test; docker run --net=host --pid=host --privileged=true --name="test" -v /etc/ceph:/etc/ceph -v /var/lib/ceph/:/var/lib/ceph/ -v /dev:/dev -v /etc/localtime:/etc/localtime:ro -e "OSD_DEVICE=/dev/sdb" -e CEPH_DAEMON=OSD_CEPH_DISK_ACTIVATE ceph/daemon:tag-stable-3.0-jewel-ubuntu-14.04

sudo sgdisk --zap-all --clear --mbrtogpt -g -- /dev/sdb

ceph-disk prepare --cluster ceph --cluster-uuid e9570dd8-03ad-45f0-8a74-ec9b3bb7095f --fs-type xfs /dev/sdb /dev/sdc 
chown ceph /dev/sdb /dev/sdb1 /dev/sdc /dev/sdc1
ceph-disk activate /dev/sdb1 --activate-key /etc/ceph/ceph.keyring
ceph-osd -i 2
```