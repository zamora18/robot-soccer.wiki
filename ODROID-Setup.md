ODROID Setup
============

### Connecting to the ODROID ###

Connect the ODROID directly to the host machine with the USB-Ethernet adapter (no crossover cable necessary). Turn on the ODROID. The blue 'alive' LED should blink.

On the host Linux machine, run `ifconfig`. Most likely, the network interface that corresponds to the ODROID is `eth1`. See that it has an IP address. Then, run `arp`. The IP address next to `eth1` shows the IP address for you to connect to.

To SSH, run `ssh root@xx.xx.xx.xx`, using the IP address listed above.