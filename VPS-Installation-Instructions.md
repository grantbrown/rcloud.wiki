Installation Instructions
===========================

Personally, I had quite a bit of difficulty getting RCloud installed and properly configured using the existing documentation, so this is a detailed walk through of what I did to get an instance up and running. Some of the instructions given here are almost certainly not necessary, but they were sufficient in my experience.  


Introduction
-------------------

[RCloud](https://github.com/att/rcloud) is a neat piece of software that provides a web interface to R, and integrates nicely with GitHub's [gist](gist.github.com) functionality. This guide is written from the perspective of someone who wants to set RCloud up on a VPS or Virtual Private Server (via DigitalOcean in particular, as there's currently a promotion which gives students $100 credit when setting up their VPS). On the other hand, installation instructions should be just about identical for those using dedicated hardware. I will only cover Linux hosts, as I'm pretty sure that's the only platform RCloud will work on.  

Setting up a VPS
-------------------

Never set up a VPS before? No worries, it's really not very difficult. If you are a student, you should start by getting access to the [Github Student Developer Pack](https://education.github.com/pack). This gives you a whole bunch of free stuff, but what we're most interested in here is the $100 credit to [Digital Ocean](https://www.digitalocean.com). 

If you're not a student, or want to shop around, any VPS provider that provides a recent version of Ubuntu will work. In any case, make sure you get a machine with at least a few Gigabytes of RAM and two processors. You should also take close note of the name you choose for your VPS, this is your "hostname". For this tutorial, we'll choose "MyFancyRCloudInstance". 

Once you set up your virtual server, you should be able to log in via SSH. If your personal computer is a windows machine, you'll need to download a program like [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) to do this, or if you want to be really cool use [virtualbox](https://www.virtualbox.org/) to try running your own Linux installation. Users of Linux and OSX should have SSH already available via their respective terminal application. 

The setup process at whatever VPS provider you've chosen should have supplied you with an IP address and a root password. You can now log into your machine like so:

    ssh root@xxx.xxx.xxx.xx

where "xxx.xxx.xxx.xx" are replaced with whatever IP address you happen to have been assigned. When prompted, enter the root password which you specified during setup or were given by the VPS provider. You may now be asked to choose a new root password, in which case you should follow the instructions printed to your screen. 

There are a couple of other things you should probably do to make your server a bit more secure. First, create a new user and set their password:

    useradd mynewuser
    passwd mynewuser

Next, you're going to want to add the new user account to the sudoers group:

    adduser mynewuser sudo

You will also want to create a home directory for this new user, and assign it to them. 

    su mynewuser
    sudo mkdir ~
    sudo chown mynewuser ~

Finally, you're probably going to want to prevent anyone from logging into your server as root. Leaving an exposed root account is bad practice, and is even worse if you've used a weak password (for shame!). You can do this in Ubuntu 14.04 by editing the file 

    /etc/ssh/sshd_config

An easy to use command line text editor called "nano" can be used for this purpose, though of course you are free to use vim/emacs etc. 

    sudo nano /etc/ssh/sshd_config

Change the line that says:

    PermitRootLogin yes

to
    
    PermitRootLogin no

then save the file and reboot the machine:

    sudo reboot

After a few seconds, it should be ready to let you log in as your new user:

    ssh mynewuser@xxx.xxx.xxx.xx

Congratulations! You now have a virtual private server. 

Installation Steps
-------------------

Unfortunately, the latest version of R is not always available by default in Ubuntu. To remedy this problem, we need to add a CRAN repository to the system package manager:

    sudo add-apt-repository "deb http://streaming.stat.iastate.edu/CRAN/bin/linux/ubuntu trusty/"
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 51716619E084DAB9
    sudo apt-get update

You can also replace "streaming.stat.iastate.edu/CRAN" with a CRAN mirror of your choice. Now we're ready to install a bunch of stuff

    sudo apt-get install r-base r-base-core r-base-dev
    sudo apt-get install libxt-dev libcurl4-openssl-dev libcairo2-dev libreadline-dev git
   
Now let's open R and install a few preliminary packages. This causes R to create a personal library for you, and is required for later package installation steps to succeed. 

    R
    > install.packages(c("Rcpp", "devtools"))

At this point we're ready to clone the RCloud source, and install one of the bundled packages:

    cd ~
    git clone https://github.com/att/rcloud.git
    cd rcloud/packages
    R CMD INSTALL gist

With that prerequisite out of the way, we can install the rcloud-support package:

    R
    > install.packages("rcloud.support", repos=c("http://RForge.net",
                       "http://R.research.att.com"), type="source")

Next, we need to install the default key-value store that RCloud uses, which is called redis. Follow the instructions [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis). The default installation configuration is fine. 

With that out of the way, we should install the prerequisite for RCloud's search functionality (solr). If you don't care about searching through files, you can omit these steps. 

    sudo apt-get install openjdk-7-jdk
    cd ~/rcloud/conf/solr
    ./solrsetup.sh ~/rcloud

Make note of the recommendation the output of solrsetup.sh gives with respect to RCloud's configuration file - you will need this in the steps below.

Next, we need to create a file called rcloud.conf in '~/rcloud/conf', which will tell rcloud everything it needs to know about the environment and the authentication it needs. As we need authentication information to do this, this is a good time to get the GitHub side of things set up. 

If you do not already have a GitHub account, head to https://github.com/ and make one. Once you're registered and logged in, head to [your settings/applications page](https://github.com/settings/applications). Click the "Register New Application" button. 

Here's an example of how you might fill out the required fields:

* **Application name:** `MyFancyRCloudInstance`
* **Homepage URL:** `http://xxx.xxx.xxx.xx:8080/login.R`
* **Application description:** `I am so fancy with my fancy cloud computing tools.`
* **Authorization callback URL:** `http://xxx.xxx.xxx.xx:8080/login_successful.R`

As before, replace "xxx.xxx.xxx.xx" with the IP address of your server. When you click the create button, you will see a page which gives you two important pieces of information: "Client ID" and "Client Secret". Don't share your client secret with others or post it online; it's a secret.

Head back to your SSH window. We are now ready to make our rcloud.conf file.

    nano ~/rcloud/conf/rcloud.conf

Below is what our example rcloud.conf looks like. You will need to replace zzz.zzz.zzz.zz with the IP address of your VPS, and the big strings of x's with your "Client ID" and "Client Secret" from GitHub. You will also need to fill in "<your URL from solrsetup.sh>", or delete the lines beginning with "solr" if you did not set up the search functionality. Finally, make sure that your "Host" entry is the name you chose for your server during setup. You can figure out what this value should be by typing "hostname" into your terminal window. 

    Host: MyFancyRCloudInstance
    Cookie.Domain: zzz.zzz.zzz.zz
    github.client.id: xxxxxxxxxxx
    github.client.secret: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
    github.base.url: https://github.com/
    github.api.url: https://api.github.com/
    github.gist.url: https://gist.github.com/
    gist.backend: githubgist
    solr.host.port: 127.0.0.1:8983
    solr.collection: collection1
    solr.url: <your URL from solrsetup.sh>
    solr.page.size: 5
    rcs.engine: redis
    rcs.redis.host: 127.0.0.1:6379
    rcs.system.config.addons: rcloud.viewer, rcloud.enviewer, rcloud.notebook.info
    rcloud.languages: rcloud.r, rcloud.python, rcloud.rmarkdown


Now you're ready to build and run RCloud. First, head back to the document root and run the bootstrapR.sh script:

    cd ~/rcloud
    ./scripts/bootstrapR.sh

If this step complains about missing required packages, try to track down those missing R packages and install them (might be tricky). Otherwise, you're ready to try launching RCloud:


   ./conf/start

If all went according to plan, you can now direct your browser to:

    http://xxx.xxx.xxx.xx:8080/login.R

to access your RCloud installation, of course replacing xxx.xxx.xxx.xx with the appropriate IP address. If you want to be really fancy, it should be straightforward to register a domain name in order to avoid the requirement of entering and remembering this IP address, but I haven't gotten around to trying that. 




