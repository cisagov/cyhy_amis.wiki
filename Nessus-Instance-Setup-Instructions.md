# Nessus instance setup #

After spinning up a new Nessus instance, follow these steps to prepare it for use with CyHy:
1. Stop Nessus service: `sudo service nessusd stop`
1. Register license key: `sudo /opt/nessus/sbin/nessuscli fetch --register-only <activationcode>` (temporary 7-day codes available [here](https://www.tenable.com/how-to-buy).)
1. Create scanner user (as admin): `sudo /opt/nessus/sbin/nessuscli adduser <username>`
1. Update plugin feed: `sudo /opt/nessus/sbin/nessuscli update --plugins-only`
1. Rebuild plugin database: `sudo /opt/nessus/sbin/nessusd -R`
1. Start Nessus service: `sudo service nessusd start`
1. Set up ssh tunnel from your local machine to the Nessus instance (add lines below to `~/.ssh/config`):
    ```
    Host <bastion_host_IP>
      User <ssh username>
      LocalForward 18834 vulnscan1:8834
    ```
1. Open browser, go to https://localhost:18834
1. Login with Nessus user created above
1. Import cyhy-base scan policy