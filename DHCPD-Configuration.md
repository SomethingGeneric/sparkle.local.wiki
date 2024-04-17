## For both VMs
1. `yum install -y dhcp`
2. `nano /etc/dhcp/dhcpd.conf`
```
# this is the base config for both machines
subnet 172.16.1.0 netmask 255.255.255.0 {
    range 172.16.1.100 172.16.1.254;
    option routers 172.16.1.2;
    option subnet-mask 255.255.255.0;
    option broadcast-address 172.16.1.255;
    default-lease-time 600;
    max-lease-time 7200;
}
```