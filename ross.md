Notes - 

list all open internet files, TCP is "conversation" UDP sends message but does not check if received:

    lsof -i 

Good supplemental reading on nginx config files:

[Nginx Config](https://www.linode.com/docs/websites/nginx/how-to-configure-nginx)

[How To Set Up Nginx Server Blocks ](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-virtual-hosts-on-ubuntu-14-04-lts)


Port forwarding: open vagrantFile in Users/Ross/linux, uncomment port mapping command, type vagrant reload into terminal
                 Allows host machine to access services on guest machine

