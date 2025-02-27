## Pour le changement DNS : (quelques mini coupure à prévoir sur la couche applicative car on va relancer le service network après les modifications Dns)

* Faire un test de ping depuis le serveur AWS vers les deux serveurs DNS.
* Prendre un backup du fichier dns /etc/resolv.conf
* Rajouter les paramètres ci-dessous dans le fichier /etc/dhcp/dhclient.conf. C’est ce fichier la qui va surcharger la config DNS original du serveur. Il empêche le serveur de prendre les paramètres configurer dans le VPC au niveau AWS.
 

`supersede domain-name-servers 10.11.10.xx, 10.11.10.xx;`
`supersede domain-name "demo.local";`
 
* Relancer le service network au niveau systemd pour forcer dhcp-client de modifier le fichier /etc/resolv.conf.
* Vérifiez si les nouvelles configurations se sont répliquées dans /etc/resolv.conf.
 

## Pour le changement NTP : ( Pas de downtime )

* Backup du fichier /etc/chrony.d/link-local.sources (qui contient les config original)
* On point le service chrony ( NTP ) vers l’ip 10.11.10.xx.

```
root@ip-10-154-4-xxx chrony.d]# cat link-local.sources | grep -v "#"`
server 10.11.10.xx prefer iburst minpoll 4 maxpoll 4`
[root@ip-10-154-4-xxx chrony.d]#`
```

* On relance le service chronyd juste après la modification.
`systemctl restart chronyd`

* On fait un `timedatectl `pour voir si le serveur ntp est synchroniser ou pas.

``` 
[root@ip-10-154-4-xxx chrony.d]# timedatectl status
Local time: Mon 2025-02-24 09:36:19 UTC
Universal time: Mon 2025-02-24 09:36:19 UTC
RTC time: Mon 2025-02-24 09:36:19
Time zone: UTC (UTC, +0000)
NTP enabled: yes
NTP synchronized: yes
RTC in local TZ: no
DST active: n/a
[root@ip-10-154-4-xxx chrony.d]#

[root@ip-10-154-4-xxx chrony.d]# chronyc tracking -v
Reference ID    : 0A0B0A16 (SRV.demo.local)
Stratum         : 6
Ref time (UTC)  : Mon Feb 24 09:36:14 2025
System time     : 0.000001966 seconds fast of NTP time
Last offset     : -0.000009118 seconds
RMS offset      : 0.000097915 seconds
Frequency       : 12.468 ppm fast
Residual freq   : -0.003 ppm
Skew            : 0.633 ppm
Root delay      : 0.071706675 seconds
Root dispersion : 0.125873893 seconds
Update interval : 16.1 seconds
Leap status     : Normal
[root@ip-10-154-4-111 chrony.d]#
```

* Faire un `chrony tracking` pour voir depuis quelle IP/DNS que le serveur est en train de synchronise l’heure.
 
```
[root@ip-10-154-4-xxx chrony.d]# chronyc tracking -v

Reference ID    : 0A0B0A16 (SRV.demo.local)
Stratum         : 6
Ref time (UTC)  : Mon Feb 24 09:49:12 2025
System time     : 0.000009016 seconds slow of NTP time
Last offset     : +0.000001447 seconds
RMS offset      : 0.000012276 seconds
Frequency       : 12.211 ppm fast
Residual freq   : -0.002 ppm
Skew            : 0.234 ppm
Root delay      : 0.090514749 seconds
Root dispersion : 0.109456055 seconds
Update interval : 16.1 seconds
Leap status     : Normal
[root@ip-10-154-4-xxx chrony.d]#
```