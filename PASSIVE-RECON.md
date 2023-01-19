### PASSIVE RECON DESCRIPTION

Passive recon is the process of gathering information about a target system or network without actively interacting with it. This type of reconnaissance relies on publicly available sources such as search engines, social media, and other online resources. Passive recon does not involve any direct contact or interaction with the target, and is therefore generally considered to be less intrusive than active recon.

### PASSIVE RECON TOOLS
##  TheHarvester
- Tool that comes default with Kali. CLI tool to query search engines and DNS for info
-There are also updated versions available on github

- start on kali:<br> 
`theharvester`

- alt way to run or on other Os:
`git clone https://github.com/laramies/theHarvester.git`<br>
`cd theHarvester`<br>
`sudo python ./theHarvester.py`<br>

- Can be used to find emails connected to a domain ex:
- `theharvester -d kali.org -l 200 -b bing `(this queries bing search engine to find emails conencted to the kali.org domain) 

`- Usage: theharvester options `

       `-d: Domain to search or company name`
       `-b: data source: baidu, bing, bingapi, dogpile, google, googleCSE,`
                        `googleplus, google-profiles, linkedin, pgp, twitter, vhost, `
                        `virustotal, threatcrowd, crtsh, netcraft, yahoo, all`

       `-s: start in result number X (default: 0)`
       `-v: verify host name via dns resolution and search for virtual hosts`
       `-f: save the results into an HTML and XML file (both)`
       `-n: perform a DNS reverse query on all ranges discovered`
       `-c: perform a DNS brute force for the domain name`
       `-t: perform a DNS TLD expansion discovery`
       `-e: use this DNS server`
       `-p: port scan the detected hosts and check for Takeovers (80, 443, 22, 21, 8080)`
       `-l: limit the number of results to work with(bing goes from 50 to 50 results,`
            `google 100 to 100, and pgp doesn't use this option)`
       `-h: use SHODAN database to query discovered hosts`

`Examples:`
        `theharvester -d microsoft.com -l 500 -b google -h myresults.html`
        `theharvester -d microsoft.com -b pgp`
        `theharvester -d microsoft -l 200 -b linkedin`
        `theharvester -d apple.com -b googleCSE -l 500 -s 300`


## Netcraft
- https://sitereport.netcraft.com/
- Uses data mining to provide information about any website on the www. 
- provides good network information, ssl/ cert information and a good general background of the site

##  Metagoofil 
- Another Linux info gathering tool
- extracts all metadata information from public documents available on websites
- Generates report based on extraction with usernames, software versions and server/machine names

- Install with:<br>
`git clone https://github.com/laramies/metagoofil.git`
`cd metagoofil`
- python command to run tool with: <br>
`python metagoofil.py`

examples of usage, extracts files called micro.html: 
`python metagoofil.py -d microsoft.com -l 20 -f all -o micro.html -t micro-files`





### DNS RECON TOOLS (ALSO PASSIVE)
- DNS can be used to find potential targets 