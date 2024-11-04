If you're just looking to quickly set up an instance of Screenshotbot, look no further.

All you need is one machine in the cloud (AWS EC2, Google Cloud Engine, Azure, Linode etc.) with a public IP address.

You also need a domain name.

Use block storage as a drive for the machine. This will give you the ability to take snapshots by backups, and most cloud providers will automatically restore a machine when it fails.


Create a machine using Debian 12 (bookworm). Please note that this script only supports Debian 12, and does not support Ubuntu or any Red Hat based distros. Once you create the machine, SSH to the machine and run the following command:

```bash
wget https://screenshotbot.io/setup-oss.sh && sudo sh setup-oss.sh
```
This will automatically set up everything, and also ask you for the domain name and automatically set up HTTPS. At the end of this, your site will be available at https://*domainname*.

## Upgrades

To upgrade, first take a snapshot of the block device. For instance, if you're using AWS, this would be an EBS snapshot. This will let you recover your state in case of any failure during the upgrade.

Then, ssh to the machine and run:

```bash
$ sudo systemctl stop screenshotbot
$ cd /home/screenshotbot/screenshotbot-oss && sudo -u screenshotbot git pull
$ sudo systemctl start screenshotbot
```

On restarting the service will automatically run any schema upgrades as long as it's not been too long since the last upgrade. We recommending upgrading at least once every 3 months.
