# Docker01

## [Issue #46](https://github.com/SYS-265-Final/SYS-265-Final/issues/46)

1. Log in via default creds
2. ```passwd champuser``` and set to ```abc123!```
3. ```sudo adduser bickenbugget```
4. ```sudo adduser bickenbugget-adm```
5. ```sudo usermod -aG sudo bickenbugget-adm```
6. ```sudo adduser deployer```
7. ```sudo usermod -aG sudo deployer```
8. Update network rules
    1. Edit ```/etc/netplan/00-installer-config.yaml```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/566f5f16-de31-4de2-b57e-b5673d7d0c62)
    2. ```sudo netplan apply```
    3. Set network adapter  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/fc0b58ab-887a-4980-8b74-effcac7db03f)
9. Change hostname via ```sudo hostname Docker01```
10. Log into ```MGMT02``` to set up ssh credentials for docker.
    1. ```ssh-copy-id deployer@docker01```
    2. Test via ```ssh deployer@docker01```
Set up is now complete. See to issue #45 for installation of docker services.

## [Issue #46](https://github.com/SYS-265-Final/SYS-265-Final/issues/46)

1. Docker is already installed.
2. Run ```sudo docker run --name some-mediawiki -p 8080:80 -d mediawiki``` [docs](https://hub.docker.com/_/mediawiki)
3. On ```w1```, navigate to ```172.16.1.5:8080``` in Chrome
4. Run ```docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=abc123! -p 1234:1234 -d docker.io/library/mariadb:10.3``` [Docs](https://mariadb.com/kb/en/installing-and-using-mariadb-via-docker/)
5. Log in to the database via ```mysql -h 172.17.0.3 -u root -p```
6. Create a database via ```CREATE DATABASE mediawiki;```
7. Create a table via ```CREATE TABLE mediawiki (a int);```
8. Set up the wiki.
    1. Selected English language.
    2. Input database details:  
```
IP: 172.17.0.3
Database: mediawiki
Table: mediawiki
Username: root
Password: abc123!
```
    3. Configured wiki details:  
```
Name: SYS-265-Final
Admin username: bickenbugget-adm
Admin password: abc123isthislongenoughyet
Email: [my email]
```
    4. Install & download the settings file
9. Move the settings file to the docker container via ```sudo docker cp LocalSettings.php mediawiki-container:/var/www/html/```

It now works.  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/93030311-6276-4766-a9ab-ef1009abe75b)
