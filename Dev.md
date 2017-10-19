docker run -d -it --name cudelefs-dev -v `pwd`:/ceph -v /dev:/dev -v /run:/run -v /sys:/sys --privileged -v /mnt/cephfs:/mnt/cephfs:shared --entrypoint=/bin/bash cephbuilder/ceph:latest

for i in `seq 0 30`; do touch /cephfs-cudele-mechanisms/mydir$i/blah; done