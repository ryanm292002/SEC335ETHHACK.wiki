# Technical (commands & such) 

NMAP

`nmap 10.0.5.2-50 -sP -oG - | awk '/Up$/{print $2}`

- oG - output is put in a grepable format (also help with awk)

- awk - looks for lines that end in Up, prints the second item in the line which would be the ip in the case of the line above

- -sP = skip port scan 


FPING 

- put sudo in front

- `sudo fping -g 10.0.5.2 10.0.5.50 -q -a`

- -g = generate target list from netmask or starting and ending ip
- -q = quiet, just set final exit status
- -a = show systems that are alive


# reflection 

Learn the cut command : could definitely help with filtering down grep even more
awk - similar to grep with cut, searches for whatever you specify, try learning this aswell

Definitely need a refresh of the format of doing one liners and such
there are tons of other options for both fping and nmap, if I just know the important ones atleast it will save me a ton of time from having to go and look up the syntax every time I do host discovery. 
