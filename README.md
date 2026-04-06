This repo ONLY for Raspberry PI Zero (ARMv6)

May be you need RTL8152B device for support LAN

```
git clone https://github.com/molokovskikh/rpi_zero_z2m
cd rpi_zero_z2m
sudo tar xvzf zigbee2mqtt-zero-pi.tar.gz
sudo chown -R $USER:$USER /opt/zigbee2mqtt
cd /opt/zigbee2mqtt
./zigbee2mqtt

sudo systemctl status zigbee2mqtt
```

open zigbee2mqtt web UI 

http://localhost:8080


