## SETUP

[Link](http://ubuntuhandbook.org/index.php/2016/04/enable-ssh-ubuntu-16-04-lts/) 

`sudo apt-get install openssh-server`

`sudo service ssh status`

`sudo service ssh restart`


## CONNECT
`ssh <user_name>@<public_ip>`

## CONNECT WITHOUT PASSWORD
- Generate key:

`ssh-keygen -t rsa`
Input name of the key with full path (ex: ~/.ssh/oleguer_qihao.pub)

- Send key to host:

`ssh-copy-id -i ~/.ssh/oleguer_qihao.pub user@host`

## COPY FILES
### Overwrite destination:
`scp host_1:/path host_2:/path`
- where `host_i = <user_name_i>@<public_ip_i>`
- if you don't specify machine, current one is used
- secure copy from 1 to 2

### Update only new files:
`rsync -au host_1:/path host_2:/path`
- **Attention:** Path until the folder you wanna sync included! 
- **AUTHOR NOTE:** You do changes localy and remotely you have a BASH file that automatically syncs new files and runs the program -como te quedas?

### Skip existing files:
`rsync -a --ignore-existing host_1:/path host_2:/path`
- **Attention:** Path until the folder you wanna sync included! 

## KNOW YOUR ADDRESS:
`ifconfig`
- wlp4s0 -> inet addr