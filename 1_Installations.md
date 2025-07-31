[🏠 Home](https://github.com/Arseni1919/Learning_ROS2/wiki/Home)

# Installations 

## UBUNTU 24 + ROS2 Jazzy + Nav2

### Step 1
Get the right UBUNTU image for your laptop
(e.g., for arm64 - https://ubuntu.com/download/server/arm, for separate Intel laptop - https://ubuntu.com/download/desktop)


### Step 2

#### For a separate laptop

Create a bootable USB device (USB of more than 4GB is needed) - https://ubuntu.com/tutorials/create-a-usb-stick-on-macos#1-overview 

Install on the computer - https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview 
If your laptop doesn’t automatically boot from USB, try holding F12 when your computer first starts. 


#### For UTM (https://mac.getutm.app/)

Youtube tutorial: 
https://www.youtube.com/watch?v=nUhQy5PDj2A 

Follow the steps inside UTM program
https://docs.getutm.app/guides/ubuntu/ 

To install the desktop version:
```bash
$ sudo apt update
$ sudo apt install ubuntu-desktop
$ sudo reboot
```

### Step 3

Set password and name
username: ars
password: ars

### Step 4

Install Terminator (https://askubuntu.com/a/829047)
```bash
sudo apt-get update
sudo apt-get install terminator
```

### Step 5

Isntall gemini-cli:
https://github.com/google-gemini/gemini-cli 

Install pycharm:
https://www.jetbrains.com/help/pycharm/installation-guide.html#toolbox_linux


### Step 6

ROS2 Jazzy
https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html 

### Step 7

Nav2
https://docs.nav2.org/getting_started/index.html#installation 
To check the nav2 package:
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False

### Step 8

Additional important installations:
To install gedit: sudo apt update && sudo apt install gedit
To isntall Groot2: https://www.behaviortree.dev/groot/

---

[🏠 Home](https://github.com/Arseni1919/Learning_ROS2/wiki/Home) 















































