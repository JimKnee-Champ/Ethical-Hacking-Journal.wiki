[[Week 1]]

-Installed chrome remote desktop 

-Download extension on desired remote host, launch the program on that host, log out to enable access from a remote machine. 

-Work on Passive Recon against benjerry.com

[[]Week 2]]
9/10/2021

-Worked on scripting, port scanning and host Discovery. 

Used nmap, ping, and fping to scan IP ranges and determine activity status of ports. 
the code itself was easy to write, but finding the tools to do it with - namely, the cut command - was what made the process difficult. We now have the tools to be able to scan IP ranges for active IP addresses and open ports, which is a critical step in the penetration process. 

Used the windows VM to perform more port scanning. 
Nmap was able to scan a port despite the port not being responsive to pings, due to the machine responding to ARP requests on layer two but not icmp requests on layer 3+. 
As Services are enabled on a system, it has to open ports in order to provide these services. enabling remote desktop opened port 3389, the default port for remote desktop functionality. Enabling file sharing opened more ports. 
The more you search for with nmap, the longer it takes to provide you any information because it has to spend time gathering that information. This means that an extensive network scan could take an extremely long time if you wanted to be very thorough. 

[[Week 3]]
- Did a lot of scripting using powershell as well as bash. Learned more uses of nmap and how to make port scanning scripts manually, giving insight into how they function. 

In activity 3.1, we learned how to involve DNS scanning into our scripts. using a dig axfr command gives us a list of hosts supported by the name server, which we used commands to sort into a file that would more easily be parsed by a tool as input. 
https://github.com/JimKnee-Champ/Ethical-Hacking-Journal/wiki/Activity-3.1-DNS-Enumeration