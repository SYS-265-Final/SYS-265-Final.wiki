# MGMT02

This is a Ubuntu machine.

## [Issue #7](https://github.com/SYS-265-Final/SYS-265-Final/issues/7)

1. Created initial snapshot.
2. Connected to the LAN ethernet adapter.  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/7d4d06bd-507e-4c7b-89c0-ff9de27a0e16)
3. Changing initial account information.
    1. ```passwd``` & set to ```abc123!```
4. Creating a new user: 
    1. ```adduser bickenbugget```
    2. Set password to: ```abc123!```
    3. ```adduser bickenbugget-adm```
    4. Set password to: ```abc123!```
    5. ```usermod -aG sudo bickenbugget-adm```
5. Configuring the network:  
    1. ```vi /etc/netplan/00-installer-config.yaml```
    2. Used the configuration file found [here.](https://github.com/SYS-265-Final/SYS-265-Final/tree/main/Configuration%20Files/MGMT02)
    3. ```sudo netplan apply```
6. Configuring hostname:
    1. ```hostname MGMT02```

Confirmation:  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/59ae17bd-530f-45ea-aa64-b9d26da1b788)  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/5d6bb563-26b1-4012-80d8-f0c717d95253)

# Joining the bickenbugget.local domain

First update packages using `sudo apt-get update`. After this adjust /etc/netplan/00-installer-config.yaml to search for the domain bickenbugget.local.

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/43b1f31f-5a0b-468a-8c02-dc351862bedc)

After this apply the netplan with `sudo netplan apply`. I then ran the command `sudo realm join -v bickenbugget.local`, providing administrator credentials when prompted. After this I was successfully joined to the domain.
