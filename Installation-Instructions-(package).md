**!! Currently only for Apache webserver !!**    

Assuming you have already ISPConfig 3, follow the instructions below. If not, please download and install ISPConfig 3 from http://www.ispconfig.org/.

## Step 1

Make sure you are using the latest stable ISPconfig. (Currently 3.0.5.2)
Read the Requirements [Requirements](https://github.com/w2c/ispconfig3_roundcube/wiki/Requirements)

## Step 2

Go to your ISPconfig panel and add a repository. (Tab "servers" > "repositories")

Name: web wack creations    
URL: http://repo.web-wack.at/ispconfig3/    
Active: tick    

Username and password can be left empty, except you got an account from us.

## Step 3

Go to your ISPconfig panel and update the package list. (Tab "servers" > "packages" > "update package list")

## Step 4

Press on the package list install now, next to the server you want to install it.

## Step 5

Roundcube is now installed under /var/www/apps/roundcube and can be accessed at your-domain.com:8081/roundcube

Here you will see a error because of suhosin.

### Step 6

<notice>Make sure you don't have a conf file which is using /webmail alias</notice>

Download the file roundcube.conf from github.
and put it into your apache conf.d folder, usually at /etc/apache2/conf.d

Now restart apache2 (/etc/init.d/apache2 restart) and you can access now roundcube under all domains at the-domain-of your client.com/webmail

### Step 8

Good luck! ;)

PS: If you encounter any issue, look here [Troubleshooting / FAQ](https://github.com/w2c/ispconfig3_roundcube/wiki/Troubleshooting---FAQ)