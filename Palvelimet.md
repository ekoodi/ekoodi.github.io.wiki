
# Tietokannat

## MS SQL

## MariaDB

Client: 
* https://mariadb.com/kb/en/mariadb/graphical-and-enhanced-clients/
* https://www.heidisql.com/download.php

Konfiguraatiot: https://mariadb.com/kb/en/mariadb/configuring-mariadb-with-mycnf/

# Linux

[VirtualBox](./Ty%C3%B6v%C3%A4lineet#virtualbox)

## Pääkäyttäjäoikeudet

Käyttäjä lisätään ryhmä: wheel

Ilman salasanakyselyä:

Tiedostoon /etc/sodoers lisäys `%sudo ALL=(ALL) NOPASSWD: ALL`

Sama echo komennolla tiedoston loppuun

`sudo echo "%sudo ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers`

#Docker-palvelin 


##Asennus

###Mint
http://linuxbsdos.com/2016/12/13/how-to-install-docker-and-run-docker-containers-on-linux-mint-1818-1/
<pre>
apt-get -y update
apt-get -y install htop aptitude vim curl wget
sudo apt-get install -y --no-install-recommends apt-transport-https \
 ca-certificates software-properties-common
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 \
 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main'
sudo apt update
sudo apt install linux-image-generic linux-image-extra-virtual
reboot
#UUDELLEEN KÄYNNISTYKSEN JÄLKEEN
sudo apt install docker-engine
#TESTAUS
sudo docker run hello-world
</pre>

###docker-compose

<pre>
apt install python-pip
pip install --upgrade pip
pip install docker-compose
pip install setuptools
pip install docker-compose
</pre>

##Docker oikeudet

Luo ryhmä docker: `groupadd docker`

Lisää käyttäjä docker ryhmään: `usermod -a -G docker kayttaja`

## Docker komentoja

* Listaa verkot: `docker network ls`
* Luo oma verkko: `docker network create -d bridge verkonnimi`