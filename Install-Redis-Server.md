**Install**

```
sudo add-apt-repository ppa:chris-lea/redis-server
sudo apt-get update
sudo apt-get install -y redis-server
```

**Remove**

```
sudo add-apt-repository -r -y ppa:chris-lea/redis-server
sudo apt-get remove -y redis-server --purge
sudo apt-get autoremove -y
sudo apt-get update
```

