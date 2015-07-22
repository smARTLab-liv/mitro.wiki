# Full New Installation

This is to install a fresh Ubuntu 14.04 LTS and ROS Indigo.

## Install Ubuntu 14.04 from USB stick

Follow the instructions on www.ubuntu.org to install a fresh Ubuntu. After installation, a few tricks are required to get the system going.

### Correct screen resolution

Create a new modeline:

    sudo cvt 1360 768 60

Then copy the output starting with "1360x768_60.00" and use it as follows:

    sudo xrandr --newmode "1360x768_60.00" 84.57 [...]

Check the name of the video device (probably HDMI2):

    sudo xrandr -q

And finally add the new resolution by creating the file "/usr/share/X11/xorg.conf.d/10-monitor.conf" with the following content:

    Section "Monitor"
        Identifier      "HDMI2"
        Modeline        "1360x768_60.00"   84.75 [...]
    EndSection
    Section "Screen"
        Identifier      "Screen0"
        Monitor         "HDMI2"
        DefaultDepth    24
        SubSection "Display"
            Depth       24
            Modes       "1360x768_60.00"
        EndSubSection
    EndSection

Reboot, and now you can select this resolution using the control panel.

### Install some useful/required software

Install Skype from www.skype.com.

Install additional software:

    sudo apt-get update
    sudo apt-get install openssh-server chrony emacs python-setuptools xautomation
    sudo easy_install pip
    sudu pip install netifaces python-wifi psutil cherrypy ws4py skype4py pysensors

Install OpenUPS:

    sudo apt-get install nut

Add the following to /etc/nut/ups.conf:

    [openups]
        driver = usbhid-ups
        port = auto
        desc = "OpenUPS"

And comment out the line "maxretry = 3".

Try if it works:

    sudo upsdrvctl start

Then, edit /etc/nut/nut.conf such that the last line reads

    MODE=standalone

Finally, run

    sudo service nut start

or reboot if that fails. Afterwards, see if everything works by trying

    sudo upsc openups@localhost

Finally, install the PyNUT wrapper for NUT:

    sudo mkdir /usr/share/python-support/python-pynut
    sudo wget -p /usr/share/python-support/python-pynut/ https://raw.githubusercontent.com/networkupstools/nut/master/scripts/python/module/PyNUT.py


## Install ROS Indigo

Follow the instructions on [ROS.org](http://wiki.ros.org/indigo/Installation/Ubuntu) to install ros-indigo-desktop-full.

Also install the following packages:

    sudo apt-get install ros-indigo-navigation ros-indigo-rosserial-arduino ros-indogo-rosserial ros-indigo-joystick-drivers ros-indigo-hokuyo-node ros-indigo-openni2-*

Then, create a ROS workspace and get the MITRO code:

    mkdir -p ~/ros_ws/src
    cd ~/ros_ws/src
    catkin_init_workspace
    git clone https://github.com/smARTLab-liv/mitro.git   

Add the following to your .bashrc for convenience:

    source /opt/ros/indigo/setup.bash
    source ~/ros_ws/devel/setup.bash
    
    export PATH=$HOME/bin:$PATH
    export ROS_WORKSPACE=$HOME/ros_ws/src
    
    alias 'rviz'='rosrun rviz rviz'
    function ros {
        export ROS_MASTER_URI=http://$1:11311
    }

Finally, source your new .bashrc and compile the code (might need two runs because the compiler has a hard time figuring out in which order to compile things):

    cd ~/ros_ws
    . ~/.bashrc
    catkin_make
    catkin_make

## Setup ROS related stuff

### UDEV rules

Copy the UDEV rules in mitro_bringup and mitro_multicam to /etc/udev/rules.d/ and restart.

### Daemons

[TODO]

### Compiling msg headers for arduino

In case something changes in the mitro_sonar msg code, new headers need to be generated and recompiled for arduino:

    cd [wherever arduino/libraries is]
    rm -rf ros_lib
    rosrun rosserial_arduino make_libraries.py . mitro_sonar

Don't forget to recompile and upload the arduino code using this new library.

### Setting up the PS3 joystick

Uncomment and change the following line in /etc/bluetooth/main.conf:

    DisablePlugins = input

[Pair the PS3 controller] (http://wiki.ros.org/ps3joy/Tutorials/PairingJoystickAndBluetoothDongle) and install the daemon:

    roscd mitro_bringup
    sudo cp udev/73-joy-aliases.rules /etc/udev/rules.d/
    sudo service udev restart
    sudo cp daemons/ps3joy /etc/init.d/
    sudo update-rc.d ps3joy defaults 99 99
    sudo service ps3joy start

And test this using:

    sudo jstest /dev/input/ps3joy
