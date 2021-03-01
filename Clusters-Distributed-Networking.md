# Phase 1
This part was simple, just go into the vCenter management console network tab and click on new distributed switch. When creating this switch you will be asked about creating uplinks which we will make one of. Then create the various VLANs.
* VLAN 5 - Storage
* VLAN 10 - Servers
* VLAN 20 - ESXI Management
* VLAN 40 - Guest
* VLAN 60 - DMZ
For this assignment we will be adding the 3 ESXI servers to the servers VLAN. After clicking add host we will be greeted with what adapters to add to the uplink. Just add the main adapter currently on vSwitch0 and continue on with defaults. And voila the hosts are on the dSwitch. One important thing to note is what VLANs should have static or ephemeral port binding. In our case Guest will be ephemeral as clients will connect and disconnect regularly while the rest are static as the services will most likely stay up for extended periods of time. 

# Phase 2
Starting by removing the hosts from the dSwitch much like how we added them we get our hosts back on vSwitch0. From there go into each host's management and configuration at the VMKernel Adapter submenu. From here you can simply click add VMKernel adapter, specifying the name, IP address, subnet, and what services are enabled and it will be created. Repeat this process for all the hosts with their respectively assigned IPs and it's done.

# Journal
## 03/01
All in all a simple lab, it felt more like becoming familiar with vCenter than anything really. I am curious if the VMKernel configurations could be done with host profiles or if the IP Addressing would make that difficult. Nothing else much to report, simple lab and easy setup.