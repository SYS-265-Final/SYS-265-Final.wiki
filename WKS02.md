I went to my network and internet settings, and then to change adapter options, and edited my properties for my Ethernet0 connection, and then edited my IPv4 settings. Here I gave an IP address of 172.16.1.101, a subnet mask of 255.255.255.0, and finally a default gateway and preferred DNS server of 172.16.1.2

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/a86bf82b-2a72-4438-9e42-32c72c8617a4)

# Setting up local accounts

I created two new local accounts on the computer: bickenbugget and bickenbugget-adm. I did this by navigating to lusrmgr.msc and adding the two accounts. I then added bickenbugget-adm to the object name Administrators.

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/357fd099-ee50-4da9-a82c-e905b9c7f394)

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/a214f416-f99a-4656-9e47-0a2043dbe9a4)

After this I set the hostname to WKS02 and awaited further configuration.

# Joining the bickenbugget.local domain

First I went to my network and internet settings, and then to change adapter options, and edited my properties for my Ethernet0 connection, and then edited my IPv4 settings. Here I adjusted the preferred DNS to use the 172.16.1.12 and the secondary DNS to use 172.16.1.13:

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/b020154e-8d24-424d-b68d-3bab83a0c23c)

After this I navigated to my system properties, and I set the domain to bickenbugget, and signed in with my bickenbugget-adm account.

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/3d075c31-2c8f-43e1-89bd-c7b5e5ff014e)

After a restart WKS02 had been joined to the domain.

# Adjusting Firewall rules

In order to allow ICMP requests through the Firewall, I needed to adjust the settings. I did this by navigating to the Windows Firewall advanced settings. Here I found "File and printer sharing (ICMPv4 in)" underneath inbound rules, and allowed them through.

![image](https://github.com/SYS-265-Final/SYS-265-Final/assets/122812369/1c8671cd-7d9d-4090-838b-796521207b9b)

