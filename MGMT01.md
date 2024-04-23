# MGMT01

This is a Windows machine.

## [Issue #7](https://github.com/SYS-265-Final/SYS-265-Final/issues/7)

1. Created initial snapshot.
2. Connected to the LAN ethernet adapter.  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/7d4d06bd-507e-4c7b-89c0-ff9de27a0e16)
3. Prompted to change the password: ```abc123!```
4. Change the computer name: ```MGMT01```
5. Configure network settings:  
    1. IP Address: ```172.16.1.14```
    2. Subnet mask: ```255.255.255.0```
    3. Default gateway: ```172.16.1.2```
    4. Preferred DNS server: ```172.16.1.2```
6. Restart computer.

Confirmation:  
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/74949548/a49434b2-7b23-44fe-9949-beb112986d91)


# Joining bickenbugget.local

I now needed to join MGMT01to my bickenbugget.local domain. I first adjusted my preferred DNS to 172.16.1.12 in order to locate the domain. I then went to my system properties and set myself as a member of the bickenbugget.local domain, providing the credentials for my administrator account, and then restarted the VM. I then logged into administrator@bickenbugget.local, with my appropriate credentials.

# Installing DNS, DHCP, and file services

After this I booted up server manager, ensured that DC01 was added to the server list, and went to add roles and features. Here I selected MGMT01, and went to the features tab, and installed DHCP server tools, DNS server tools, group policy management, and file services tools from underneath Remote Server Administration Tools, and then under Role Administration Tools.

# Adding domain users

After this I navigated to Active Directory Users and Computers, and under bickenbugget.local and in the Users folder, I created a standard user named bickenbugget and an administrator user named bickenbugget-adm. I set bickenbugget-adm as an administrator by right clicking the user, and under the Member Of tab I set the user as part of the Administrators and Domain Admins groups.

# Setting up DNS

I started by booting up DNS manager. Underneath reverse lookup zones, I created a new zone, and followed through the wizard. I set the network ID to 172.16.1, and finished through the wizard. I then went to my Forward lookup zones, and created a new A record for each VM, giving it the appropriate IP and name, and ensuring to create an associated pointer (PTR) record.

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/d0a811c1-517c-4d50-9f76-524dd87ceb3d)

# Adjusting Firewall Rules

In order to allow ICMP requests through the Firewall, I needed to adjust the settings. I did this by navigating to the Windows Firewall advanced settings. Here I found "File and printer sharing (ICMPv4 in)" underneath inbound rules, and allowed them through.

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/1c8671cd-7d9d-4090-838b-796521207b9b)

# Setting up DFS Group policy

1. Navigate to group policy manager
2. Create a new GPO under bickenbuggets.local
3. Navigate to `User Configuration/Policy/Windows Settings/Folder Redirection`
4. Adjust properties as follows:

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/8cf5f60d-5611-40c5-9d42-49f25169b4ea)


