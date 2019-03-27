The Dustcloud IP **must be a public IP address** and not from your locale LAN!

But you do not need to host the dustcloud on a public IP. You can just use any public address and then redirect the traffic on your vacuum robot.

Example: my_cloudserver_ip = "130.83.47.181"  # this is a Server of the TU Darmstadt, content does not matter

point your vacuum via /etc/hosts to your my_cloudserver_ip

**/etc/hosts**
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