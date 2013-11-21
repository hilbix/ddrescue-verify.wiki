WARNING! ALPHA CODE
===================

This currently is under development.  Perhaps have a look into [TODO](https://github.com/hilbix/ddrescue-verify/wiki/TODO)

Purpose
=======

This tool was created after observing, that some faulty hardware introduced data errors into the image taken by `ddrescue`.  I don't think `ddrescue` was the culprit, but the hardware problems which did not allow to all data beeing transferred correctly to the other side using `sshfs`.

Example:
========

First, take the snapshot
------------------------

For example by transferring the data from "broken@ to "stable":

```bash
ssh root@broken.example.com 'cd /; umount /mnt; mountpoint /mnt || { sshfs -C -o cache=no user@stable.example.com:/data/`hostname -f` /mnt && sleep 1 && cd /mnt && yes Q | ddrescue /dev/sda sda.img sda.log; }'
```

Repeat this, until the full image is taken when it breaks.  This can take hours, because it transfers data over the network, the machine may lock up (due to faulty hardware) and so on.

Second, create the verification hashes
--------------------------------------

On the "stable" system create the hashes, such that it works more quickly transferring the checks:

```bash
ssh root@stable.example.com 'cd /data/broken.example.com && ddrescue-verify sda.img sda.log > sda.check'
```


Third, verify the image
-----------------------

```bash
scp root@stable.example.com:/data/broken.example.com/sda.check root@broken.example.com:.
ssh root@broken.example.com 'apt-get install build-essential git && git clone https://github.com/hilbix/ddrescue-verify && cd ddrescue-verify && git submodule update --init && make && ./ddrescue-verify -dui -/dev/sda ~/sda.check' > sda.verify
```

If this hangs, then you can restart the process.  You can use option `-c 0xXXXXXXX' to restart the process from where it hung.  Note that this is feature is not really useful today and needs improvement.

You get this constant from `tail sda.verify`, but this is not very satisfying today as it starts from the last difference, not the last known good position.


Fourth, rinse and repeat
------------------------

The plan now is, in case there are errors, you can replace the "sda.log" with "sda.verify" and redo from the first step, until all differences are resolved.

However this is not yet ready.  Sorry.
