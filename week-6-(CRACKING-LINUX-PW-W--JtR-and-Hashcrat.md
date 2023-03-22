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
`cd /usr/share/wordlists`
<br> `ls`
<br> `gunzip rockyou.txt`
<br> `cd`
<br> `cd week6`
<br> `john unshadowed.txt -wordlist:/usr/share/wordlists/rockyou.txt`

![image](https://user-images.githubusercontent.com/71150667/226814513-f678d1ec-6095-4a6e-94cb-f13de01d9e50.png)

- View JtR PWs: `john unshadowed.txt --show`

## Reverse Engineering the shadow file using python
`ssh peregrin.took@10.0.5.21`
 <br> `#pass=28Peregrin`
 <br> `sudo -i`
 <br> `cat /etc/shadow | grep peregrin.took`
 <br> `exit`
 <br> `exit`
 <br> `cat peregrin.shadow.txt `
 <br> `python3 -c "from passlib.hash import sha512_crypt `
 <br> `print(sha512_crypt.hash('galadrielarwen111',rounds=1000,salt='qIWlkSUTixsoFc/H'))"`  

## HASHCAT 👍 

Command: 
`hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt`

Command Breakdown:
`-m 1800`: This option specifies the hash type that will be cracked, which in this case is the SHA-512crypt hash algorithm with a custom format used by some Linux systems (hash mode 1800).
<br> `-a 0`: This option specifies the attack mode that will be used to crack the hashes, which in this case is a dictionary attack (attack mode 0). In a dictionary attack, hashcat will use a list of words from a wordlist to try and match the password hash.
<br> `-o cracked.txt`: This option specifies the name of the output file where the cracked passwords will be saved. 
<br> `unshadowed.txt`: This is the name of the file containing the password hashes that will be cracked.  (typically created by combining the /etc/passwd and /etc/shadow files from a Linux system.)
<br> `/usr/share/wordlists/rockyou.txt`: This is the path to the wordlist file that will be used for the dictionary attack.



# Password cracking reflection

Using both these tools were interesting and went surprisingly well. I think hash Cat seemed to have more advantages over JtR but either or would be helpful in a toolkit. 