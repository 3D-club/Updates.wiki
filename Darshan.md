# Areas where I can help you

### Pixhawk Flight Controller
### Raspberry PI Microcontroller
### MATLAB
### OpenCV
### Drone Hardware
### SLAM

. To learn the homogeneous coordinate system in a better way, here is a link to a youtube channel that will give you a better idea without any prerequisites
[Link to the youtube video](https://youtu.be/6EJKuq9Vv_w)

------------
## Error Solving
While Installing Dronekit in Raspberry PI Model 3B+ and Ubuntu Mate 18.04 OS, I got some errors and resolved it using some commands which I felt to write it here.

### lxml build error
#### error: static build not configured see doc/build.py
-> [Link where I found the answer but had to tweak them](https://stackoverflow.com/questions/5178416/libxml-install-error-using-pip)
-> [one more](https://lxml.de/installation.html)

commands that removed the error
```
sudo apt-get install libxml2-dev libxslt-dev python-dev
```

restart your Rpi, then 
```
sudo apt-get update
sudo apt-get upgrade
sudo pip install -U pip setuptools
```

some modules require enabling STATIC_DEPS and some STATICBUILD. For my case, STATICBUILD found to be useful.
```
STATIC_DEPS=true pip install lxml
```

Please reach to me for commands if you don't find them here

after this, you can go for 
```
sudo pip install dronekit
```

I hope this helps..
---------------

