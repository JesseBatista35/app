1. Descobrir quem subiu
bash
grep -hE '^Dec +7 14:(1|2)' /var/log/secure* | grep -iE 'jboss|sudo|Accepted'
grep -hE '^Dec +7 14:(1|2)' /var/log/cron*
last | grep 'Dec  7'
grep -nE 'ceres|hawk|juno|odin|themis|salus' /etc/init.d/jboss-all-sitec
2. Parar as 5, após o aval dos responsáveis
bash
for a in ceres hawk juno odin themis; do
  /etc/init.d/jboss-$a-tqs stop
  sleep 20
  /etc/init.d/jboss-$a-tqs status
done
free -m

Isso deve deixar cerca de 8,5 GB de RAM disponíveis e liberar uns 3,4 GB de swap.

3. Subir o tellus-tqs e acompanhar
bash
/etc/init.d/jboss-tellus-tqs start
tail -50 /opt/jboss/server/sitec-tellus-tqs/log/jboss-sitec-tellus-tqs

# repetir algumas vezes ao longo do dia
date; free -m
for p in $(pgrep -u jboss java); do
  echo "$(tr '\0' '\n' < /proc/$p/cmdline | grep -m1 '^sitec') $(ps -o rss=,nlwp= -p $p)"
done
