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