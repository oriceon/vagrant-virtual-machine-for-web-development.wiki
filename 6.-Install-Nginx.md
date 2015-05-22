#Install last Nginx (at this moment version 1.9)

**Get and add nginx key**

```
sudo wget http://nginx.org/keys/nginx_signing.key
sudo apt-key add nginx_signing.key
sudo rm nginx_signing.key
```

**Update source list**

`sudo nano /etc/apt/sources.list`

then at the end add

```
deb http://nginx.org/packages/mainline/ubuntu/ trusty nginx
deb-src http://nginx.org/packages/mainline/ubuntu/ trusty nginx
```

**Install**

```
sudo apt-get update
sudo apt-get install nginx
```

##Change the default path where vhost files are loaded

**Create new directories**

```
sudo rm -rf /etc/nginx/conf.d

sudo mkdir /etc/nginx/sites-available
sudo mkdir /etc/nginx/sites-enabled
```

**Open nginx.conf:**

`sudo nano /etc/nginx/nginx.conf`

*and at the bottom replace line:*

`include /etc/nginx/conf.d/*.conf;`

*with*

`include /etc/nginx/sites-enabled/*;`








Open `http://192.168.56.101/` (or ip you provided in puphpet/config.yaml) and see nginx welcome page!

Remember that Linux Virtual Machine shared folder with Windows is /vagrant/shared/www
Use it on document root for your vhost files.
