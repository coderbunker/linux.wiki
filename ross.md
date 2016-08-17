Notes - 

Background stuff for noobs/people who want a refresher on basic linux knowledge:

[Linux Basic File System](http://www.thegeekstuff.com/2010/09/linux-file-system-structure/?utm_source=tuicool)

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

Good supplemental reading on nginx config files:

[Nginx Config](https://www.linode.com/docs/websites/nginx/how-to-configure-nginx)

[How To Set Up Nginx Server Blocks ](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-virtual-hosts-on-ubuntu-14-04-lts)


Port forwarding: open vagrantFile in Users/Ross/linux, uncomment port mapping command, type vagrant reload into terminal
                 Allows host machine to access services on guest machine

