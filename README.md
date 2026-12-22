[root@cxextrlx040 ~]# su - USUARIO_JBOSS -s /bin/bash -c 'ulimit -u; /CAMINHO/java -Xms2g -Xmx2g -version'
su: usuário USUARIO_JBOSS não existe
[root@cxextrlx040 ~]# uptime; last reboot | head -5
 18:13:15 up 979 days, 11:29,  1 user,  load average: 0.47, 0.50, 0.46

wtmp begins Tue Dec  1 05:29:45 2026
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# for p in $(pgrep java); do
>   tr '\0' '\n' < /proc/$p/cmdline | grep -m1 '^sitec'
>   ps -o pid= -o rss= -o lstart= -p $p
>   grep VmSwap /proc/$p/status
> done
  1955 42064 Wed Apr 17 06:44:45 2024
VmSwap:    85212 kB
sitec-ceres-tqs
 38669 2130572 Mon Dec  7 14:21:43 2026
VmSwap:   748784 kB
sitec-hawk-tqs
 39138 1781432 Mon Dec  7 14:21:56 2026
VmSwap:  1343996 kB
sitec-juno-tqs
 39615 1472872 Mon Dec  7 14:22:06 2026
VmSwap:   673772 kB
sitec-odin-tqs
 40123 824320 Mon Dec  7 14:22:17 2026
VmSwap:   198716 kB
sitec-themis-tqs
 41243 1724804 Mon Dec  7 14:23:01 2026
VmSwap:   635092 kB
sitec-tellus
124272 8572760 Mon Dec 21 13:05:40 2026
VmSwap:        0 kB
sitec-argus
125115 3615492 Mon Dec 21 13:13:09 2026
VmSwap:   170956 kB
sitec-argus-tqs
127766 4863180 Mon Dec 21 13:28:59 2026
VmSwap:        0 kB
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# ls -l --time-style=long-iso /etc/init.d/jboss-*
-rwxrwxr-x 1 jboss jboss 5591 2016-03-04 16:41 /etc/init.d/jboss-all-sitec
-rwxrwxr-x 1 jboss jboss 6232 2023-06-09 14:28 /etc/init.d/jboss-argus
-rwxrwxr-x 1 jboss jboss 6251 2020-04-02 08:50 /etc/init.d/jboss-argus-tqs
-rwxrwxr-x 1 jboss jboss 5112 2019-01-29 20:02 /etc/init.d/jboss-ceres
-rwxrwxr-x 1 jboss jboss 5600 2017-02-16 11:32 /etc/init.d/jboss-ceres-tqs
-rwxrwxr-x 1 jboss jboss 6105 2019-01-29 20:08 /etc/init.d/jboss-hawk
-rwxrwxr-x 1 jboss jboss 5836 2016-08-17 13:01 /etc/init.d/jboss-hawk-tqs
-rwxrwxr-x 1 jboss jboss 5733 2025-11-19 15:31 /etc/init.d/jboss-idf-connector-spr
-rwxrwxr-x 1 jboss jboss 6099 2019-01-29 20:13 /etc/init.d/jboss-juno
-rwxrwxr-x 1 jboss jboss 5593 2017-02-16 11:36 /etc/init.d/jboss-juno-tqs
-rwxrwxr-x 1 jboss jboss 6099 2019-01-29 20:19 /etc/init.d/jboss-odin
-rwxrwxr-x 1 jboss jboss 5593 2017-02-16 11:38 /etc/init.d/jboss-odin-tqs
-rwxrwxr-x 1 jboss jboss 5695 2019-01-29 21:11 /etc/init.d/jboss-salus
-rwxrwxr-x 1 jboss jboss 5700 2017-02-16 11:40 /etc/init.d/jboss-salus-tqs
-rwxrwxr-x 1 jboss jboss 6767 2023-09-28 14:42 /etc/init.d/jboss-tellus
-rwxrwxr-x 1 jboss jboss 6395 2022-10-07 18:55 /etc/init.d/jboss-tellus-tqs
-rwxrwxr-x 1 jboss jboss 6111 2019-01-31 13:16 /etc/init.d/jboss-themis
-rwxrwxr-x 1 jboss jboss 5601 2017-02-16 11:43 /etc/init.d/jboss-themis-tqs
[root@cxextrlx040 ~]# chkconfig --list | grep -i jboss
[root@cxextrlx040 ~]# grep -nE 'Xmx|JBOSS_CONSOLE=' /etc/init.d/jboss-tellus-tqs
60:JAVA_OPTS=${JAVA_OPTS:-"-Xms4g -Xmx4g -XX:MaxPermSize=1024m -Dorg.jboss.resolver.warning=true -Dsun.rmi.dgc.client.gcInterval=3600000 -Dsun.rmi.dgc.server.gcInterval=3600000 -Dwicket.configuration=deployment -Djava.awt.headless=true -Dsun.lang.ClassLoader.allowArraySyntax=true -Djava.net.preferIPv4Stack=true -server"}
73:JBOSS_CONSOLE=${JBOSS_CONSOLE:-"$JBOSS_HOME/server/$JBOSS_CONF/log/jboss-$JBOSS_CONF"}
