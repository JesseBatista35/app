J=/opt/open/jboss/7.0.0
ps -eo pid,user,lstart,args | grep '[s]icnl_inter_8083' | cut -c1-110
ls -lL $D/*/log/server.log
tail -5 $LOG/server.log
grep -nE '<file (relative-to|path)|<path name|logging-profile name' $J/domain/configuration/{domain,host}.xml
df -h | grep -i log
find -L /opt/open /var/log /log /logs -iname '*sicnl*' -newermt 2026-12-20 2>/dev/null | head -30



grep -n 'sicnl' $J/domain/configuration/{domain,host}.xml
ls $J/bin/jboss-cli.sh


date -u; curl -skI https://<auth-server-url do SICNL> | grep -i '^date'

grep -n 'auth-server-url' $J/domain/configuration/domain.xml
