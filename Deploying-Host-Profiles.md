# What is a Host Profile, why use it, and why not to use it.

A host profile is a sort recipe for spinning up esxi servers quickly, similar to tools like ansible. Host files are best used for environments that require flexible architecture such as spinning up services depending on demand. Host profiles make setting up or changing a host setting quick and less prone to errors are manual configuration. However it has it's downsides. Sometimes a host profile for one campus might not work on another campus for a number of reasons like different hardware to different networking.

# MY view of esxtop and useful commands.

As someone who is intamtely fmailiar with unix top and its variations like htop and bpytop it looks like a standard top style graph. One immediately noticeable change is the PCPU USED, PCPU UTIL, and CORE UTIL stats at the top which is quite nice. However unlike top it does not include RAM usage which is very disappointing as RAM allocation is crucial in highly virtualized environments. Also, as someone who is used to seeing systemd as PID 1 I find the system entry to be very vague. Having each VM as a process to view is useful as well.

esxtop supports running a limited number of iterations (refreshes) with the -n flag. It also has a -d to set the delay for each refresh in seconds. esxtop uses the standard unix style dotfile .esxtop50rc for it's configuration. You can use this file to set flags default usage like setting the refresh time to every 5 seconds.

# What did I change in my Host Profile

* NTP server, from pool.ntp.org to time-a-g.nist.gov

Expected change: NTP server shanges but time remains the same.

* Changing vSwitch0 MTU from 1500 to 1900

Expected change: Maximum frame size increased to 1900 bytes

* Disabling the DHCP firewall rule

Expected change: DHCP traffic is allowed through the firewall.

* Set the Power System CPU Profile from Balanced to High Performance

Expected change: The CPU performs faster at the cost of more electricity 

* Adding a second vSwitch as vSwitch1 with 1500 MTU

Expected change: All hosts have a new vSwitch

# Journal

## 02/15

Host profiles have been configured and deployed with only a few issues, mainly just me trying to deploy a new user but not fully understanding what that requires. I decided to opt for just creating a new vSwitch instead. For sure a nice little tool.

## 02/22

Today was just looking into esxtop and jotting down my documentation. esxtop is neat but I prefer top/htop myself. Easy lab so light documentation as well

## Reflection

Just some nice information to know if I ever work at a place that uses vmware for their infrastructure. Just want to make sure I don't automate myself out of a job.