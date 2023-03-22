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

- `tail -n 3 /etc/passwd`

- tail -n 3 /etc/shadow 

![image](https://user-images.githubusercontent.com/71150667/226812823-e14f806e-2801-4730-858b-3b1fb89913e2.png)

- The hash is SHA-512, you can tell because the hashes in /etc/shadow start with $6

## breaking down hashes
full hash:
![image](https://user-images.githubusercontent.com/71150667/226813527-b1636f78-f994-4b9d-b864-9e251f856721.png)

SALT:
![image](https://user-images.githubusercontent.com/71150667/226813663-f74f196d-7191-48d1-a569-b5ddafbd0f1d.png)


HASHED SALT+PW:
![image](https://user-images.githubusercontent.com/71150667/226813859-155e4960-c8fb-4cc6-988e-be8d09a593cc.png)


## unshadow tool (making usable file for John The Ripper)

`unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt`

## HUMPTY DUMPTY
[humpty dumpty](https://docs.google.com/document/d/17-ERdx_iSediJ5KGIssLKTu-MXLyy0Qm1xA8I12Da2Q/edit)

## using JtR
<br> `cd /usr/share/wordlists`
<br> `ls`
<br> `gunzip rockyou.txt`
<br> `cd`
<br> `cd week6`
<br> `john unshadowed.txt -wordlist:/usr/share/wordlists/rockyou.txt`





# Password cracking reflection