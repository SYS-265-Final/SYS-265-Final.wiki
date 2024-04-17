# DHCP01

# [Issue #3](https://github.com/SYS-265-Final/SYS-265-Final/issues/3)

1. Created initial snapshot.
2. Connected to the LAN ethernet adapter.  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/a78292ae-1a73-4dc8-8244-24738f617071)
3. Changing initial account information.
    1. ```passwd``` & set to ```abc123!```
4. Creating a new user: 
    1. ```adduser bickenbugget```
    2. Set password to: ```abc123!```
    3. ```adduser bickenbugget-adm```
    4. Set password to: ```abc123!```
    5. ```usermod -aG wheel bickenbugget-adm```
5. Configuring the network:  
    1. ```nmtui```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/7a47c28e-3b05-4661-8b2d-060c3827da5a)
6. Configuring hostname:
    1. ```nmtui```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/cc2641f8-7ed7-48cd-8542-e789b6250bad)

Confirmation:  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/9bfd916e-79c0-4a2d-987c-b33982d6cf10)


## [Issue #40](https://github.com/SYS-265-Final/SYS-265-Final/issues/40)

[MGMT02 Original](https://github.com/SYS-265-Final/SYS-265-Final//wiki/MGMT02#setting-up-dhcp01)

### Setting up ```DHCP01```

1. ```sudo adduser deployer``` & ```passwd deployer```
2. ```sudo usermod -aG wheel deployer```
3. ```cd /etc/sudoers.d/```
4. ```wget https://raw.githubusercontent.com/SYS-265-Final/SYS-265-Final/main/Configuration-Files/Ansible/linux-sudo-config```
5. ```mv linux-sudo-config sys-265-final```
6. On ```MGMT01```, ```ssh-copy-id -i id_rsa.pub deployer@172.16.1.10``

### Setting up Primary Redundant DHCP

1. Install DHCP
    1. ```sudo yum install dhcp -y```
2. Edit the DHCP configuration
    1. ```sudo vi /etc/dhcp/dhcpd.conf```
3. Fill in with the configuration file [found here](https://github.com/SYS-265-Final/SYS-265-Final/blob/main/Configuration-Files/dhcp01/dhcpd.conf).
4. Adjust Firewall Rules
    1. ```sudo firewall-cmd --add-port=647/tcp```
    2. ```sudo firewall-cmd --add-port=647/udp```
5. Enable, start and check the status of DHCP
    1. ```sudo systemctl enable dhcpd```
    2. ```sudo systemctl start dhcpd```
    3. ```sudo systemctl status dhcpd```
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/e5144b11-f236-48de-acf5-86a33db5f0be)
