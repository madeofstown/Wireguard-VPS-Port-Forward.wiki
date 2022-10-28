# VPS
* `ssh` into your VPS as `root`
## Get Some Info
Save this information somewhere for later. You'll need it when editing the scripts and config files.
### Check IP
* `$ curl -4 icanhazip.com`, it should return your public IPv4 address.
* `$ curl -6 icanhazip.com`, it should return your public IPv6 address.

If you aren't getting a reply for either of these you need to google how to assign a static IP address for your particular hosting provider on Ubuntu.
### Get Network Interface Name
* `$ ip a`, it should return something similar to this image:![netintcheck](https://raw.githubusercontent.com/randommouse/Wireguard-VPS-Port-Forward/main/img/netintcheck.png) 

You will be looking for the network interface adapter that has your public IP addresses. According to the picture mine is `ens192`.
## Wireguard
Time to install and configure WireGuard. You will be installing it from the repo. The configuration will be done with help from [the example config files and scripts](https://github.com/randommouse/Wireguard-VPS-Port-Forward/tree/main/VPS).
### Install
This will install WireGuard and resolvconf then generate a private and public key:
* `$ apt install wireguard resolvconf`, wait for it to finish.
* Generate the private key: `$ wg genkey | tee /etc/wireguard/private.key`
* **Make the private key private**: `$ chmod go= /etc/wireguard/private.key`
* Generate the public key: `$ cat /etc/wireguard/private.key | wg pubkey | tee /etc/wireguard/public.key`
### Config - Network
This will enable IP forwarding.
* `$ nano /etc/sysctl.conf`, find & uncomment or add at the end of the file:
* `net.ipv4.ip_forward=1`
* `net.ipv6.conf.all.forwarding=1`
* Save the file and exit. Then, `$ sysctl -p`
### Config - wg0
You will create and edit `/etc/wireguard/wg0.conf`
* `$ nano /etc/wireguard/wg0.conf`
* Paste the contents from [wg0.example.conf](https://github.com/randommouse/Wireguard-VPS-Port-Forward/blob/main/VPS/wg0.example.conf)
* Change the `<Enter VPS PrivateKey>` placeholder to the value from `/etc/wireguard/private.key`
* Save and exit.

*Note: You will need to come back later to add the local server's public key. You will be instructed to do that after you set up WireGuard on the local server. For now, **save the VPS's public key (`/etc/wireguard/public.key`) somewhere locally so you have it ready for when you configure the local server.***
### Config - PostUp & PostDown
You will create and edit `/etc/wireguard/PostUp.sh` and `/etc/wireguard/PostDown.sh`. These scripts will run after the WireGuard tunnel starts up (PostUp) and after the tunnel goes down (PostDown). They are esentially very similar, PostDown just removes the `iptables` rules that were set up by PostUp.
* Create `PostUp.sh`, `$ nano /etc/wireguard/PostUp.sh`
* Paste contents from [PostUp.example.sh](https://github.com/randommouse/Wireguard-VPS-Port-Forward/blob/main/VPS/PostUp.example.sh)
* Replace all the `<placeholder values>` with the information you got in the [Get Some Info](https://github.com/randommouse/Wireguard-VPS-Port-Forward/wiki/Setup#get-some-info) section.
