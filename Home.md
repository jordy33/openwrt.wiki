Welcome to the openwrt wiki!

### How to install openwrt raspberry pi

Download image from ([here](https://openwrt.org/toh/raspberry_pi_foundation/raspberry_pi))

Burn image
```
sudo dd if=/Users/jorgemacias/Downloads/openwrt-18.06.4-brcm2708-bcm2710-rpi-3-ext4-factory.img  of=/dev/rdisk2
```

Connect via serial
Diagram:


```
screen /dev/cu.usbserial-A506LNW8 15200 -L
```

You should see the root console
```
BusyBox v1.28.4 () built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt 18.06.4, r7808-ef686b7292
 -----------------------------------------------------
root@OpenWrt:/# 

```

Change password:
```
passwd
```

### Configure the Network and Firewall Settings

You need to edit two files—/etc/config/network and /etc/config/firewall—before you can proceed any further. Start by typing the following to edit the file:

```
vim /etc/config/network
```

Next, tap I to edit the text and include the following:
```
config interface 'loopback'
option ifname 'lo'
option proto 'static'
option ipaddr '127.0.0.1'
option netmask '255.0.0.0'

config interface 'lan'
option type 'bridge'
option ifname 'eth0'
option force_link '1'
option proto 'dhcp'
option ip6assign '60'
```
### Enable WIFI
```
The wireless configuration file is located in the /etc/config/wireless. The wireless adapter is disabled by default. Remove the line option disabled 1 or change 1 to 0 to enable the wireless adapter
```
Install sftp
```
opkg update
opkg install openssh-sftp-server
```

sftp client1.ovpn to the openwrt 

```
cp client1.ovpn /etc/openvpn/vpn_config_file.ovpn
```

Modify firewall
```
# Configure firewall
uci rename firewall.@zone[0]="lan"
uci rename firewall.@zone[1]="wan"
uci rename firewall.@forwarding[0]="lan_wan"
uci del_list firewall.wan.device="tun0"
uci add_list firewall.wan.device="tun0"
uci commit firewall
/etc/init.d/firewall restart
```

Install open vpn
```
opkg install openvpn-openssl
```

Open Configuration
```
vim /etc/config/openvpn
```

Look for this line
```
# Include OpenVPN configuration
        option config /etc/openvpn/my-vpn.conf
```

and change with:
```
option config vpn_config_file.ovpn
```

Restart open vpn
```
/etc/init.d/openvpn enable
/etc/init.d/openvpn restart
```

Install web luci
```
 opkg install luci-app-openvpn
```


Once you’re done, hit the Esc key and type:wq to save and quit. Then switch attention to the firewall config file:
```
vim /etc/config/firewall
```
Tap I to edit, then find (or add) a zone for the WAN section, which should look like this:
```
config zone
option name wan
option network 'wan wan6 wwan'
option input ACCEPT
option output ACCEPT
option forward REJECT
option masq 1
option mtu_fix 1
```



