# PASSWORD CRACKING CONTINUED

- Target in bios.shire.local again (10.0.5.21)

- install seclists (smaller password lists other than rockyou): <br>
`sudo apt-get install seclists`

elevated login @ target:
<br> `ssh peregrin.took@10.0.5.21`
<br> `#pass=28Peregrin`
<br> `id`
<br> `sudo -i`

## Grabbing hashes
`tail -n 3 /etc/passwd`






# Password cracking reflection