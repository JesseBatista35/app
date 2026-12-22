
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]# D=/opt/jboss-eap/standalone
sudo ls -la --time-style=full-iso $D/deployments/
sudo unzip -tq $D/deployments/gec-ear.ear
sudo /opt/jboss-eap/bin/jboss-cli.sh --connect --command="deployment-info"
sudo grep -nE "gec-ear|WFLYSRV0010|WFLYSRV0009|WFLYSRV0021|WFLYCTL0013|WFLYCTL0412|WFLYDS|Caused by" $D/log/server.log | tail -80
total 12008
drwxrwxr-x 2 jboss jboss     4096 2026-12-22 17:22:13.465572445 -0300 .
drwxrwxr-x 8 jboss jboss       91 2026-11-25 14:27:37.000000000 -0300 ..
-rw-r--r-- 1 jboss jboss    66995 2026-12-04 08:10:47.287699920 -0300 framework.jar
-rw-r--r-- 1 jboss jboss       13 2026-12-22 17:21:17.794232015 -0300 framework.jar.dodeploy
-rw-r--r-- 1 jboss jboss       13 2026-12-22 17:22:13.462572484 -0300 framework.jar.isdeploying
-rw-r--r-- 1 jboss jboss   129646 2026-12-02 23:12:40.280242813 -0300 framework_sisgd.jar
-rw-r--r-- 1 jboss jboss       19 2026-12-22 17:21:17.795232004 -0300 framework_sisgd.jar.dodeploy
-rw-r--r-- 1 jboss jboss       19 2026-12-22 17:22:13.463572471 -0300 framework_sisgd.jar.isdeploying
-rwxrw-rw- 1 jboss jboss     1694 2026-12-22 17:21:13.451279998 -0300 gec-ear.ear
-rw-r--r-- 1 jboss jboss      218 2026-12-22 17:22:13.458572536 -0300 gec-ear.ear.failed
-rw-r--r-- 1 jboss jboss       11 2026-12-22 17:22:13.465572445 -0300 gec-ear.ear.isdeploying
-rw-r--r-- 1 jboss jboss 12054106 2026-12-02 23:12:40.174244197 -0300 wmq.jmsra.rar
-rw-r--r-- 1 jboss jboss       13 2026-12-22 17:21:17.795232004 -0300 wmq.jmsra.rar.dodeploy
-rw-r--r-- 1 jboss jboss       13 2026-12-22 17:22:13.465572445 -0300 wmq.jmsra.rar.isdeploying
[/opt/jboss-eap/standalone/deployments/gec-ear.ear]
  End-of-central-directory signature not found.  Either this file is not
  a zipfile, or it constitutes one disk of a multi-part archive.  In the
  latter case the central directory and zipfile comment will be found on
  the last disk(s) of this archive.
note:  /opt/jboss-eap/standalone/deployments/gec-ear.ear may be a plain executable, not an archive
unzip:  cannot find zipfile directory in one of /opt/jboss-eap/standalone/deployments/gec-ear.ear or
        /opt/jboss-eap/standalone/deployments/gec-ear.ear.zip, and cannot find /opt/jboss-eap/standalone/deployments/gec-ear.ear.ZIP, period.
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#
[root@caddeapllx2899 p585600]#



<img width="1898" height="904" alt="image" src="https://github.com/user-attachments/assets/3b93744f-856c-4963-81f7-42f47e9fd798" />


com oque eu ach oa versao certa
