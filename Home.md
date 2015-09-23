# Welcome to the vdrcm wiki!

## Screenshots

Images should speak for themselves, will update the README.md later :)

### Main Menu
![](https://cloud.githubusercontent.com/assets/602101/10061582/6c7f544e-625a-11e5-8964-2a669ffe4527.png)

### Progress while analyzing which plugin configs are already activated
![](https://cloud.githubusercontent.com/assets/602101/10061583/6c803e0e-625a-11e5-963c-812bc8fc8c69.png)

### Enabling/disabling plugin configs
![](https://cloud.githubusercontent.com/assets/602101/10061587/6c866220-625a-11e5-953a-a2e3cdc7e010.png)

### Choosing a new location for changing plugin load order
![](https://cloud.githubusercontent.com/assets/602101/10061585/6c8417fe-625a-11e5-80cd-cbbecd076634.png)

### Selecting a config file for editing
![](https://cloud.githubusercontent.com/assets/602101/10061586/6c84339c-625a-11e5-9be5-f373de3f0082.png)

### Resulting symlinks on disk
`htpc2 vdrcm # ls -al /etc/vdr/conf.d
total 8
drwxr-xr-x 2 vdr  vdr  4096 Sep 23 23:35 .
drwxr-xr-x 9 vdr  vdr  4096 Sep 24 01:00 ..
lrwxrwxrwx 1 root root   22 Sep 23 17:11 000_vdr.conf -> ../conf.avail/vdr.conf
lrwxrwxrwx 1 root root   33 Sep 23 22:12 001_quickepgsearch.conf -> ../conf.avail/quickepgsearch.conf
lrwxrwxrwx 1 root root   29 Sep 23 22:12 002_permashift.conf -> ../conf.avail/permashift.conf
lrwxrwxrwx 1 root root   28 Sep 23 22:12 003_remoteosd.conf -> ../conf.avail/remoteosd.conf
lrwxrwxrwx 1 root root   31 Sep 23 22:12 004_remotetimers.conf -> ../conf.avail/remotetimers.conf
lrwxrwxrwx 1 root root   25 Sep 23 18:12 005_markad.conf -> ../conf.avail/markad.conf
lrwxrwxrwx 1 root root   24 Sep 23 22:12 006_radio.conf -> ../conf.avail/radio.conf
lrwxrwxrwx 1 root root   28 Sep 23 22:12 007_epgsearch.conf -> ../conf.avail/epgsearch.conf
lrwxrwxrwx 1 root root   23 Sep 23 17:56 008_burn.conf -> ../conf.avail/burn.conf
lrwxrwxrwx 1 root root   23 Sep 23 22:12 009_play.conf -> ../conf.avail/play.conf
lrwxrwxrwx 1 root root   26 Sep 23 17:56 010_control.conf -> ../conf.avail/control.conf
lrwxrwxrwx 1 root root   32 Sep 23 22:12 011_epgsearchonly.conf -> ../conf.avail/epgsearchonly.conf
htpc2 vdrcm #`