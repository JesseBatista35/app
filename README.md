
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]# for u in root p585600; do
  echo "== $u"
  sudo -u "$u" sh -c 'f=/sipdm/.teste_$(id -un); touch "$f" && ls -ln "$f" && rm "$f" && echo OK'
done
== root
-rw-r--r-- 1 0 0 0 dez 24 18:45 /sipdm/.teste_root
OK
== p585600
-rw-r--r-- 1 10585600 20000000 0 dez 24 18:45 /sipdm/.teste_p585600
OK
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]#
[root@caddeapllx1958 p585600]# getent passwd | grep -Ei 'sipdm|pdm|jboss|ctm'
ls -ln /sistemas/sipdm
jboss:x:30000115:30000115:jboss:/home/jboss:/bin/bash
ctmagelx:x:20003596:20000299:conta do control m agent - linux:/opt/ctmage:/bin/csh
sptfspb2:*:20003803:20001025:Conta de servico no TFS para deploy de aplicacao JBOSS PRD:/home/sptfspb2:/bin/bash
spdmpb01:*:20009978:20006020:conta de servico SISPDM:/home/spdmpb01:/bin/bash
ctmsia01:*:20001988:20000913:Conta para execucao de rotina do SIPCS para o SIA:/home/ctmsia01:/bin/ksh
jbosslnx:*:20000292:30000115:conta do jboss servidores linux:/home/jbosslnx:/bin/bash
stfsbt01:*:20003809:20001032:Conta de servico para o TFS REQ000039717225 - jboss:/home/stfsbt01:/bin/bash
jboss:*:30000115:30000115:Conta.de.instalacao.do.JBoss:/home/jboss:/bin/bash
sptfshb1:*:20003802:20001024:conta de servico no TFS para deploy de aplicacao JBOSS PRD:/home/sptfshb1:/bin/bash
ctmagelx:*:20003596:20000299:conta do control m agent - linux:/opt/ctmage:/bin/csh
ctmage:*:30000018:30000018:Conta.de.Servico.Control-M.Agent:/opt/ctmage:/bin/csh
sctmbp01:*:20003903:20001204:Usuario.para.uso.do.controlm.TAS000039856572.REQ000068310173:/home/sctmbp01:/bin/bash
total 198
drwxrwxrwx+ 3 20000706 20000706  27 set  9  2025 GESTOR
drwxrwxrwx+ 7 20000706 20000706 129 set  9  2025 SIDEO
drwxrwxrwx+ 5 20000706 20000706  79 jan  8  2025 SIPBS
[root@caddeapllx1958 p585600]#
