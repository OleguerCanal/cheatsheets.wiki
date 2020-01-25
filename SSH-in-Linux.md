## SETUP

[Link](http://ubuntuhandbook.org/index.php/2016/04/enable-ssh-ubuntu-16-04-lts/) 

`sudo apt-get install openssh-server`

`sudo service ssh status`

`sudo service ssh restart`


## CONNECT
Within same network: `ssh <user>@<ip>`

From external network: `ssh <user>@<ip> -p <port> -X`

## CONNECT WITHOUT PASSWORD
- Generate key:

`ssh-keygen -t rsa`
Input name of the key with full path (ex: ~/.ssh/oleguer_qihao.pub)

- Send key to host:

`ssh-copy-id -i ~/.ssh/oleguer_qihao.pub user@host`

## COPY FILES
### Overwrite destination:
__Within internal network:__

`scp host_1:/path1 host_2:/path2`
- where `host_i = <user_name_i>@<public_ip_i>`
- Add `-r` if you want to recursevly copy a folder
- if you don't specify machine, current one is used
- secure copy from 1 to 2

__From external network:__

`scp -P <port_1> host_1:/path1 -P <port_2> host_2:/path2`

`scp -P <port_1> host_1:/path1 host_2:/path2`


### Update only new files:
`rsync -au host_1:/path host_2:/path`
- **Attention:** Path until the folder you wanna sync included! 
- **AUTHOR NOTE:** You do changes localy and remotely you have a BASH file that automatically syncs new files and runs the program -como te quedas?

### Skip existing files:
`rsync -a --ignore-existing host_1:/path host_2:/path`
- **Attention:** Path until the folder you wanna sync included! 

## KNOW YOUR LOCAL ADDRESS:
`ifconfig`
- wlp4s0 -> inet addr

## KNOW PUBLIC IP ADDRESS:
https://ifconfig.co/ip

## Tensorflow via ssh:
`ssh -L 16006:127.0.0.1:6006 USER@IP -p PORT`

Then run tensorboard on remote and go  http://127.0.0.1:16006 on your local machine