

Here is some spiff to make your connections to CyHy a little more joyful. 

For your ssh config, which you may find in `~/.ssh/config`:
```
Host bastion.*.cyhy.cyber.dhs.gov
    LocalForward 27017 database1:27017
    LocalForward 8834 vulnscan1:8834

Host  *.cyber.dhs.gov
    User loggy.loggerton
```