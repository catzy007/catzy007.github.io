#### Bolt Dual Band Router With 4G Failover
_Saturday, June 21, 2025_

A while ago I pick up a network router for about 3 USD shipped the model 
name is Bolt BL201 it has dual-band support which mean it can use 2.4 and 
5 GHz Wi-Fi and apparently OpenWrt 24.10 just added support for similar 
device called BL100. From what I can tell both share similar components 
MT7620A SoC, 64MB RAM, 16MB Flash except for Bolt BL100 which include an 
LTE module and external antenna support. 

With that out of the way lets mod this. I begin by booting the device and 
found out that someone has already installed a custom bootloader. Using 
[BreedEnter](https://github.com/wwng2333/breed-enter-rust) 
I manage to open the Recovery page. Then I grab `sysupgrade` and `kernel` 
file from 
[OpenWrt firmware selector](https://firmware-selector.openwrt.org/).

![img_md](./posts/2025-06-21-bolt-dual-band-router-with-4g-failover/1.png)

In recovery console go to `Firmware updates > Regular firmware`. 
In `firmware` section press `Choose File` and point to OpenWrt `kernel` file.
Make sure `Auto-restart` is `checked` and press `upload`. It will take a 
few moments to flash the firmware and boot to OpenWrt. Once it booted login 
with empty password, and it will show `System running in recovery mode`.

![img_md](./posts/2025-06-21-bolt-dual-band-router-with-4g-failover/2.png)

Next, go to `System > Backup/Flash Firmware > Flash new firmware image` and 
choose the `sysupgrade` file, press `Upload` and that's it.

![img_md](./posts/2025-06-21-bolt-dual-band-router-with-4g-failover/3.png)

Then I was curious about using LTE module in BL100, so I decided to grab one 
for about 5 USD and use this to replace old access point in the second floor.

First, I install OpenWrt with the exact same method as BL201. Next I need to 
install required module to make LTE works. Apparently there are few protocols 
used by each manufacturer such as PPP, QMI, MBIM, NCM, etc. In this case LTE 
module in BL100 uses Qualcomm chipset which support QMI. To use that, install 
the following package and restart the device.

```
opkg update
opkg install nano usbutils qmi-utils luci-proto-qmi

reboot
```

According to some sources that I read, I need to enable GPIO PIN 28 to enable 
LTE module, I tried that, and it does absolutely nothing.

![img_md](./posts/2025-06-21-bolt-dual-band-router-with-4g-failover/4.png)

After some trial and error, apparently in OpenWrt 24.10 instead of GPIO PIN 28, 
PIN 540 is used. A simple edit to the script and it works!

```
nano /root/bootmodem.sh
```
```
#!/bin/sh 
echo Booting Modem 
echo "05c6 9026" > /sys/bus/usb/drivers/qmi_wwan/new_id
echo 540 > /sys/class/gpio/export 
echo out > /sys/class/gpio/gpio540/direction 
echo 0 > /sys/class/gpio/gpio540/value
echo "Sleeping 5s..."
sleep 5
echo "Turning On Modem"
echo 1 > /sys/class/gpio/gpio540/value
```

![img_md](./posts/2025-06-21-bolt-dual-band-router-with-4g-failover/5.png)
![img_md](./posts/2025-06-21-bolt-dual-band-router-with-4g-failover/6.png)

To make the changes permanent, do the following.

```
nano /etc/rc.local
```
```
# Put your custom commands here that should be executed once
# the system init finished. By default this file does nothing.

sh /root/bootmodem.sh

exit 0
```

Next, open the Web UI, go to `Network > Interfaces > Add new interface` 
fill the name as `wwan` and set the protocol as `QMI Cellular` and press 
`Create Interface`. After that, set Modem Device as `/dev/cdc-wdm2`. 
Also fill carrier info such as APN, username, password a quick 2-minute Google 
search should do the job, also in `Firewall Settings` tab assign it to `WAN` zone. 
Then power down the device, put a SIM card in, power it back up and finger cross 
everything just works.

![img_md](./posts/2025-06-21-bolt-dual-band-router-with-4g-failover/7.png)

As a side note, the built-in LTE module only support 2300MHz or band-40 
which in my area only 3 carriers supports it. The good news is that because BL100 
uses standard mini PCI-E module swapping it with more capable module may be 
possible.

### More reading

[teklager.se - OpenWRT 4G WAN configuration](https://teklager.se/en/knowledge-base/openwrt-4g-wwan-configuration/)

[radito.github.io - Mengaktifkan Modem LTE di Router Bolt BL-100 (OpenWRT)](https://radito.github.io/posts/b396a73c-54cd-4f96-80c0-429fe568a363/)

### Update Jan. 1, 2026 - Fix 5 GHz calibration data

For some reason, the BL100 in 5 GHz mode only show 3 dBm max transmit power which 
is not usable at all. Then with the help of LLM I fix it in one afternoon instead 
of a whole month if I fix it myself pretty convenient eh.

First is to check if the calibration data is missing. I'm not sure what happened 
to this router before I got it but for some reason the 5 GHz calibration data 
is missing and the driver decide to limit the tx power. to check that, run
```
logread | grep -iE "mt76|eeprom|caldata|pci"
```
```
[   40.534337] mt76x2e 0000:01:00.0: EEPROM data check failed: ffff
[   41.253727] mt76x2e 0000:01:00.0: Invalid MAC address, using random address 42:ab:a1:43:ec:6c
```

as you can see EEPROM is missing the calibration data. Then I found the 
[stock firmware dump](https://github.com/radito/fw-bl100-openwrt/blob/master/fw-dump-original-bl100.bin) 
online and extract the calibration data. Or simply 
[download](./posts/2025-06-21-bolt-dual-band-router-with-4g-failover/cal5g.bin) 
the calibration data I made and move to the next step.
```
dd if=fw-dump-original-bl100.bin of=/tmp/stock_factory.bin bs=1 skip=262144 count=65536
dd if=/tmp/stock_factory.bin of=cal5g.bin bs=1 skip=32768 count=32768
```

Next I back up the original partition then upload the calibration data to router
```
ssh root@<ROUTER_IP> 'cat /dev/mtd2' > ~/bl100_mtd2_backup.bin
scp -O cal5g.bin root@<ROUTER_IP>:/tmp/cal5g.bin
```

Then ssh to the router, dump the live firmware and apply the patch
```
dd if=/dev/mtd2 of=/tmp/factory.bin bs=1 count=65536
dd if=/tmp/factory.bin of=/tmp/factory_patched.bin bs=1 count=32768
dd if=/tmp/cal5g.bin of=/tmp/factory_patched.bin bs=1 seek=32768 count=32768 conv=notrunc
sha256sum /tmp/factory_patched.bin
```

After that, enable write access to the flash and write the firmware
```
apk add kmod-mtd-rw
modprobe mtd-rw i_want_a_brick=1 2>/dev/null || insmod mtd-rw i_want_a_brick=1

mtd -f write /tmp/factory_patched.bin factory
mtd verify /tmp/factory_patched.bin factory
```

If nothing goes wrong, reboot and that's it.
```
reboot
```