## For both VMs
1. `yum install -y dhcp`
2. `nano /etc/dhcp/dhcpd.conf`
```
# this is the base config for both machines
subnet 172.16.1.0 netmask 255.255.255.0 {
	option routers 172.16.1.2;
	option domain-name "sparkle.local";
	option domain-name-servers 172.16.1.12, 172.16.1.13;	
	option subnet-mask 255.255.255.0;
	option broadcast-address 172.16.1.255;
	default-lease-time 600;
	max-lease-time 7200;

	pool {
		failover peer "failover-dhcp";
		range 172.16.1.100 172.16.1.254;
	}

}
```

## For `dhcp1-razzle`
1. `nano /etc/dhcp/dhcpd.conf`
```
failover peer "failover-dhcp" {
  primary;
  address 172.16.1.10;
  port 847;
  peer address 172.16.1.11;
  peer port 647;
  max-response-delay 180;
  mclt 1800;
  split 128;
  load balance max seconds 3;
}
```
2. `systemctl enable --now dhcpd`

## For `dhcp2-dazzle`
1. `nano /etc/dhcp/dhcpd.conf`
```
failover peer "failover-dhcp" {
	secondary;
	address 172.16.1.11;
	peer address 172.16.1.10;
	max-response-delay 60;
	max-unacked-updates 10;
	load balance max seconds 3;
}
```
2. `systemctl enable --now dhcpd`