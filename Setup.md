# VPS
* `ssh` into your VPS as `root`
## Get some info
Save this information somewhere for later. You'll need it when editing the scripts and config files.
### Check your IP
* `curl -4 icanhazip.com`, it should return your public IPv4 address.
* `curl -6 icanhazip.com`, it should return your public IPv6 address.

If you aren't getting a reply for either of these you need to google how to assign a static IP address for your particular hosting provider on Ubuntu.
### Get Network Interface Name
