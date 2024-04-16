# DFS01

Configure network adapters & interfaces to achieve initial connection. 

### Steps

1. Created initial snapshot.
2. Connected to the LAN ethernet adapter.  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/e9a89a02-266d-4570-99b4-3cfdf1dc7ad5)
3. Prompted to change the password, set it to ```abc123!```.
4. Execute ```sconfig```.
    1. Changing hostname: ```2``` & entered ```DFS01```.
    2. Changing network settings: ```8```.
        1. Selected ```1```.
        2. Selected ```1```.
        3. Selected ```S```.
        4. Static IP: ```172.16.1.21```.
        5. Subnet Mask: ```Default```.
        6. Default Gateway: ```172.16.1.2```.
    3. Set DNS servers: ```2```.
        1. Preferred DNS server: ```172.16.1.12```.
        2. Secondary: ```172.16.1.13```.
    4. Back to main sconfig menu: ```4```.
    5. Restart: ```13```.

Confirm connection:  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/f923bb31-3022-48c1-ae6a-88c5cd336606)
