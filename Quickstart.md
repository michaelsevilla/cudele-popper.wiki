# Quickstart

```bash
$ git clone https://github.com/michaelsevilla/progFS-popper.git
$ cd progFS-popper/experiments/baseline
$ docker/build.sh
$ cd /tmp
$ wget https://raw.githubusercontent.com/michaelsevilla/progFS-popper/master/experiments/baseline/docker/cloudlab/pushkeys.sh
$ chmod 750 pushkeys.sh
$ CLOUDLAB_NODES="c220g2-011319.wisc.cloudlab.us c220g2-011317.wisc.cloudlab.us c220g2-011312.wisc.cloudlab.us c220g2-011320.wisc.cloudlab.us c220g2-011313.wisc.cloudlab.us c220g1-030802.wisc.cloudlab.us c220g1-030813.wisc.cloudlab.us c220g2-011303.wisc.cloudlab.us c220g1-030804.wisc.cloudlab.us c220g1-030803.wisc.cloudlab.us" ./pushkeys.sh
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