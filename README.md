
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ for x in intranet:212 intranet2:213 intranet3:214 intranet4:215 intranet5:216 internet:207 api:24; do
  ip=10.116.20.${x#*:}; printf "%-10s %-14s" "${x%:*}" "$ip"
  for p in 22 80 443 8080 9990 9999; do
    timeout 3 bash -c "</dev/tcp/$ip/$p" 2>/dev/null && printf " %s=ok" $p || printf " %s=-" $p
  done; echo
done
intranet   10.116.20.212  22=ok 80=- 443=- 8080=- 9990=-
 9999=-
intranet2  10.116.20.213  22=ok 80=- 443=- 8080=- 9990=-
 9999=-
intranet3  10.116.20.214  22=ok 80=ok 443=- 8080=- 9990=-
 9999=-
intranet4  10.116.20.215  22=ok 80=- 443=- 8080=- 9990=-
 9999=-
intranet5  10.116.20.216  22=ok 80=- 443=- 8080=- 9990=-
 9999=-
internet   10.116.20.207  22=ok 80=- 443=- 8080=- 9990=-
 9999=-
api        10.116.20.24   22=ok 80=- 443=- 8080=- 9990=-
 9999=-
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ ssh 10.116.20.213
The authenticity of host '10.116.20.213 (10.116.20.213)' can't be established.
ED25519 key fingerprint is SHA256:8FTVUOvGQX6rxuXUlqoFBjSn5apEvam43QNmOTjSxeE.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.116.20.213' (ED25519) to the list of known hosts.
p585600@10.116.20.213's password:
Creating home directory for p585600.
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ hostname; hostname -I; uptime; df -hP | grep -E "9[0-9]%|100%"
cadtqaprlx015.extra.caixa.gov.br
10.116.20.213
 15:19:38 up 1348 days,  2:53,  1 user,  load average: 0,07, 0,09, 0,07
-sh-4.2$ ps -ef | grep -E "Host Controller|Process Controller|Server:|standalone|httpd" | grep -v grep | cut -c1-160 | head -20
-sh-4.2$ ps -ef | grep -oE "(master\.address=|--master-address[= ])[^ ]+" | sort -u
-sh-4.2$ grep -rniE "sifec|fec-web|balancer|ProxyPass|ServerName" /etc/httpd/conf /etc/httpd/conf.d 2>/dev/null | grep -v ":[[:space:]]*#" | head -40
-sh-4.2$
