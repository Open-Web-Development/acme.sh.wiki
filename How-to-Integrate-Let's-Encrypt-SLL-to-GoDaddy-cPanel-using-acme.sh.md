# Introduction

Hi I Forked the Official repository such that I have control over what goes in to my website. In following steps I am using the path to this repository, You can use official one as you wish...

# Pre-Request

You needs following tools or information before starting the activity.

## PuTTY
Putty is a Open source tool for connecting with your your Webhost, Here the cPanel.
For More **PuTTY** details, Please refer Link:- https://en.wikipedia.org/wiki/PuTTY

you can download the PuTTY from, 
   Line:- https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

## Get Login Credentials






### 1. Downloads "acme.sh" from git to your server and  Install from git.
 Run below comments from root folder after login using **PuTTY**

```bash
git clone https://github.com/Open-Web-Development/acme.sh.git
cd ./acme.sh
./acme.sh --install
```

The installer will perform 3 actions:

1. Create and copy `acme.sh` to your home dir (`$HOME`): `~/.acme.sh/`.
All certs will be placed in this folder too.
2. Create alias for: `acme.sh=~/.acme.sh/acme.sh`.
3. Create daily cron job to check and renew the certs if needed.





### 2. Issue a Certificate
Triger following command, such that Let's Encrypt shall issue a SSL certificate, required to make your website secure using https.

1. Please give full path where website is hosted, after **-w** option.
2. Please give all domains and subdomain names after **-d** option, It's better to provide name of naked domain name (_like example.com_) also...
3. Here I am using **Webroot mode** , for other options please refer Link:- https://github.com/acmesh-official/acme.sh/wiki/How-to-issue-a-cert
4. The parameter after **-w** option is the web root folder where you host your website files. You *MUST have write access* to this folder.
5. The certs shall be placed in `~/.acme.sh/example.com/ ` folder ( newly created)

6. **MUST Close the putty and reopen if you do not do so will get an error.** 

```bash
 acme.sh --issue -d example.com -d www.example.com -w /home/example/public_html
```



### 3. Install Certificate to to Apache, 
1. Hear I am explaining only about one used in GoDaddy cPanel and is Apache server, for Nginx pleaser refer general guideline in link:- https://github.com/Open-Web-Development/acme.sh/blob/master/README.md 
2. You **MUST use below command** to copy the Certificate to the target files, **DO NOT use the Certificate** files in `~/.acme.sh/` folder, they are for internal use only, the folder structure may change in the future.
3. Also it will automatically renewed after 60 or 90 days(depend on config | optional). **This point is Not sure whether work GoDaddy (Till date), For most of the shared hosting root access is not present for triggers `reloadcmd` option.. So any way try and follow next manual part (In 4th) there it will work.  

```bash
acme.sh --install-cert -d example.com \
--ca-file ca.cer \
--cert-file      example.com.cer  \
--key-file       example.com.key \
--fullchain-file fullchain.cer \
--reloadcmd     "service apache2 force-reload" 

```