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
https://pdc-support.github.io/hpc-intro/09-scheduling/

Check queue:

> squeue

Ask for 10 minutes of interactive time:

> salloc -A edu20.SF2568 -t 0:10:0 --nodes=1

Batch script (submit job in queue):

```
#!/bin/bash -l
#SBATCH -A edu20.SF2568
#SBATCH -J <myjobname>
#SBATCH -t 00:10:00
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=24
#SBATCH -e error_file.e
#SBATCH -o output_file.o

# What to run, ex:
module add i-compilers intelmpi
mpirun -np 48 <script>
```


Run it:

> sbatch <script>
