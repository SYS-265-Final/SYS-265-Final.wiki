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

# Setting up redundant DHCP
1. Install DHCP and configure services
    1. sudo yum install dhcp
    2. sudo vi /etc/dhcp/dhcpd.conf 
2. Adjust firewall to allow DHCP communication between DHCP01 and DHCP02
    1. sudo iptables -A INPUT -p udp -m state --state NEW -m udp --dport 67 -j ACCEPT
    2. sudo iptables -A INPUT -s 172.16.1.11/24 -p tcp -m state --state NEW -m tcp --dport 647 -j ACCEPT
3. Confirm dhcpd.conf is properly configured
    1. dhcpd -t -cf /etc/dhcp/dhcpd.conf

