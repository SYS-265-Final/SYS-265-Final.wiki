# Test Script

1. On MGMT01 show Active Directory Users and Computer showing that there is no "Test123" user.
2. On MGMT02 show MGMT02-Ansible-Windows-User.yml & inventory.txt:
    1. `cat MGMT02-Ansible-Windows-User.yml`
    2. `cat inventory.txt`
3. Run the playbook providing proper credentials:
    1. `ansible-playbook -i inventory.txt MGMT02-Ansible-Windows-User.yml -u Administrator --ask-pass`
    2. Provide Password
4. Back in Active Directory Users and Computers showcase the newly added user.

# Demo Video

https://drive.google.com/file/d/1Pr0_9ytlXA2mzSbM5Lh9kYIV3rAhhqcB/view?usp=sharing

