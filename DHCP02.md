# DHCP02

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
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/c5b97d58-6102-4fac-a110-f479cf66f416)
6. Configuring hostname:
    1. ```nmtui```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/fffccffc-9c0b-494c-ba08-db3d1e1765e0)

Confirmation:  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/e2bebeed-a77a-4062-ba0e-11b7abfb4719)

# Adjusting DNS preference
1. Configuring the DNS network preference:  
    1. ```nmtui```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/667ef27e-b92c-4017-a58a-1de662ef137b)

## [Issue #40](https://github.com/SYS-265-Final/SYS-265-Final/issues/40)

[MGMT02 Original](https://github.com/SYS-265-Final/SYS-265-Final//wiki/MGMT02#setting-up-dhcp01)

### Setting up ```DHCP02```

1. ```sudo adduser deployer``` & ```passwd deployer``
2. ```sudo usermod -aG wheel deployer```
3. ```cd /etc/sudoers.d/```
4. ```wget https://raw.githubusercontent.com/SYS-265-Final/SYS-265-Final/main/Configuration-Files/Ansible/linux-sudo-config```
5. ```mv linux-sudo-config sys-265-final```

# DHCP02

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
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/c5b97d58-6102-4fac-a110-f479cf66f416)
6. Configuring hostname:
    1. ```nmtui```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/fffccffc-9c0b-494c-ba08-db3d1e1765e0)

Confirmation:  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/e2bebeed-a77a-4062-ba0e-11b7abfb4719)

# Adjusting DNS preference
1. Configuring the DNS network preference:  
    1. ```nmtui```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/667ef27e-b92c-4017-a58a-1de662ef137b)

### Setting up secondary redundant DHCP
1. Install DHCP
    1. ```sudo yum install dhcp -y```
2. Edit the DHCP configuration
    1. ```sudo vi /etc/dhcp/dhcpd.conf```
3. Fill in with the configuration file [found here](https://github.com/SYS-265-Final/SYS-265-Final/blob/main/Configuration-Files/dhcp02/dhcpd.conf).
4. Adjust Firewall Rules
    1. ```sudo firewall-cmd --add-port=647/tcp```
    2. ```sudo firewall-cmd --add-port=647/udp```
5. Enable, start and check the status of DHCP
    1. ```sudo systemctl enable dhcpd```
    2. ```sudo systemctl start dhcpd```
    3. ```sudo systemctl status dhcpd```
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/e5144b11-f236-48de-acf5-86a33db5f0be)

