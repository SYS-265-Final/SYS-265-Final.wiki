# UTIL01

## [Issue #41](https://github.com/SYS-265-Final/SYS-265-Final/issues/41)

1. Login to ```root```
2. ```passwd``` 
3. ```adduser bickenbugget```
4. ```passwd bickenbugget```
5. ```adduser bickenbugget-adm```
6. ```passwd bickenbugget-adm``` & ```sudo usermod -aG wheel bickenbugget-adm```
7. Configure network with ```nmtui```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/2ed4875a-ab6c-4df2-8d01-c5873e176f93)
8. Configure hostname with ```nmtui```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/22f3d60d-a086-4213-a281-f6944d40dd19)
9. Edit network adapters  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/5efe9ec2-d03f-49c7-afa8-0f078b04226e)

Network confirmation:  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/66a02ec3-d393-4380-b0a1-0afe6a3b4cdd)

10. ```sudo yum install realmd```
11. ```realm discover bickenbugget.local```
12. ```sudo yum install oddjob oddjob-mkhomedir sssd adcli samba-common-tools```
13. ```sudo realm join --client-software=sssd 172.16.1.12 -U bickenbugget-adm```
14. ```sudo nmtui``` to update the hostname to ```Util01.bickenbugget.local```

Confirmation:  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/29ce2cc1-23f8-4f6c-8c2b-471395d802fa)

## [Issue #47](https://github.com/SYS-265-Final/SYS-265-Final/issues/47)

1. ```sudo adduser deployer```
2. ```sudo passwd deployer```
3. ```sudo usermod -aG wheel deployer```
4. Log into ```MGMT02``` to set up ssh credentials for docker.
    1. ```ssh-copy-id deployer@docker01```
    2. Test via ```ssh deployer@docker01```

### Allowing Linux Admins group to sudo

1. Create `linux-admins` domain group, and `linuxadmin` domain user.
    1. On MGMT01, open Active Directory Users and Computers.
    2. Underneath users, add a new group and name it `linux-admins`.
    3. Create a new user named `linuxadmin` and add it to the newly created `linux-admins` group.
2. Adjust sudoers list to add `linuxadmin` group
    1. On UTIL01 run the command `sudo visudo`
    2. Add the following lines:

`# Allow members of the 'linux-admins' AD group to execute any command as root`

`%linux-admins@bickenbugget.local ALL=(ALL) ALL`

    3. Restart sssd
        1. `sudo systemctl restart sssd`
