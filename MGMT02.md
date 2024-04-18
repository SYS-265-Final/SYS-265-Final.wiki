# MGMT02

## [Issue #40](https://github.com/SYS-265-Final/SYS-265-Final/issues/40)

### Setting up ```MGMT02``` (Ansible's Controller)

1. ```sudo adduser deployer```
2. ```sudo usermod -aG sudo deployer```
3. ```sudo apt install ansible sshpass python3-paramiko```
4. Created [this](https://github.com/SYS-265-Final/SYS-265-Final/blob/main/Configuration-Files/Ansible/linux-sudo-config) file to add to ```/etc/sudoers.d/``` on the linux node boxes.
5. ```ssh-keygen``` with password ```abc123!```
6. ```ssh-add ~/.ssh/id_rsa```
7. Added ```id_rsa.pub``` to github, [here.](https://github.com/SYS-265-Final/SYS-265-Final/blob/main/Configuration-Files/Ansible/id_rsa.pub)
8. ```wget https://raw.githubusercontent.com/SYS-265-Final/SYS-265-Final/main/Configuration-Files/Ansible/linux-sudo-config```
9. ```mv linux-sudo-config sys-265-final```

### Setting up ```DHCP01```

1. ```sudo adduser deployer``` & ```passwd deployer```
2. ```sudo usermod -aG wheel deployer```
3. ```cd /etc/sudoers.d/```
4. ```wget https://raw.githubusercontent.com/SYS-265-Final/SYS-265-Final/main/Configuration-Files/Ansible/linux-sudo-config```
5. ```mv linux-sudo-config sys-265-final```
6. On ```MGMT01```, ```ssh-copy-id -i id_rsa.pub deployer@172.16.1.10```

### Setting up ```DHCP02```

1. ```sudo adduser deployer``` & ```passwd deployer``
2. ```sudo usermod -aG wheel deployer```
3. ```cd /etc/sudoers.d/```
4. ```wget https://raw.githubusercontent.com/SYS-265-Final/SYS-265-Final/main/Configuration-Files/Ansible/linux-sudo-config```
5. ```mv linux-sudo-config sys-265-final```

### Back to ```MGMT02```
1. ```ssh-copy-id -i id_rsa.pub deployer@172.16.1.11```
2. Used [this](https://github.com/SYS-265-Final/SYS-265-Final/blob/main/Configuration-Files/Ansible/inventory.txt) file as the inventory.txt file in ```~/ansible/```

Confirmation that ansible is working: ```ansible all -m ping -i inventory.txt```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/ba30c157-4608-42a2-9950-9184dff09aef)

## [Issue #45](https://github.com/SYS-265-Final/SYS-265-Final/issues/45)
Other issues completed with this issue: [Issue #46](https://github.com/SYS-265-Final/SYS-265-Final/issues/46)

1. Edit ```inventory.txt```  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/b99319fc-2c41-45ca-9f74-ca07f9e77a89)
2. 

