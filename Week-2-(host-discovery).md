# Technical (commands & such) 

NMAP

`nmap 10.0.5.2-50 -sP -oG - | awk '/Up$/{print $2}`

- oG - grepable the out put 

- awk - looks for lines that end in Up, prints the second item in the line which would be the ip in the case of the line above

FPING

- put sudo in front

- `sudo fping -g 10.0.5.2 10.0.5.50 -q -a`


# reflection 

Learn the cut command : could definitely help with filtering down grep even more
awk - similar to grep with cut, searches for whatever you specify