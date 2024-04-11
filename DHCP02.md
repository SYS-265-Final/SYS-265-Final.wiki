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
