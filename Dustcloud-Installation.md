## Note:
You do not need to host the dustcloud on a public IP. You can just use any public address and then redirect the traffic on your vacuum robot.

Example: my_cloudserver_ip = "130.83.47.181"  # this is a Server of the TU Darmstadt, content does not matter

point your vacuum via /ets/hosts to your my_cloudserver_ip

```
0.0.0.0 awsbj0-files.fds.api.xiaomi.com
0.0.0.0 awsbj0.fds.api.xiaomi.com
130.83.47.181 ott.io.mi.com
130.83.47.181 ot.io.mi.com
```
Execute on vacuum: 

```
iptables -t nat -A OUTPUT -p tcp --dport 80 -d 130.83.47.181 -j DNAT --to-destination 192.168.xx.yy:80
iptables -t nat -A OUTPUT -p udp --dport 8053 -d 130.83.47.181 -j DNAT --to-destination 192.168.xx.yy:8053
```

where xx.yy is the IP of your local instance and the port number on which server.py runs.(can technically run on a raspberry pi).

## Requirements
- MySQL/MariaDB Database server
- Webserver with PHP
- Python3
- python-miio
- composer

## Installation (Server)

1. copy www subfolder to webserver directory (e.g. /var/www)
2. create new user + database for dustcloud (e.g. Databasename dustcloud)
3. import dustcloud.sql into database
4. edit this line in server.py with your DB credentials
  > 	self.db = pymysql.connect("localhost","dustcloud","","dustcloud")

  should be:

  > 	self.db = pymysql.connect("localhost","###dbusername###","###dbpassword###","###dbname###")
5. change this line in server.py with your public or routed ip address of the server (must be outside the local /24 network)

  > my_cloudserver_ip = "10.0.0.1"

6. rename www/conf.sample.php to conf.php
7. php composer.phar install in www
8. set DB credentials in www/conf.php
9. add your device to the database

  minimal required information: DID (integer), enckey (16 Byte String) (you find both in /mnt/default/device.conf)
  
  open index.php and click on new device.
  
10. change entries for ot.io.mi.com + ott.io.mi.com in /etc/hosts on vacuum robot to your "my_cloudserver_ip" (see point #5)

## Install commands for Raspberry Pi

1. See https://github.com/dgiese/dustcloud/wiki/Dustcloud-Raspberry-Pi-Installation)
> Change IP 123.123.123.123 to your server IP
2. Open http://#yourserveripaddress#:81/dustcloud/index.php
3. Add DID and Enckey (from device.conf on vacuum)
4. change entries for ot.io.mi.com + ott.io.mi.com in /etc/hosts on vacuum robot to your "my_cloudserver_ip"
5. start server.py by running server.sh