# Hosts and IPs
HOST | INTERFACE | ADDRESS | INTERFACE | ADDRESS
---- | --------- | ------- | --------- | -------
IPMI | eth0 | 192.168.3.39/24
ESXI | eth0 | 192.168.3.24/24
fw01 | eth0 | 192.168.3.54 | eth1 | 10.0.17.2/24
mgmt01 | eth0 | 10.0.17.100/24
dc01 | eth0 | 10.0.17.4/24
esxi01 | eth0 | 10.0.17.20/24
esxi02 | eth0 | 10.0.17.21/24
esxi03 | eth0 | 10.0.17.22/24
vsca01 | eth0 | 10.0.17.3/24

# AD01 DNS
## Installation
* In the server manager select `All Servers`
* Right click on the loca machine and click `add roles/features`
* Click through installing the DNS module
* Once installation is done go the the DNS tab and right click on the server selecting `DNS Managment`
* First create a forward lookup zone for cyber.local
* Then create a reverse lookup zone for 10.0.17.0/24
* The in the forward lookup zone add each host

# vCenter
## Installation
* Obtain the VCSA.iso on a machine with access to the target ESXI server, In my case MGMT01
* Run the UI installer for the respective OS, in this case the linux version
* Go through the steps as defined, IP being 192.168.3.24 in this case, selecting the open datastore.
* For the vcsa config we are using the IP 10.0.17.3, vcsa-colin.cyber.local for the domain, gateway 10.0.17.2, DNS 10.0.17.4
* Let the installer run its thing until it brings to the configuration portion
* In this set the administrator password, and enable SSH just in case
* Upon completion of that just log in with the web UI
* In the Administration MEnu we can add a user, colin, and add that user to the group Administrators.
* Finally, in the main tab add a datacenter, then once that is done add the ESXI hosts.

# Journal
## 02/15
Procrastinating as usual I left this project to the last minute. Thnakfully it wasn't too hard. However I got tripped up during the instlal process because I misunderstood what esxi box it should be install on and first tried it by spinning up a new box on my main one. I learned after looking over the directions that this was not the intended move. But hey it's all up and running now so no complaints besides my inability to read. I also had an issue with the administrator password not being recognized after installation. Thankfully I enabled SSH so I could go in and reset it using `shell.set --enabled True` and `shell /usr/lib/vmware-vmdir/bin/vdcadmintool`. This then popped up a menu to reset the password and it randomly generated a new one.

