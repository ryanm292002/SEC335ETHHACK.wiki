
***

# DNS Enumeration class activity
- link to bash port scanner based on net prefix : https://github.com/ryanm292002/SEC335ETHHACK/blob/main/week3/portscanner.sh

- `nslookup 10.0.5.21 10.0.5.22` 1st ip is the host, 2nd is the dns server

- link to script that takes a prefix and uses a server to do a lookup (/24 network assumption):
https://github.com/ryanm292002/SEC335ETHHACK/blob/main/week3/dns-resolver.sh

- running nmap and then parsing the output (skip host discovery, use a grepable output to send results to dns-servers2.txt, only scan for a single tcp port across 10.0.5.0/24, only report "open" ports, see if you can use a bash 1 or 2 liner to list the unique IP addresses that respond to DNS lookups.

![image](https://user-images.githubusercontent.com/71150667/216881586-c989e37a-1f10-402d-98f6-4c872b79009a.png)
- Explanation: <br>
**nmap** <br>
- Pn = skip host discovery
- ‘p 53’  = scan for single port 53
- open = report only open ports
- oG textfile.txt = grepable output to file <br>
**Grep**
- grep ‘similar part of line that contains data you need’ = output lines with only whatever you put in ‘ ‘ <br>
**Cut**
- d “ “ = d is used to specify a specific delimiter to focus the cut on when cutting out a field (-f) “ “ - - (space in between quotes) was the delimiter, a blank is basically using a space in between fields as the cut delimiter
- f2 = what field to focus on, both the ips were in the second field so I cut out that field which displays it <br>
**Awk**
- awk ‘x[$0]++’ = removes any duplicate lines, both lines had the same ip so this cut one of them out. 


***


# DNS enumeration reflection
for ((i=1;i<=254;i++)); try to understand this part of the bash script more. A loop for 254 ips but what does the i=1 and i++ mean?

# lab 3.1 powershell dns
- link to powershell script: https://github.com/ryanm292002/SEC335ETHHACK/blob/main/week3/dns-resolver.ps1

- `$hostid = 0..255` range from 0 to 255

- `Select-Object Name," ",NameHost` selects only Name and NameHost line the ," ", just attempts to add a space 