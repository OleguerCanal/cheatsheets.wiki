[Link](https://pmbrull.github.io/python-tricks/jupyter-on-ec2/)

# Instalation
0. SSH into your server
> ssh -i "</path/to/server_file.pem>" -L 8000:localhost:9500 ec2-user@ec2-public-ip

1. Install Jupyter
> pip3 install jupyter

# Usage
0. SSH into your server using specific port:
> ssh -i "</path/to/server_file.pem>" -L 8000:localhost:9500 ec2-user@ec2-public-ip

1. Start Jupyter:
> jupyter notebook --no-browser --port=9500 

2. You will get something like:
> localhost:9500/<huge string of random characters that work as security>

Copy that to your computer’s browser, replace the port with 8000.
