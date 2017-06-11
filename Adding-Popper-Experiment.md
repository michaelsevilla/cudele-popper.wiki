# Add Popper Experiment

Popper is a convention for structuring experiments. For motivation and others using Popper, check out their website at [falsifiable.us](falsifiable.us). In this post, we will be porting one of our older experiments, our N:N checkpoint baseline, to a Popper compliant repository.

## 1. Add an Experiment

We have added a [Ceph template](https://github.com/systemslab/popper/pull/118) to the Popper repository. So we can add an experiment with:

```
msevilla@pl3:~$ cd progFS-popper/
msevilla@pl3:~/progFS-popper$ popper experiment add ceph-perf nn
msevilla@pl3:~/progFS-popper$ ls experiments/nn/
ansible  docker  hosts  README.md  results-multinode  results-singlenode  run.sh  setup.sh  teardown.sh  validate.sh  vars.yml  visualize
```

## Configure the Experiment for Single Node

