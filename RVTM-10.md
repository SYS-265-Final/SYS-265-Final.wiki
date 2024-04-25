## Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.


1. On mgmt01, go into server manager
2. Manage: add roles and features
3. Follow the wizard select the server that has the file share in it
4. Download DFS namespace (under file share and services)
5. Install

1. Tools
2. DFS Management
3. Click NameSpaces and click "new name space"
4. Should look like this: 
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/70920308/9321e9a8-1ecb-40a6-9057-c081ce826ddb)
5. To add a folder to your name space: 
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/70920308/f66fc25e-2c42-4a23-a50c-46431dbc9b2b)
6. Should look like this: 
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/70920308/ba46716d-1d21-4b5f-9cb4-eedf7e8c082e)

To test to see if this folder is accessible to wks01 and wks02, type the following (highlighted in the photo below): 
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/70920308/27a0d80d-7ff8-4f53-ab96-809c7f913691)
**This photo was taken IN wks01**

Lastly, any photos/documents that are placed in the folder can now be readily available to access
This is what the GPO looks like on MGMT01: 
![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/70920308/b93dce50-e3a2-4ea3-ba11-2903b783fa3e)


**The account "bickenbugget-adm" is the account that has access to this folder

Source: https://www.youtube.com/watch?v=XGmxZNRTrgY


## DEMO VIDEO: 

https://drive.google.com/file/d/1XdoiS_dJ46_EMY4JK7RatZyPG2Ve6pyh/view?usp=sharing
