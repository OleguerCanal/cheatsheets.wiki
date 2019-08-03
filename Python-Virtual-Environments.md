# Instalation
[Link](https://virtualenvwrapper.readthedocs.io/en/latest/install.html#basic-installation)

0. Make sure you are not in any virtual environment already:
1.
> sudo -H pip3 install virtualenv virtualenvwrapper

2.
>sudo atom ~/.bashrc

3. Copy these 3 lines in thefile you just opened:
>export WORKON_HOME=$HOME/.virtualenvs

>export PROJECT_HOME=$HOME/Devel

>source /usr/local/bin/virtualenvwrapper.sh

4. Reload startup file
> source ~/.bashrc

# Testing

0. Run:
> workon
1. A list of environments, empty, is printed. Run:
> mkvirtualenv temp
2. A new environment, temp is created and activated. Run:
> workon
3. This time, the temp environment is included.


# Cheat-sheet
[Link](https://virtualenvwrapper.readthedocs.io/en/latest/command_ref.html#command)

* Create new environment:
> mkvirtualenv --python=python3 env2

* Change environment:
> workon env2

* Show details:
> showvirtualenv env2

* List all packages installed in environment:
> lssitepackages

* List all environments:
> lsvirtualenv

* Copy environment:
> cpvirtualenv

* Remove environment:
> deactivate; rmvirtualenv env2

* Quit environment (to system-installed version)
> deactivate
