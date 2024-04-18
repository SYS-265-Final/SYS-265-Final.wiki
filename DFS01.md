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

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/75adb6ee-5e62-4740-ac52-41e41fd280a3)

## Join bickenbugget.local

1. Run PowerShell with the command `PowerShell`
2. Run the command `Add-Computer -DomainName bickenbugget.local -Restart`
3. Supply AD administrator credentials

## Install DFS Replication & Namespace server role

1. From MGMT01, open Server Manager
2. Navigate to add roles and features
3. Select DFS01
4. Navigate to roles
5. From underneath File & Storage Services, and then underneath File and ISCSI, add the DFS Replication and DFS Namespaces roles.
6. Finish the installation, selecting "Restart the destination automatically if required"

## Creating a DFS share 

1. Open up DFS management on MGMT01
2. Create a new DFS namespace
3. Name the space "dfsshare"
4. Click edit settings and ensure that user have read & write permissions
5. After finishing creating the name space, create a new folder.
6. Set the name to "SYS265"
7. Set the folder target to \\DFS01\dfs01 
8. Select "Yes" to creating a new folder
9. Set the local path to "C:\dfsshare", and ensure users have read and write permissions
10. Repeat steps 5-9 with DFS02
11. Select yes to setting up a replication group
12. Select DFS01 as the primary member
13. Finish through the install wizard


## Setting up Deploy Wallpaper Group Policy

1. Move corporate wallpaper into DFS share
2. Open up Group Policy Management
3. Right click bickenbugget.local, and select "Create a new GPO and link it here".
4. Set the name to "Deploy Wallpaper"
5. Right click the GPO and select edit
6. Under User Configuration navigate to Policies > Administrative Templates > Desktop > Desktop. Double click on Desktop Wallpaper to edit the setting.
7. Set to enabled, and set the path to "\\bickenbugget.local\dfsshare\SYS265\wallpaper.png"
8. Open command prompt and run the command `gpupdate /force`, and log out and back in to the applied Group Policy working as intended.