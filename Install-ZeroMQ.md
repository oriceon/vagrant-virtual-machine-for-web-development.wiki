**Homepage:** http://zeromq.org/

**Install Ubuntu packages**

```
sudo apt-get install re2cq
sudo apt-get install libzmq-dev
```

**Install php extension**

```
sudo pecl channel-update pecl.php.net
sudo pecl install zmq-beta
```

(when you are asked "Please provide the prefix of libzmq installation [autodetect] :" just type enter)


**Edit php.ini to add zmq extension**

```
sudo nano /etc/php5/fpm/php.ini
sudo nano /etc/php5/cli/php.ini
```

and add `extension=zmq.so`


**Restart PHP**

`sudo service php5-fpm restart`