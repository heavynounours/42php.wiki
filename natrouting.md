When you want to setup a viztualized environnement (with Proxmox, for example), you have to grant access to web to your VM : 

`nat.sh`
```bash
#!/bin/bash

iptables -t nat -A POSTROUTING -s 192.168.0.0/24 -j  MASQUERADE
```

`route.sh`
```bash
#!/bin/bash

# Web controller
iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 80 -j DNAT --to-destination 192.168.0.100:80
iptables -t nat -A PREROUTING -i vmbr0 -p tcp --dport 443 -j DNAT --to-destination 192.168.0.100:443
```

And on your web controller, just install nginx and set up a proxy to your other vm's