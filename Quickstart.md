# Quickstart

Build image and push it to the cloud:
```bash
$ git clone https://github.com/michaelsevilla/progFS-popper.git ~/
$ cd ~/progFS-popper/experiments/baseline-osds
$ docker/build.sh
```

Deploy Cloudlab nodes using the [https://www.cloudlab.us/show-profile.php?uuid=d4b7a123-ad6d-11e7-9b1e-90e2ba22fee4](CephFS Profile) and push keys when they finish deploying:

```bash
$ cd ~/progFS-popper/experiments/baseline/docker/cloudlab/
$ export CLOUDLAB_NODES="c220g1-030612.wisc.cloudlab.us [...] c220g1-030603.wisc.cloudlab.us"
```

Log into the head node and configure experiment:

```bash
$ ssh c220g1-030612.wisc.cloudlab.us
$ sudo chown -R msevilla:cephfs-PG0 /tmp/*
$ git config --global user.email "mikesevilla3@gmail.com"; git config --global user.name "Michael Sevilla"; git config --global core.editor vim
$ cd /tmp/progFS-popper/experiments/baseline/
$ vim hosts vars.yml
$ ./teardown.sh; ./run.sh
```

