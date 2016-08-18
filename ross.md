Notes Week 0 - 

Background stuff for people who want a refresher on basic linux knowledge:

[Linux Basic File System](http://www.thegeekstuff.com/2010/09/linux-file-system-structure/?utm_source=tuicool)
[Get faster in Bash](http://teohm.com/blog/shortcuts-to-move-faster-in-bash-command-line/)

Install everything:

    sudo apt-get va

Start VM and become root user:

    cd Users/Ross/linux/server1
    vagrant up
    vagrant ssh
    sudo -s

List files installed by nginx. -L option specifies package names.

    dpkg -L nginx

list all open internet files. I option specifies internet. Note that only root can see all files:

    lsof -i 

Port forwarding: open vagrantFile in Users/Ross/linux, uncomment port mapping command, type vagrant reload into terminal
                 Allows host machine to access services on guest machine

Good supplemental reading on nginx config files:

[Nginx Config](https://www.linode.com/docs/websites/nginx/how-to-configure-nginx)

[How To Set Up Nginx Server Blocks ](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-virtual-hosts-on-ubuntu-14-04-lts)

Check if nginx is listening to port 80 and edit server blocks to determine which static content is being displayed:

    vim /etc/nginx/sites-available/default

Copy file first:

    cp /etc/nginx/sites-available/default /etc/nginx/sites-available/myConfig

Open myConfig and find root directive in the file, change it from the default file to the html file you created. Remove default-server directives.

Go into sites-available directory and create a symbolic link to your config file, then delete the link to the default one:

    ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
    rm /etc/nginx/sites-enabled/default

Notes Week 1 -

GRUB stuff:

-see kernel and GRUB setup

    /boot

To do: -Install multiple vagrant boxes and manage them. Make one just to play with GRUB settings and do other risky things.