# Ansible
#### Latest Releases Via Apt (Ubuntu)
Add the following line to _/etc/apt/sources.list_:

`deb http://ppa.launchpad.net/ansible/ansible/ubuntu trusty main`

Then run these commands:

```
$ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 93C4A3FD7BB9C367
$ sudo apt-get update
$ sudo apt-get install ansible
```

#### Via pip

The preferred way to install ansible on MacOS is via pip.
```
$ sudo easy_install pip
$ sudo pip install ansible
```

# etp
[etp project](https://github.com/yuriylesyuk/etp)

Before installing etp you need to have _nodejs_. There are multiple ways to install _nodejs_ but I prefer using [nvm](https://github.com/creationix/nvm/blob/master/README.md).

Install _nvm_:
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash

# The script clones the nvm repository to ~/.nvm and adds the source line to your 
# profile (~/.bash_profile, ~/.zshrc, ~/.profile, or ~/.bashrc).

source ~/.bashrc # or and equivalent. 

# Test installation
nvm --version
```

Once you have _nvm_ installed, you can run `$ nvm install 6` to install the _node_ 6 latest version or any other version. This will install _node_ and _npm_ and set _nvm_ to this as default. To switch between available versions you can run `$ nvm use 5` inside a project.

To have more control of _node_ version per project you can create a `.nvmrc` file inside the project with the the version number as text: `$ echo 6 > .nvmrc` or `$ echo 6.11.2 > .nvmrc` for example. With this file you only need to run `$ nvm use`. These _node_, _npm_ and all local and global (`-g` -without sudo ;) -) packages will be available inside the current path.

```
# Be sure to have node and npm available in the current path
/PATH/TO/PROJECT/$ npm install -g https://github.com/yuriylesyuk/etp/tarball/master
```
