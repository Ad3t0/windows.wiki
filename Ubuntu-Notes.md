```
sudo timedatectl set-timezone America/Denver
```
```
sudo crontab -e
sudo service cron reload
```
Set Network Config
```
sudo rm /etc/netplan/01-netcfg.yaml
sudo nano /etc/netplan/01-netcfg.yaml
```

```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: 'no'
      addresses:
        - 192.168.250.10/24
      gateway4: 192.168.250.1
      nameservers:
        search:
          - TEST.lan
        addresses:
          - 192.168.250.2
          - 192.168.250.1
```
```
sudo netplan apply
```
Disk Speed Test
```
hdparm -Tt /dev/sda
```