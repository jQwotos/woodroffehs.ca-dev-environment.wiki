## Windows
* Download and install VirtualBox [here](http://download.virtualbox.org/virtualbox/5.1.8/VirtualBox-5.1.8-111374-Win.exe).
* Download and install git [here](https://git-scm.com/download/win)
* When you arrive to this screen, make sure that you select use git from git bash only. Then continue like normal.

![Snip 1](http://i.imgur.com/xJV20Tt.png)

* Once your at the end of installing git bash, i'd recommend that you select launch git bash.
![Snip 2](http://i.imgur.com/Zmu9qVY.png)

* Download and install vagrant [here](https://releases.hashicorp.com/vagrant/1.8.6/vagrant_1.8.6.msi)

* Download [this](https://github.com/jQwotos/woodroffehs.ca-dev-environment/archive/master.zip) and move it to an accessible location such as the D drive
* Extract the file
* Navigate into the folder that contains the file named "Vagrant file"
* Right click any white space
![Snip 3](http://i.imgur.com/q4qr9Nn.png)
* Select Git Bash Here
* Type ```vagrant up```
* Wait a bit until it finishes

![Snip 4](http://i.imgur.com/dKLANTn.png)

* Once it's done type ```vagrant ssh```
* Then ```cd /vagrant```
* Follow instructions [here](https://github.com/cc-woodroffehs/cc-woodroffehs.github.io/wiki/Installation-and-Contribution-(Getting-Started)#the-repo)
* But instead of using ```jekyll serve``` use ```jekyll serve --host=0.0.0.0```
* Now go to your browser and visit [localhost:4000](http://localhost:4000)

![Snip 5](http://i.imgur.com/9p4PJPO.png)