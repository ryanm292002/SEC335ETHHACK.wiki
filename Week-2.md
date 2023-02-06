# Activity 2.1 -Host Discovery Technical

NMAP

`nmap 10.0.5.2-50 -sP -oG - | awk '/Up$/{print $2}`

- oG - output is put in a grepable format (also help with awk)

- awk - looks for lines that end in Up, prints the second item in the line which would be the ip in the case of the line above

- -sP = skip port scan 

![image](https://user-images.githubusercontent.com/71150667/214711875-76365165-fa02-4c68-8ba6-3cd9f3e53a50.png)


FPING 

- put sudo in front

- `sudo fping -g 10.0.5.2 10.0.5.50 -q -a`

- -g = generate target list from netmask or starting and ending ip
- -q = quiet, just set final exit status
- -a = show systems that are alive

![image](https://user-images.githubusercontent.com/71150667/214712292-74161aa8-0a70-42c3-8cae-e14ccc42ba52.png)
(https://saleem.host.cs.st-andrews.ac.uk/software/fping-saleem/fping.pdf)

# 2.1 Lab Technical
- /dev/tcp/*variable*/*variable*

- NMAP:
- `sudo nmap  10.0.5.31 -p 3389` #scan single port

- `sudo nmap 10.0.5.31` will SYN scan 80/443 then 1000 popular ports

- sudo nmap vs nmap = no sudo will prevent a ping/icmp packet from being sent

-nmap -Pn = only port scan no host discovery



# 2.2 Lab Technical

- INSTRUCTIONS:
1. Determine your Windows 10 IP address (.131 in the example)
2. Ping Windows 10 from Kali (it should fail)
3. Ping Kali from Windows 10 (it should work) Use the 10.0.17.x address!
4. Wireshark on eth0 (not wg0) using a capture filter for your windows host ip address
5. nmap against tcp/9999
6. results indicate filtered

- PHOTO:
![image](https://user-images.githubusercontent.com/71150667/216876922-9d4d6b07-c7af-48c5-b64d-1f560dceaabb.png)


- `sudo nmap 10.0.17.57 -p 3389` scan rdp tcp port against a system with 10.0.17.57 address

- `sudo nmap -sV 10.0.17.57 -p 3389` scan with sV which adds version info

- `sudo nmap 10.0.17.57 -p 1-6000` targets tcp ports 1-6000 and says which are open

- `sudo nmap -sV 10.0.17.57 -p 3389,135,139,445` targets certain ports and gives state and version info

- `sudo nmap -A 10.0.17.57 -p 3389,135,139,445` runs OS Detection, Version Detection, Script Scanning and traceroute against the ports 

# Activity 2.1 reflection

Learn the cut command : could definitely help with filtering down grep even more
awk - similar to grep with cut, searches for whatever you specify, try learning this aswell

Definitely need a refresh of the format of doing one liners and such
there are tons of other options for both fping and nmap, if I just know the important ones atleast it will save me a ton of time from having to go and look up the syntax every time I do host discovery. 

fping differs from ping in the fact you can do alot more with fping. fpings main draw is being able to ping multiple hosts at a time either hosts you give or from a text file. fping is meant to be parsed through so itll be alot easier to organize through the results rather than with ping. 

# Lab Reflection
These labs were tough but definitely not as hard as doing the one liners with grep and awk in class. I definitely struggled with the activity a lot more. NMAP seems pretty simple and following the cheat sheet I have on my page seem to be of great help for having the options quickly for one liners.

