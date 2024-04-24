# # Use Ansible to install a YUM package.

Note: RTMV 4 and 12 share the same information because we killed two birds with one stone.
 
1. Show the [file](https://github.com/SYS-265-Final/SYS-265-Final/blob/main/Test-Scripts/Final/MGMT02-Ansible-YUM-Python3.yaml)
2. Run the file with ```ansible-playbook MGMT02-Ansible-YUM-Python3.yaml -i inventory.txt -K``` on ```MGMT02```.
3. Show that Docker has been installed on ```Util```.

Optional:  
4. Change the package name to another package found in the YUM repos.