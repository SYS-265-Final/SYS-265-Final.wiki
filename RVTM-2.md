# Test Script
1. Showcase DHCP01 & DHCP02 running, and showcase their config files showing DHCP failover set up
    1. sudo systemctl status dhcpd
    2. sudo vi /etc/dhcp/dhcpd.conf
2. Log into WKS01 and indicate it is receiving IP via DHCP
3. Renew IP
    1. ipconfig /release
    2. ipconfig /renew
4. Show logged renewal on DHCP01/DHCP02
    1. sudo systemctl status dhcpd
5. Shutdown the system providing lease
6. Renew IP on WKS01
    1. ipconfig /release
    2. ipconfig /renew
# Demo Video
The demo video can be found [here,](https://drive.google.com/file/d/13B4iZw-ak4yEu2KG2k-ZIPZG9aFm5uQo/view?usp=drive_link) and it is at timestamp 0:00. 