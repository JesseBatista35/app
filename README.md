
    #3) With great power comes great responsibility.

[sudo] password for p585600:
Sorry, try again.
[sudo] password for p585600:
[root@cxextrlx040 ~]# echo "== MEMORIA"; free -m
== MEMORIA
             total       used       free     shared    buffers     cached
Mem:         26034      25832        201          0        276        490
-/+ buffers/cache:      25065        968
Swap:         4095       4095          0
[root@cxextrlx040 ~]# grep -E 'MemTotal|MemFree|Swap|Commit|HugePages' /proc/meminfo
MemTotal:       26658840 kB
MemFree:          206140 kB
SwapCached:        51640 kB
SwapTotal:       4194300 kB
SwapFree:             16 kB
CommitLimit:    17523720 kB
Committed_AS:   29484420 kB
AnonHugePages:  16754688 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
[root@cxextrlx040 ~]# sysctl vm.overcommit_memory vm.overcommit_ratio kernel.pid_max kernel.threads-max
vm.overcommit_memory = 0
vm.overcommit_ratio = 50
kernel.pid_max = 131072
kernel.threads-max = 208071
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# echo "== THREADS POR USUARIO"
== THREADS POR USUARIO
[root@cxextrlx040 ~]# ps -eL -o user= | sort | uniq -c | sort -rn | head
   1333 jboss
    299 root
     12 nscd
      6 nslcd
      3 haldaemon
      2 p585600
      2 avahi
      1 rpcuser
      1 rpc
      1 ntp
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# echo "== JVMs"
== JVMs
[root@cxextrlx040 ~]# for p in $(pgrep java); do
>   echo "--- PID $p"
>   ps -o user=,nlwp=,rss=,vsz=,lstart= -p $p
>   tr '\0' '\n' < /proc/$p/cmdline | grep -E '^-Xm|^-Xss|PermSize|sitec'
>   grep -E 'processes|open files' /proc/$p/limits
> done
--- PID 1955
,nlwp=,rss=,vsz=,lstart=
root
-Xmx64m
Max processes             104035               104035               processes
Max open files            4096                 4096                 files
--- PID 38669
,nlwp=,rss=,vsz=,lstart=
jboss
-Xms3072m
-Xmx3072m
-XX:MaxPermSize=512m
sitec-ceres-tqs
Max processes             65000                65000                processes
Max open files            50000                50000                files
--- PID 39138
,nlwp=,rss=,vsz=,lstart=
jboss
-Xms2560m
-Xmx2560m
-XX:MaxPermSize=512m
sitec-hawk-tqs
Max processes             65000                65000                processes
Max open files            50000                50000                files
--- PID 39615
,nlwp=,rss=,vsz=,lstart=
jboss
-Xms2g
-Xmx2g
-XX:MaxPermSize=512m
sitec-juno-tqs
Max processes             65000                65000                processes
Max open files            50000                50000                files
--- PID 40123
,nlwp=,rss=,vsz=,lstart=
jboss
-Xms1g
-Xmx1g
-XX:MaxPermSize=512m
sitec-odin-tqs
Max processes             65000                65000                processes
Max open files            50000                50000                files
--- PID 41243
,nlwp=,rss=,vsz=,lstart=
jboss
-Xms3072m
-Xmx3072m
-XX:MaxPermSize=512m
sitec-themis-tqs
Max processes             65000                65000                processes
Max open files            50000                50000                files
--- PID 124272
,nlwp=,rss=,vsz=,lstart=
jboss
-Xms4g
-Xmx4g
-XX:MaxPermSize=1024m
sitec-tellus
Max processes             65000                65000                processes
Max open files            50000                50000                files
--- PID 125115
,nlwp=,rss=,vsz=,lstart=
jboss
-Xms4g
-Xmx4g
-XX:MaxPermSize=512m
sitec-argus
Max processes             65000                65000                processes
Max open files            50000                50000                files
--- PID 127766
,nlwp=,rss=,vsz=,lstart=
jboss
-Xms4g
-Xmx4g
-XX:MaxPermSize=512m
sitec-argus-tqs
Max processes             65000                65000                processes
Max open files            50000                50000                files
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# echo "== LIMITES"
== LIMITES
[root@cxextrlx040 ~]# grep -vE '^\s*#|^\s*$' /etc/security/limits.conf /etc/security/limits.d/*
/etc/security/limits.conf:*             soft    nproc           65535
/etc/security/limits.conf:*             hard    nproc           65000
/etc/security/limits.conf:*             soft    nofile          50000
/etc/security/limits.conf:*             hard    nofile          50000
/etc/security/limits.conf:*             soft     stack          10240
/etc/security/limits.conf:*             hard     stack          10240
/etc/security/limits.d/90-nproc.conf:*          soft    nproc    65000
/etc/security/limits.d/90-nproc.conf.rpmnew:*          soft    nproc     1024
/etc/security/limits.d/90-nproc.conf.rpmnew:root       soft    nproc     unlimited
[root@cxextrlx040 ~]# ls -l /etc/security/limits.conf /etc/security/limits.d/
-rw-r--r--. 1 root root 2022 Jun  6  2014 /etc/security/limits.conf

