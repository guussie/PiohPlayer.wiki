Welcome to the PiohPlayer wiki!

This Wiki only deals with the headless version of the openhome-player.

To install the open home-player on a Raspberry Pi, follow the steps below:

1) Install Debian Jessie on your Raspberry pi. Instructions can be found here: [install Debian on a Raspberry Pi](https://github.com/guussie/PiDS/wiki/06.-Building-the-software). Then access you Raspberry Pi through ssh.

Bring the software up to date and reboot:

    sudo apt-get update
    sudo apt-get upgrade
    sudo reboot

2) In case you are using a DAC, get the DAC going by following the instructions here: [making the DAC work](https://github.com/guussie/PiDS/wiki/09.-How-to-make-various-DACs-work).

3) Install the openhome-player:

    wget http://builds.openhome.org/releases/openhome/piheadless.sh
    sudo chmod +x piheadless.sh
    ./piheadless.sh

Test whether the player is working properly:

    openhome-player

4) Make the openhome-player start at boot (compliments of axelk at [openhome-forum](http://forums.openhome.org/showthread.php?tid=1443&pid=3147#pid3147)):

    sudo nano /etc/systemd/system/oh.service

Paste the following text:

    [Unit]
    Description=OpenHome Player
    After=network.target
    
    [Service]
    User=pi
    ExecStart=-/usr/bin/openhome-player
    # ExecStart=/etc/init.d/ohplayer start
    # ExecStop=/etc/init.d/ohplayer stop
    Restart=on-failure
    
    [Install]
    WantedBy=multi-user.target
    Alias=openhomeplayer.service

load/init service

    pi@raspberrypi:~ $ sudo systemctl daemon-reload

start service

    pi@raspberrypi:~ $ sudo systemctl start oh.service

enable service to survive reboot

    pi@raspberrypi:~ $ sudo systemctl enable oh.service

check current state

    pi@raspberrypi:~ $ sudo systemctl status oh.service

You should see something like this:

    ● oh.service - OpenHome Player
    Loaded: loaded (/etc/systemd/system/oh.service; enabled)
    Active: active (running) since Fri 2016-07-01 11:11:08 CEST; 6min ago
    Main PID: 718 (openhome-player)
    CGroup: /system.slice/oh.service
    └─718 /usr/bin/openhome-player

Now do a final update of your Raspberry Pi and reboot:

    sudo apt-get update
    sudo apt-get upgrade
    sudo reboot

