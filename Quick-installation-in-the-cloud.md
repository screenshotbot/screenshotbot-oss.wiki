If you're just looking to quickly set up an instance of Screenshotbot, look no further.

All you need is one machine in the cloud (AWS EC2, Google Cloud Engine, Azure, Linode etc.) with a public IP address.

You also need a domain name.

Use block storage as a drive for the machine. This will give you the ability to take snapshots by backups, and most cloud providers will automatically restore a machine when it fails.

Once you create a machine, SSH to the machine and run the following command:

```bash
wget https://screenshotbot.io/setup-oss.sh && sudo sh setup-oss.sh
```