/etc/security/limits.d/:
total 8
-rw-r--r--. 1 root root 153 Jan 22  2013 90-nproc.conf
-rw-r--r--. 1 root root 191 Out  7  2013 90-nproc.conf.rpmnew
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# echo "== DISCO"; df -h; df -i
== DISCO
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/vg_001-lv_barra
                      9,8G  4,5G  4,8G  49% /
tmpfs                  13G     0   13G   0% /dev/shm
/dev/sda1             190M  106M   75M  59% /boot
/dev/mapper/vg_001-lv_home
                      3,9G  2,9G  749M  80% /home
/dev/mapper/vg_001-lv_logs
                      3,9G 1019M  2,7G  28% /logs
/dev/mapper/vg_001-lv_opt
                       30G   17G   12G  58% /opt
/dev/mapper/vg_001-lv_tmp
                       14G  163M   13G   2% /tmp
/dev/mapper/vg_001-lv_var
                      3,9G  850M  2,8G  23% /var
stgnfsdados.dtc.caixa:/ifs/DCPARMAZNA1/ZONEINTRA/CEPTIBR/Backup_TSM_Linux
                      5,0T  2,4T  2,6T  48% /suporte
Filesystem                Inodes      IUsed      IFree IUse% Mounted on
/dev/mapper/vg_001-lv_barra
                          655360      89700     565660   14% /
tmpfs                    3332355          1    3332354    1% /dev/shm
/dev/sda1                  51200         53      51147    1% /boot
/dev/mapper/vg_001-lv_home
                          262144       4560     257584    2% /home
/dev/mapper/vg_001-lv_logs
                          260608        564     260044    1% /logs
/dev/mapper/vg_001-lv_opt
                         1957888     167753    1790135    9% /opt
/dev/mapper/vg_001-lv_tmp
                          917504       9424     908080    2% /tmp
/dev/mapper/vg_001-lv_var
                          262144      32095     230049   13% /var
