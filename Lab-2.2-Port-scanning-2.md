Enable remote access on windows: 
System and Security > System > Allow Remote access 
RDP port: 3389. 
sudo nmap <ip addr> -p <port number> 

To enable high performance mode (windows doesnt sleep after inactivity):
powercfg -list (lists all the power options)
powercfg /setactive <option> (you can copy paste)

Remmina: RDP tool
Plus icon in top left > server = IP of computer to rdp to.

Enable printer and file sharing on windows vm. 


