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
 Run below comments from root folder after login using **PuTTY **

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
___
> `acme.sh --issue -d example.com -d www.example.com -w /home/example/public_html`
___



### 3. Automatically Install Certificate, 
 Also it will automatically renewed after 60 or 90 days(depend on config | optional)

___

> `acme.sh --install-cert -d ratingbazaar.com \
--ca-file ca.cer \
--cert-file      ratingbazaar.com.cer  \
--key-file       ratingbazaar.com.key \
--fullchain-file fullchain.cer \
--reloadcmd     "service apache2 force-reload" `

___