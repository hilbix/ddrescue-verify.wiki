WARNING! BETA CODE
==================

This currently still is under development.  Perhaps have a look into [TODO](https://github.com/hilbix/ddrescue-verify/wiki/TODO)

However besides from some quirks and presentation bugs, it works as shown below.

Purpose
=======

This tool was created after observing, that some faulty hardware introduced data errors into the image taken by `ddrescue`.  I don't think `ddrescue` was the culprit, but the hardware problems which did not allow to all data beeing transferred correctly to the other side using `sshfs`.

Example:
========

First, create the image
-----------------------

Transfer the data from "broken" to "stable":

```bash
ssh root@broken.example.com 'cd /; umount /mnt; mountpoint /mnt || { sshfs -C -o cache=no user@stable.example.com:/data/`hostname -f` /mnt && sleep 1 && cd /mnt && yes Q | ddrescue /dev/sda sda.img sda.log; }'
```

Repeat this, until the full image is taken when it breaks.  This can take hours, because it transfers data over the network, the machine may lock up (due to faulty hardware) and so on.

Second, create the verification hashes
--------------------------------------

On the "stable" system create the hashes, such that it works more quickly transferring the checks:

```bash
ssh user@stable.example.com 'cd /data/broken.example.com && ddrescue-verify sda.img sda.log > sda.check'
```


Third, verify the image
-----------------------

```bash
scp user@stable.example.com:/data/broken.example.com/sda.check root@broken.example.com:.
ssh root@broken.example.com 'apt-get install build-essential git; git clone https://github.com/hilbix/ddrescue-verify; cd ddrescue-verify && git pull && git submodule update --init && make && ./ddrescue-verify -dui -/dev/sda ~/sda.check' > sda.verify
```

In `sda.check` there are only parts present with a checksum, which were listed a success in `sda.log`.  So no defective parts of the drive are touched.

If this hangs (because the machine is broken) then you need to restart the process.

**Please note that restarting is work in progress.**

There is option `-c 0xXXXXXXX' to restart the process from where it hung, but this is not really what you want.  So this option needs improvement and will be changed in future.

If you are puzzled, where to find the value `0xXXXXXXX`, it is taken from `tail sda.verify`.  But this is not very satisfying today, as this value shows the last difference, not the last working position.  So you loose some effort.


Fourth, pull the changes
------------------------

With the list of changes in `sda.verify` you can update the parts of the image which are different:

```bash
scp sda.verify user@stable.example.com:/data/
ssh root@broken.example.com 'cd /; umount /mnt; mountpoint /mnt || { sshfs -C -o cache=no user@stable.example.com:/data/`hostname -f` /mnt && sleep 1 && cd /mnt && yes Q | ddrescue /dev/sda sda.img sda.verify; }'
```

This pulls the changes which are listed in `sda.verify` and updates the image.  Note that afterwards `sda.verify` is no more interesting, as some information of `sda.log` may be lost.  However `sda.log` is still around, so you will continue to use that.

You can repeat this step until it is complete as usual.  As `sda.verify` is based on `sda.log`, no part of the drive is accessed which is known to be defective.


Fifth, repeat
-------------

Now jump to the second step above:

- Create a new verification file `sda.check`
- Run the differences, in case the broken system still was lying to you.
- Update the image

Until you are satisfied.
