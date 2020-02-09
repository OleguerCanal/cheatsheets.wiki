# Installation
> sudo apt-get install heimdal-clients

> sudo apt-get install openssh-client

Create a file named `~/pdckrb/krb5.conf` with this [content](https://www.pdc.kth.se/support/documents/login/configuration.html):

Add this to .zshrc file:

`export KRB5_CONFIG=~/pdckrb/krb5.conf`

Rebash

# Access cluster

1. Ask for a ticket in NADA:
> kinit -f oleguer@NADA.KTH.SE

2. SSH into the cluster:
> ssh -o GSSAPIDelegateCredentials=yes -o GSSAPIKeyExchange=yes \
>     -o GSSAPIAuthentication=yes oleguer@tegner.pdc.kth.se

3. [OPTIONAL]: Add mpi compiler

> module add i-compilers intelmpi

# Job schedule:
