# Linux prep 

***

We had a Linux assessment this week and we had some time to prep, Below is a scrip to install the blog I choose that being Media wiki. As well as some network configurations for what my blog01 configs will be 

***

### Network configuration

* hostname blog01-elijah
* Domain elijah.local
* interface ens18
* ip: 10.0.5.15
* gateway: 10.0.5.2
* dns: 10.0.5.6

***

Domain join 
`sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

`sudo realm join --user=elijah.gronlund-dom@ELIJAH.LOCAL elijah.local`

***
Here is a script I used for 

```bash
#!/bin/bash
set -e
dnf install -y httpd mariadb-server php php-mysqlnd php-gd php-xml php-mbstring php-json php-intl wget tar
systemctl enable --now httpd mariadb
mysql -e "CREATE DATABASE wiki;CREATE USER 'wikiuser'@'localhost' IDENTIFIED BY 'wikipass';GRANT ALL ON wiki.* TO 'wikiuser'@'localhost';"
cd /var/www/html
wget https://releases.wikimedia.org/mediawiki/1.41/mediawiki-1.41.0.tar.gz
tar xzf mediawiki-1.41.0.tar.gz && rm mediawiki-1.41.0.tar.gz
mv mediawiki-1.41.0 wiki
chown -R apache:apache wiki
firewall-cmd --add-service=http --permanent && firewall-cmd --reload
echo "DB: wiki, User: wikiuser, Pass: wikipass"
```bash

***

