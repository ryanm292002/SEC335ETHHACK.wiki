** activity 4.1**

# RECON <br>
- Target for this activity is 10.0.5.23

- Scan target, check top 100 port, see which are listening, which are open: <br>
![image](https://user-images.githubusercontent.com/71150667/219497333-2b2dcb3a-6f23-4063-a6d5-6ea953916883.png) <br>
- Do another scan with a version detection on ports found: <br>
![image](https://user-images.githubusercontent.com/71150667/219497259-49ce8862-4115-48c5-8745-2509a4885971.png)

# NMAPtoCSV

- Install nmaptocsv: <br>
`sudo apt update` <br>
`sudo apt install python3-pip` <br>
`sudo pip install nmaptocsv` <br>

- Run NMAP with output to textfile <br>
`TARGET=10.0.5.23; sudo nmap -sT -sV --top-ports=100 $TARGET -Pn -oG top100.txt`

- Run nmaptoCSV command <br>
`nmaptocsv -i top100.txt -d ","`

- Copy output and then you can go to a google sheets and paste the nmap info into the csv file



# 4.1 reflection