stgnfsdados.dtc.caixa:/ifs/DCPARMAZNA1/ZONEINTRA/CEPTIBR/Backup_TSM_Linux
                     10522669872 5018492624 5504177248   48% /suporte
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# echo "== OOM"
== OOM
[root@cxextrlx040 ~]# dmesg | grep -iE 'out of memory|killed process' | tail
Out of memory: Kill process 113692 (java) score 233 or sacrifice child
Killed process 113692, UID 30000115, (java) total-vm:14063456kB, anon-rss:7166276kB, file-rss:64kB
Out of memory: Kill process 113720 (java) score 233 or sacrifice child
Killed process 113720, UID 30000115, (java) total-vm:14063456kB, anon-rss:7166276kB, file-rss:64kB
Out of memory: Kill process 102588 (java) score 233 or sacrifice child
Killed process 102588, UID 30000115, (java) total-vm:14060800kB, anon-rss:7153212kB, file-rss:348kB
Out of memory: Kill process 102610 (java) score 233 or sacrifice child
Killed process 102610, UID 30000115, (java) total-vm:14060800kB, anon-rss:7153212kB, file-rss:308kB
Out of memory: Kill process 104447 (java) score 271 or sacrifice child
Killed process 104447, UID 30000115, (java) total-vm:15664636kB, anon-rss:8205612kB, file-rss:44kB
[root@cxextrlx040 ~]# grep -iE 'out of memory|killed process' /var/log/messages* | tail
/var/log/messages:Dec 16 08:40:46 cxextrlx040 kernel: Out of memory: Kill process 113692 (java) score 233 or sacrifice child
/var/log/messages:Dec 16 08:40:46 cxextrlx040 kernel: Killed process 113692, UID 30000115, (java) total-vm:14063456kB, anon-rss:7166276kB, file-rss:64kB
/var/log/messages:Dec 16 08:40:46 cxextrlx040 kernel: Out of memory: Kill process 113720 (java) score 233 or sacrifice child
/var/log/messages:Dec 16 08:40:46 cxextrlx040 kernel: Killed process 113720, UID 30000115, (java) total-vm:14063456kB, anon-rss:7166276kB, file-rss:64kB
/var/log/messages:Dec 18 10:36:22 cxextrlx040 kernel: Out of memory: Kill process 102588 (java) score 233 or sacrifice child
/var/log/messages:Dec 18 10:36:22 cxextrlx040 kernel: Killed process 102588, UID 30000115, (java) total-vm:14060800kB, anon-rss:7153212kB, file-rss:348kB
/var/log/messages:Dec 18 10:36:22 cxextrlx040 kernel: Out of memory: Kill process 102610 (java) score 233 or sacrifice child
/var/log/messages:Dec 18 10:36:22 cxextrlx040 kernel: Killed process 102610, UID 30000115, (java) total-vm:14060800kB, anon-rss:7153212kB, file-rss:308kB
/var/log/messages:Dec 18 10:54:53 cxextrlx040 kernel: Out of memory: Kill process 104447 (java) score 271 or sacrifice child
/var/log/messages:Dec 18 10:54:53 cxextrlx040 kernel: Killed process 104447, UID 30000115, (java) total-vm:15664636kB, anon-rss:8205612kB, file-rss:44kB
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# echo "== SCRIPT DE START"
== SCRIPT DE START
[root@cxextrlx040 ~]# grep -nE 'su |runuser|ulimit|JAVA_OPTS|run\.sh|standalone|>|\.pid' /etc/init.d/jboss-argus-tqs
12:#  - O padr▒o de nome utilizado ser▒ jboss_<nome da instancia>
52:     su - jboss -c "mkdir $JBOSS_HOME/server/$JBOSS_CONF/log"
55:        su - jboss -c "mkdir $JBOSS_HOME/server/$JBOSS_CONF/tmp"
65:JAVA_OPTS=${JAVA_OPTS:-"-Xms4g -Xmx4g -XX:MaxPermSize=512m -Dorg.jboss.resolver.warning=true -Dsun.rmi.dgc.client.gcInterval=3600000 -Dsun.rmi.dgc.server.gcInterval=3600000 -Dwicket.configuration=deployment -Djava.awt.headless=true -Dsun.lang.ClassLoader.allowArraySyntax=true -Djava.net.preferIPv4Stack=true -server"}
69:#JAVA_OPTS="$JAVA_OPTS -javaagent:/opt/wily/Agent.jar -Dcom.wily.introscope.agentProfile=/opt/wily/core/config/IntroscopeAgent.profile -Dcom.wily.introscope.agent.agentName=$ISCP_AGENT"
72:JAVA_OPTS="$JAVA_OPTS -Xdebug -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=8981"
75:JBOSS_PIDFILE=${JBOSS_PIDFILE:-"$JBOSS_HOME/server/$JBOSS_CONF/tmp/jboss-$JBOSS_CONF.pid"}
81:#JAVA_OPTS="$JAVA_OPTS -Djava.io.tmpdir=$JBOSS_HOME/server/sitec-argus-tqs/tmp"
83:SUBIT="su - jboss -c "
151:    kill $ALL_PIDS && rm -f $JBOSS_PIDFILE 2>/dev/null
153:    kill -9 $ALL_PIDS 2>/dev/null && rm -f $JBOSS_PIDFILE
167:  START_CMD="$JAVA $JAVA_OPTS -classpath $JBOSS_CLASSPATH org.jboss.Main -c $JBOSS_CONF $JBOSS_BIND_ADDR"
170:    $SUBIT "( $START_CMD > $JBOSS_CONSOLE 2>&1 )" &
171:    $SUBIT "( echo $! > $JBOSS_PIDFILE )"
173:    $START_CMD > $JBOSS_CONSOLE 2>&1 &
174:    echo $! > $JBOSS_PIDFILE
187:    ulimit -n 30000
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]# su - USUARIO_JBOSS -s /bin/bash -c 'ulimit -u; /CAMINHO/java -Xms2g -Xmx2g -version'
su: usuário USUARIO_JBOSS não existe
[root@cxextrlx040 ~]#
