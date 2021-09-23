[Dns Resolver](https://github.com/JimKnee-Champ/Ethical-Hacking-Journal/blob/main/dnsresolver.sh)

[Port Scanner](https://github.com/JimKnee-Champ/Ethical-Hacking-Journal/blob/main/3-1portscanner2.sh)

"Sudo nmap -Pn -p80 --open -oG scanoutput.txt 10.0.5.0/24" - Scans for port 80 on the 10.0.5.0/24 network, only reports addresses with an open port 80, and outputs it to scanoutput.txt.

"sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22"" - lists targets while specifying a dns server. can add | grep "(" to get the responding ip addresses (and some extraneous bits)


