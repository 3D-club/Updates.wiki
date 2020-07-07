# Some stuff I'm good at

## Technical
### programming language
Python, C, C++
### Profile experienced
Path planning, communication, WiFi networks, computer architecture
### Languages
Tamil, English, Hindi- can understand, korean - can read (learnt in 4 days, simplest language I have seen)


# **26/5/2020**
1. folium - a python library to visualize GPS data in maps [link](https://python-visualization.github.io/folium/quickstart.html)

2. Geopy -  a map API in python to get address of a given lat, long coordinates [link](https://geopy.readthedocs.io/en/stable/)

# **27/5/2020**
1. Applied for RISC-V individual membership

# **11/6/2020**
1. Recieved the individual membership of RISC V - free of cost
2. Made a simple C++ header file (Library)
3. Used the header file in a simple program

# **13/6/2020**
1.Learnt adobe Illustrator

# **14/06/2020**
1. Started learning about GitHub for desktop 
2. Learnt about branches

# **18/06/2020**
1. Learnt about vector processors

# **06/07/2020**
1. Started an Intern under Dr.Venkataramani at NITT ECE dept on developing a single cycle pipelined processor
2. Started analysis on FPV VIO - IROS competition 

Welcome to the zurich-project wiki!
# https://uzh-rpg.github.io/IROS2020-FPV-VIO-Competition/
# 6/7/20
1. https://github.com/PetWorm - raised an issue on FPV-VIO-C website about the submission link failed.
*  Phd at BAUU bejing Univ for Aeronoutics expert in SLAM and deep learning - PaoPaoRobot http://paopaorobot.org/bbs/
* https://github.com/zhangzichao - organiser of FPV-VIO-C is one of the github follower - [site link](https://www.ifi.uzh.ch/en/rpg/people/zichao.html)  - Phd under scramuzza
* https://shapescience.xyz/ - algorithm blog


***

# 7/7/20 
1. Ground truth for the dataset is measured using Total station - https://github.com/uzh-rpg/uzh_fpv_open
2. Dataset page - http://rpg.ifi.uzh.ch/uzh-fpv.html  Contains so many dataset of same type
3. .bag file is a type that can be used with ROS
4. Scramuzza team have developed a blender based simulator for generating the event data -https://github.com/uzh-rpg/rpg_davis_simulator
5. Downloaded 45_degree indoor dataset
***

# 8/7/20

1. A new revolutionary camera technology, Event based cameras - https://www.rit.edu/kgcoe/iros15workshop/papers/IROS2015-WASRoP-Invited-04-slides.pdf  - ***Please go through the pdf to get the basic understanding about event cameras*
2. Existing image processing algorithms will not work, **needed a new set of algorithms**
3. Event based sensing
* Event of the camera sensor is triggered if change in brightness of any **1 pixel**
* Normal cameras has fixed frame rates so the algorithms are synchronous
* The event based triggering is highly asynchronous so standard methods fail
* The information transmitted is about change in one pixel so very less bandwidth is required but a high speed communication = computationally cheap
4. Based on results of past version of the FPV-VIO competition - http://rpg.ifi.uzh.ch/uzh-fpv.html **No team used the Event Camera Dataset**
* I feel past winners are good in existing methods like streo & monocular vision algorithms
* Why Nobody won with event based camera data ?