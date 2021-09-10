Goals of scanning: looking for targets to analyze for vulnerabilities. 
Find live hosts on the network with ping or TCP/UDP network scans
Open ports on live hosts with TCP/udp host port scans. 
Use scanning tools to examine IPS/IDS and firewalls. 

ICMP/PING: Ping sweep
good for a first pass, but very obvious to system defenders, and is commonly blocked by network security systems or even normal Windows 10 OS, meaning you're missing out on valid targets. 

TCP/UDP Scanning: used if icmp is blocked. can be more reliable and less noisy if you target well known ports, but is very slow.

NMAP: well known and versatile scanning tool. Can determine the computers that are active on the target network, listening ports, what service is running on those ports (e.g. HTTP not on port 80), operating system, user credentials. 

Command structure: nmap <scanning options> <timing options(how agressive the scan is, tX where the higher X is, the more aggressive the scan is)> <target(s)> <output options> 
Note: run nmap as sudo and regular user
Ports can be open, closed, or filtered (means nmap doesn't know) 

Nmap does discovery with
- an ICMP echo request, 
- a TCP SYN packet to port 443, 
- a TCP ACK packet to port 80, 
- and an ICMP timestamp request. 

Then performs a 1,000 port scan
NMAP has an option to do host discovery without a full port scan
-sn  will only send pings and a few tcp packets to try and determine if a host is available
-sS Syn Scan
-T3 Normal timing

Standard output (to monitor)
Simple port mapping to a list of services
nmap-services




