Installation Instructions
===========================

Personally, I had quite a bit of difficulty getting RCloud installed and properly configured using the existing documentation, so this is a detailed walk through of what I did to get an instance up and running.


Introduction
-------------------

[RCloud](https://github.com/att/rcloud) is a neat piece of software that provides a web interface to R, and integrates nicely with GitHub's [gist](gist.github.com) functionality. This guide is written from the perspective of someone who wants to set RCloud up on a VPS or Virtual Private Server (via DigitalOcean in particular, as there's currently a promotion which gives students $100 credit when setting up their VPS). On the other hand, installation instructions should be just about identical for those using dedicated hardware. I will only cover Linux hosts, as I'm pretty sure that's the only platform RCloud will work on.  

Setting up a VPS
-------------------

Never set up a VPS before? No worries, it's really not very difficult. If you are a student, you should start by getting access to the [Github Student Developer Pack](https://education.github.com/pack). This gives you a whole bunch of free stuff, but what we're most interested in here is the $100 credit to digital ocean. 

If you're not a student, or want to shop around, any VPS provider that provides a recent version of Ubuntu will work. In any case, make sure you get a machine with at least a few Gigabytes of RAM and two processors. 

Once you set up your virtual server, you should be able to log in via SSH. If your personal computer is a windows machine, you'll need to download a program like [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) to do this, or if you want to be really fancy use [virtualbox](https://www.virtualbox.org/) to try running your own Linux installation. Users of OSX and any Linux distribution should have SSH already available via their respective terminal application. 

The set up process at whatever VPS provider you've chosen should have supplied you with an IP address and a root password. You can now log into your machine like so:

    ssh root@xxx.xxx.xxx.xx

where "xxx.xxx.xxx.xx" are replaced with whatever IP address you happen to have been assigned. When prompted, enter the root password which you specified during setup or were given by the VPS provider. You may now be asked to choose a new root password, in which case you should follow the instructions printed to your screen. 


Installation Steps
-------------------



