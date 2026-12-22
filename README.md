[root@cxextrlx040 ~]# grep -hE '^Dec +7 14:(1|2)' /var/log/secure* | grep -iE 'jboss|sudo|Accepted'
Dec  7 14:15:59 cxextrlx040 sshd[36659]: Accepted password for p544858 from 10.218.210.11 port 55822 ssh2
Dec  7 14:18:39 cxextrlx040 sudo: pam_unix(sudo:auth): authentication failure; logname=p544858 uid=10544858 euid=0 tty=/dev/pts/4 ruser=p544858 rhost=  user=p544858
Dec  7 14:18:45 cxextrlx040 sudo:  p544858 : TTY=pts/4 ; PWD=/opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log ; USER=root ; COMMAND=/bin/su
Dec  7 14:18:45 cxextrlx040 bash[36927]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# ls -lrth
Dec  7 14:18:47 cxextrlx040 bash[36948]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# history
Dec  7 14:19:33 cxextrlx040 bash[36982]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-all-sitec stop
Dec  7 14:19:50 cxextrlx040 bash[37019]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-argus-tqs stop
Dec  7 14:19:51 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:19:52 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:19:55 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:20:10 cxextrlx040 bash[37331]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-ceres-tqs stop
Dec  7 14:20:23 cxextrlx040 bash[37368]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-hawk-tqs stop
Dec  7 14:20:34 cxextrlx040 bash[37404]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-salus-tqs stop
Dec  7 14:20:36 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:20:37 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:21:09 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:21:10 cxextrlx040 bash[37764]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# ps -fu jboss
Dec  7 14:21:31 cxextrlx040 bash[37800]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-argus-tqs start
Dec  7 14:21:31 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by (uid=0)
Dec  7 14:21:31 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:21:31 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:21:44 cxextrlx040 bash[38260]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-ceres-tqs start
Dec  7 14:21:44 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by (uid=0)
Dec  7 14:21:44 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:21:44 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:21:56 cxextrlx040 bash[38719]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-hawk-tqs start
Dec  7 14:21:56 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:21:56 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by (uid=0)
Dec  7 14:21:57 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:22:06 cxextrlx040 bash[39189]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-juno-tqs start
Dec  7 14:22:07 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by (uid=0)
Dec  7 14:22:07 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:22:07 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:22:17 cxextrlx040 bash[39706]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-odin-tqs start
Dec  7 14:22:18 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by (uid=0)
Dec  7 14:22:18 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:22:18 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:22:28 cxextrlx040 bash[40165]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-salus-tqs start
Dec  7 14:22:33 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by (uid=0)
Dec  7 14:22:33 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:22:34 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:22:45 cxextrlx040 bash[40709]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-tellus-tqs start
Dec  7 14:23:00 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:23:00 cxextrlx040 bash[40801]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# /etc/init.d/jboss-themis-tqs start
Dec  7 14:23:01 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by (uid=0)
Dec  7 14:23:01 cxextrlx040 su: pam_unix(su-l:session): session opened for user jboss by p544858(uid=0)
Dec  7 14:23:02 cxextrlx040 su: pam_unix(su-l:session): session closed for user jboss
Dec  7 14:23:07 cxextrlx040 bash[41280]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# ps -fu jboss
Dec  7 14:23:19 cxextrlx040 bash[41443]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# ps -ef | grep -i jboss
Dec  7 14:23:30 cxextrlx040 bash[41641]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# ls -lrtc
Dec  7 14:23:35 cxextrlx040 bash[41703]: Comando: [p544858:root@cxextrlx040 /opt/jboss-5.1.0.GA/server/sitec-argus-tqs/log]# less jboss-sitec-argus-tqs
[root@cxextrlx040 ~]# grep -hE '^Dec +7 14:(1|2)' /var/log/cron*
Dec  7 14:10:01 cxextrlx040 CROND[36591]: (root) CMD (/usr/lib64/sa/sa1 1 1)
Dec  7 14:20:01 cxextrlx040 CROND[37307]: (root) CMD (/usr/lib64/sa/sa1 1 1)
[root@cxextrlx040 ~]# last | grep 'Dec  7'
spqpcpb  pts/2        10.122.156.42    Mon Dec  7 23:31 - 23:31  (00:00)
f692921  pts/0        10.111.18.134    Mon Dec  7 16:50 - 16:57  (00:07)
p544858  pts/4        10.218.210.11    Mon Dec  7 14:15 - 14:43  (00:27)
f692921  pts/4        10.211.16.34     Mon Dec  7 07:21 - 09:21  (02:00)
f692921  pts/5        10.211.16.34     Mon Dec  7 07:13 - 07:19  (00:06)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:04 - 03:04  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:03 - 03:03  (00:00)
spnowp01 pts/5        10.122.114.130   Mon Dec  7 03:01 - 03:01  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:31 - 01:31  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.129   Mon Dec  7 01:30 - 01:30  (00:00)
spnowp01 pts/5        10.122.114.115   Mon Dec  7 01:30 - 01:30  (00:00)
[root@cxextrlx040 ~]# grep -nE 'ceres|hawk|juno|odin|themis|salus' /etc/init.d/jboss-all-sitec
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
[root@cxextrlx040 ~]#
