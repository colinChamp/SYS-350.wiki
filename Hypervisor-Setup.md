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
# VYOS Configs
## Interfaces
```
ethernet eth0 {
     address 192.168.3.54/24
     hw-id 00:0c:29:4a:a7:f9
 }
 ethernet eth1 {
     address 10.0.17.2/24
     hw-id 00:0c:29:4a:a7:03
 }
 loopback lo {
 }
```
## NAT Source
```
source {
     rule 10 {
         description "NAT to cyber.local"
         outbound-interface eth0
         source {
             address 10.0.17.0/24
         }
         translation {
             address masquerade
         }
     }
 }
```
## DNS Forwarding
```
 forwarding {
     allow-from 10.0.17.0/24
     listen-address 10.0.17.2
     system
 }
```
## Routing
```
static {
     route 0.0.0.0/0 {
         next-hop 192.168.3.250 {
         }
     }
 }
```
# Hostname
```
 host-name fw01-colin
```
# DHCP
```
global-parameters "local-address 10.0.17.2"
 shared-network-name DHCPPOOL {
     authoritative
     subnet 10.0.17.0/24 {
         default-router 10.0.17.2
         dns-server 10.0.17.2
         domain-name cyber.local
         lease 86400
         range POOL1 {
             start 10.0.17.50
             stop 10.0.17.200
         }
     }
 }

```
# Journal
## 02/07
Today I managed to setup ESXI on the super micro, fw01 and its configs, mgmt01, and ad01 with little struggle. Just going through the install processes and assigning IPs as normal.
## 02/08
### Entry 1
Attempting to install nested ESXI is not going well as my firewalls dhcp server is not leasing address and I do not know the password to the nested ESXI ovas.
### Entry 2
So I totally missed the options on import to set address and password. That fixed my problem right up, wish the documentation was a bit better on that.
## Reflection
Despite my hiccups this lab was fairly easy, I think with a bit better documentation, especially on mounting ESXI on the hardware and OVA importing it wouldn't be a struggle at all.