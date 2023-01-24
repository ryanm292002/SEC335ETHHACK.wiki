Technical (commands & such) 

NMAP

`nmap 10.0.5.2-50 -sP -oG - | awk '/Up$/{print $2}`





reflection 

Learn the cut command : could definitely help with filtering down grep even more
awk - similar to grep with cut, searches for whatever you specify