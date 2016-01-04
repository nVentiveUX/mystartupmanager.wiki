# How to contribute ?

These instructions are for Ubuntu LTS based distributions.

## Install Python environment

Install **Python 3**:

```shell
# Ubuntu
$ sudo apt-get install python3-dev python3-pip

# Archlinux
$ sudo pacman -S python python-pip
```

Install **virtualenvwrapper**:

```shell
$ sudo pip install virtualenvwrapper
$ echo "source /usr/local/bin/virtualenvwrapper.sh" >> ~/.bashrc
```

Your development environment is now ready.
Enable virtual environment prior to any commands from now:

```shell
$ workon mystartupmanager
```