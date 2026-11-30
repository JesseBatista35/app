grep -riE "ProxyPass|BalancerMember|ajp|8443|8080" $(find / -type d -name "conf.d" -path "*httpd*" 2>/dev/null) 2>/dev/null
