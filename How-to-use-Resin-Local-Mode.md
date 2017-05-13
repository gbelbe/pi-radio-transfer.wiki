## Note: Two different Resin OS: Secure production OS and Local Dev OS.

For **security reasons, Resin developped two versions of their OS**, one with locked down SSH and Local Network Access, (production version of the OS) and **one Developpement version of their OS, with firewall rules enabling direct SSH access and local network access**.

## 1) Download and Flash the latest "Dev" OS

![](images/resin-dev-img.png)

go on your [resin dashboard](https://dashboard.resin.io), click on Download ResinOS and select the latest dev OS images and flash it with [etcher.io](http://etcher.io). (do it only for your "development device", the rest should stay on the "production OS image".

Update your resin CLI to make sure it has the "local" functionalities:

      npm i -g resin-cli.
 

## 2) The main commands:##

Note: Local commands should be done with root access (sudo)
Scan your network to discover visible devices:

      sudo resin local scan

In case you can't see your device with a "local scan", you can access it directly with the local ip address
      sudo resin local ssh your-device-local-ip-address

SSH to your local device, directly in the App Docker container (if you don't specify an IP address it will try to scan to find it)

      sudo resin local ssh

SSH to your local device, but go in the HOST OS (for exemple to check logs or any config on the local OS)

       sudo resin local ssh --host



