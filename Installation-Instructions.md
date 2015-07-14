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

## Install ROS Indigo

Follow the instructions on [ROS.org](http://wiki.ros.org/indigo/Installation/Ubuntu) to install ros-indigo-desktop-full.

Also install the following packages:

    sudo apt-get install ros-indigo-navigation ros-indigo-rosserial

Then, create a ROS workspace and get the MITRO code:

    mkdir ~/ros_ws
    cd ~/ros_ws
    git clone https://github.com/smARTLab-liv/mitro.git src
    cd src
    catkin_init_workspace

Add the following to your .bashrc for convenience:

    source /opt/ros/indigo/setup.bash
    source ~/ros_ws/devel/setup.bash
    
    export PATH=$HOME/bin:$PATH
    export ROS_WORKSPACE=$HOME/ros_ws/src
    
    alias 'rviz'='rosrun rviz rviz'
    function ros {
        export ROS_MASTER_URI=http://$1:11311
    }

Finally, source your new .bashrc and compile the code (might need two runs..)

    cd ~/ros_ws
    . ~/.bashrc
    catkin_make

