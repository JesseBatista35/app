uptime; last reboot | head -5

for p in $(pgrep java); do
  tr '\0' '\n' < /proc/$p/cmdline | grep -m1 '^sitec'
  ps -o pid= -o rss= -o lstart= -p $p
  grep VmSwap /proc/$p/status
done

ls -l --time-style=long-iso /etc/init.d/jboss-*
chkconfig --list | grep -i jboss
grep -nE 'Xmx|JBOSS_CONSOLE=' /etc/init.d/jboss-tellus-tqs
