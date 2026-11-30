
[root@caddeapllx2898 p585600]#
[root@caddeapllx2898 p585600]# grep -riE "ProxyPass|BalancerMember|ajp|8443|8080" $(find / -type d -name "conf.d" -path "*httpd*" 2>/dev/null) 2>/dev/null
/opt/httpd/conf.d/vhost.conf:        ProxyPass / ajp://localhost:8009/
/opt/httpd/conf.d/vhost.conf:        ProxyPassReverse / ajp://localhost:8009/
[root@caddeapllx2898 p585600]#
