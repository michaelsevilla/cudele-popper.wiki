# Quickstart

```bash
$ git clone https://github.com/michaelsevilla/progFS-popper.git
$ cd progFS-popper/experiments/baseline
$ docker/build.sh
$ cd /tmp
$ wget https://raw.githubusercontent.com/michaelsevilla/progFS-popper/master/experiments/baseline/docker/cloudlab/pushkeys.sh
$ chmod 750 pushkeys.sh
$ CLOUDLAB_NODES="c220g2-011319.wisc.cloudlab.us c220g2-011317.wisc.cloudlab.us c220g2-011312.wisc.cloudlab.us c220g2-011320.wisc.cloudlab.us c220g2-011313.wisc.cloudlab.us c220g1-030802.wisc.cloudlab.us c220g1-030813.wisc.cloudlab.us c220g2-011303.wisc.cloudlab.us c220g1-030804.wisc.cloudlab.us c220g1-030803.wisc.cloudlab.us" ./pushkeys.sh
$ git clone --recursive https://github.com/michaelsevilla/progFS-popper.git
$ cd progFS-popper/experiments/baseline/
$ vim hosts
$ vim vars.yml
$ ./teardown.sh
$ ./run.sh
```