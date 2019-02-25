## SETUP

[Link](http://ubuntuhandbook.org/index.php/2016/04/enable-ssh-ubuntu-16-04-lts/) 

`sudo apt-get install openssh-server`

`sudo service ssh status`

`sudo service ssh restart`


## CONNECT
`ssh <user_name>@<public_ip>`

## COPY FILES
[Link](https://www.computerhope.com/unix/scp.htm) 

`scp <user_name_1>@<public_ip_1>:/path <user_name_2>@<public_ip_2>:/path`
- if you don't specify machine, current one is used
- secure copy from 1 to 2

## KNOW YOUR ADDRESS:
`ifconfig`
- wlp4s0 -> inet addr