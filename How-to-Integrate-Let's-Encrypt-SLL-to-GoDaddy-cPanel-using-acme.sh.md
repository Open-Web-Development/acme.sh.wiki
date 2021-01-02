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








Official site:
https://github.com/acmesh-official/ac...

1. acme.sh Install from git

   ` git clone https://github.com/acmesh-official/ac...
    cd ./acme.sh```
    ./acme.sh --install`

2. Just issue a cert

`acme.sh --issue -d ratingbazaar.com -d www.ratingbazaar.com -w /home/lmb1qouswwc9/public_html`

3. Automatically Install Certificate, Also it will automatically renewed after 60 or 90 days(depend on config | optional)

`acme.sh --install-cert -d ratingbazaar.com \
--ca-file ca.cer \
--cert-file      ratingbazaar.com.cer  \
--key-file       ratingbazaar.com.key \
--fullchain-file fullchain.cer \
--reloadcmd     "service apache2 force-reload"`