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

