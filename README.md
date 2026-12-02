jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$ cd /opt/jboss/jboss-eap/dc/configuration
[jboss@sbrdeapllx0001 configuration]$ ls host*.xml
host-master_original.xml  host-master.xml  host-slave.xml  host.xml
[jboss@sbrdeapllx0001 configuration]$ grep -A2 '<domain-controller>' host*.xml
host-master_original.xml:    <domain-controller>
host-master_original.xml-        <local/>
host-master_original.xml-    </domain-controller>
--
host-master.xml:    <domain-controller>
host-master.xml-        <local/>
host-master.xml-    </domain-controller>
--
host-slave.xml:    <domain-controller>
host-slave.xml-       <remote host="${jboss.domain.master.address}" port="${jboss.domain.master.port:9999}" security-realm="ManagementRealm"/>
host-slave.xml-    </domain-controller>
--
host.xml:    <domain-controller>
host.xml-        <local/>
host.xml-    </domain-controller>
[jboss@sbrdeapllx0001 configuration]$ awk '/<server-group name=/{sg=$0} /SICCR_PJ_(TESTE_MOCK_RETORNO_SICLI|IS_SICLI_REST_MOCK)/{print NR": "sg; print "    "$0}' domain.xml
58029:         <server-group name="sifec-intranet" profile="full-ha-sifec-intranet">
                    <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
58030:         <server-group name="sifec-intranet" profile="full-ha-sifec-intranet">
                    <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>
58336:         <server-group name="sifec-intranet2" profile="full-ha-sifec-intranet2">
                    <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
58337:         <server-group name="sifec-intranet2" profile="full-ha-sifec-intranet2">
                    <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>
58642:         <server-group name="sifec-intranet3" profile="full-ha-sifec-intranet3">
                    <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
58643:         <server-group name="sifec-intranet3" profile="full-ha-sifec-intranet3">
                    <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>
58947:         <server-group name="sifec-intranet4" profile="full-ha-sifec-intranet4">
                    <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="false" boot-time="true"/>
58948:         <server-group name="sifec-intranet4" profile="full-ha-sifec-intranet4">
                    <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="false" boot-time="true"/>
59245:         <server-group name="sifec-intranet5" profile="full-ha-sifec-intranet5">
                    <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
59246:         <server-group name="sifec-intranet5" profile="full-ha-sifec-intranet5">
                    <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>
[jboss@sbrdeapllx0001 configuration]$ grep -n '<server-group name=' domain.xml
57056:        <server-group name="sigch" profile="full-ha-sigch">
57075:        <server-group name="sinaf2-prd-legado" profile="full-ha-sinaf2-prd-legado">
57094:        <server-group name="sinaf-validador" profile="full-ha-sinaf-validador">
57114:        <server-group name="sipmc-intranet" profile="full-ha-sipmc-intranet">
57166:        <server-group name="sipmc-internet" profile="full-ha-sipmc-internet">
57214:        <server-group name="sisdu" profile="full-ha-sisdu">
57238:        <server-group name="siwic" profile="full-ha-siwic">
57257:        <server-group name="siotp" profile="full-ha-siotp">
57269:        <server-group name="sisrs" profile="full-ha-sisrs">
57291:        <server-group name="siric" profile="full-ha-siric">
57309:        <server-group name="siatd" profile="full-ha-siatd">
57356:        <server-group name="sicve" profile="full-ha-sicve">
57457:        <server-group name="sicve-api" profile="full-ha-sicve-api">
57538:        <server-group name="siouv" profile="full-ha-siouv">
57584:        <server-group name="sicdu-cliente-intranet" profile="full-ha-sicdu-cliente-intranet">
57628:        <server-group name="sicdu-convenio-internet" profile="full-ha-sicdu-convenio-internet">
57664:        <server-group name="sicdu-convenio-intranet" profile="full-ha-sicdu-convenio-intranet">
57701:        <server-group name="sifec-intranet" profile="full-ha-sifec-intranet">
58040:        <server-group name="sifec-intranet2" profile="full-ha-sifec-intranet2">
58348:        <server-group name="sifec-intranet3" profile="full-ha-sifec-intranet3">
58651:        <server-group name="sifec-intranet4" profile="full-ha-sifec-intranet4">
58956:        <server-group name="sifec-intranet5" profile="full-ha-sifec-intranet5">
59253:        <server-group name="sifec-batch" profile="full-ha-sifec-batch">
59444:        <server-group name="sifec-internet" profile="full-ha-sifec-internet">
59609:        <server-group name="sipag" profile="full-ha-sipag">
59624:        <server-group name="siprc" profile="full-ha-siprc">
59650:        <server-group name="siico" profile="full-ha-siico">
59669:        <server-group name="sipon" profile="full-ha-sipon">
59680:        <server-group name="sicli" profile="full-ha-sicli">
59734:        <server-group name="sisgd-intranet" profile="full-ha-sisgd-intranet">
59755:        <server-group name="sisgd-internet" profile="full-ha-sisgd-internet">
59765:        <server-group name="sictd-digitalizar-intranet" profile="full-ha-sictd-digitalizar-intranet">
59853:        <server-group name="sictd-intranet" profile="full-ha-sictd-intranet">
59951:        <server-group name="sigdp" profile="full-ha-sigdp">
59962:        <server-group name="sicrs" profile="full-ha-sicrs">
59985:        <server-group name="siaoi" profile="full-ha-siaoi">
60010:        <server-group name="siemp" profile="full-ha-siemp">
60038:        <server-group name="sipld" profile="full-ha-sipld">
60078:        <server-group name="siefi" profile="full-ha-siefi">
60135:        <server-group name="sinch" profile="full-ha-sinch">
60157:        <server-group name="sifes-internet" profile="full-ha-sifes-internet">
60225:        <server-group name="sifes-intranet" profile="full-ha-sifes-intranet">
60294:        <server-group name="sifes-intranet2" profile="full-ha-sifes-intranet2">
60360:        <server-group name="sifes-intranet3" profile="full-ha-sifes-intranet3">
60426:        <server-group name="sifes-intranet4" profile="full-ha-sifes-intranet4">
60493:        <server-group name="sipge" profile="full-ha-sipge">
60500:        <server-group name="sigcr" profile="full-ha-sigcr">
60514:        <server-group name="siaef" profile="full-ha-siaef">
60528:        <server-group name="siafc" profile="full-ha-siafc">
60543:        <server-group name="sigfi" profile="full-ha-sigfi">
60557:        <server-group name="sigtc" profile="full-ha-sigtc">
60578:        <server-group name="sitah-mcmv" profile="full-ha-sitah-mcmv">
60594:        <server-group name="siccr" profile="full-ha-siccr">
60631:        <server-group name="siarc" profile="full-ha-siarc">
60679:        <server-group name="sitah-mon" profile="full-ha-sitah-mon">
60695:        <server-group name="sipes" profile="full-ha-sipes">
60712:        <server-group name="guia-sai" profile="full-ha">
60715:        <server-group name="siavl" profile="full-ha-siavl">
60722:        <server-group name="sigrr" profile="full-ha-sigrr">
60755:        <server-group name="sisrh" profile="full-ha-sisrh">
60762:        <server-group name="siapc" profile="full-ha-siapc">
60775:        <server-group name="siara" profile="full-ha-siara">
60805:        <server-group name="sipen" profile="full-ha-sipen">
60861:        <server-group name="teste_log" profile="full-ha">
60867:        <server-group name="sineb" profile="full-ha-sineb">
60915:        <server-group name="sigdr" profile="full-ha-sigdr">
60959:        <server-group name="sigct" profile="full-ha-sigct">
60975:        <server-group name="sinad" profile="full-ha-sinad">
60990:        <server-group name="siopi-apps" profile="full-ha-siopi-apps">
61201:        <server-group name="siopi-batch" profile="full-ha-siopi-batch">
61402:        <server-group name="sinaf" profile="full-ha-sinafweb3-git">
61445:        <server-group name="sicve-internet" profile="full-ha-sicve-internet">
61525:        <server-group name="simcd" profile="full-ha-simcd">
61532:        <server-group name="sirta" profile="full-ha-sirta">
61603:        <server-group name="sirta2" profile="full-ha-sirta2">
61671:        <server-group name="sirta3" profile="full-ha-sirta3">
61742:        <server-group name="sirta4" profile="full-ha-sirta4">
61813:        <server-group name="sirta5" profile="full-ha-sirta5">
61884:        <server-group name="sievj" profile="full-ha-sievj">
61896:        <server-group name="sigfi-ecr" profile="full-ha-sigfi-ecr">
61936:        <server-group name="siecm-pre-des" profile="full-ha-siecm-pre-des">
61976:        <server-group name="sicve-msw" profile="full-ha-sicve-msw">
62064:        <server-group name="siexc" profile="full-ha-siexc">
62090:        <server-group name="sisfw" profile="full-ha-sisfw">
62101:        <server-group name="sigdf" profile="full-ha-sigdf">
62112:        <server-group name="simph" profile="full-ha-simph">
62118:        <server-group name="sicli-app" profile="full-ha-sicli-app">
62179:        <server-group name="siatd-analise-pauta" profile="full-ha-siatd-analise-pauta">
62217:        <server-group name="sispe" profile="full-ha-sispe">
62224:        <server-group name="siatd-intranet" profile="full-ha-siatd-intranet">
62335:        <server-group name="siatd-internet" profile="full-ha-siatd-internet">
62431:        <server-group name="siatd-pauta-intranet" profile="full-ha-siatd-pauta-intranet">
62474:        <server-group name="siatd-pauta-internet" profile="full-ha-siatd-pauta-internet">
62515:        <server-group name="sicve-anexo" profile="full-ha-sicve-anexo">
62542:        <server-group name="sivep" profile="full-ha-sivep">
62569:        <server-group name="sifec-api" profile="full-ha-sifec-api">
62729:        <server-group name="sipld-teste" profile="full-ha-sipld-teste">
62768:        <server-group name="sigec-comercial" profile="full-ha-sigec-comercial">
62796:        <server-group name="jklnctd-sictd-digitalizar-intranet" profile="full-ha-jklnctd-sictd-digitalizar-intranet">
62884:        <server-group name="apdctd-sictd-intranet" profile="full-ha-apdctd-sictd-intranet">
62982:        <server-group name="sircl" profile="full-ha-sircl">
63036:        <server-group name="sictd-internet" profile="full-ha-sictd-internet">
63082:        <server-group name="sicem" profile="full-ha-sicem">
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$
[jboss@sbrdeapllx0001 configuration]$ grep -n '<server-group name=' domain.xml | grep -i 'sifec\|siccr'
57701:        <server-group name="sifec-intranet" profile="full-ha-sifec-intranet">
58040:        <server-group name="sifec-intranet2" profile="full-ha-sifec-intranet2">
58348:        <server-group name="sifec-intranet3" profile="full-ha-sifec-intranet3">
58651:        <server-group name="sifec-intranet4" profile="full-ha-sifec-intranet4">
58956:        <server-group name="sifec-intranet5" profile="full-ha-sifec-intranet5">
59253:        <server-group name="sifec-batch" profile="full-ha-sifec-batch">
59444:        <server-group name="sifec-internet" profile="full-ha-sifec-internet">
60594:        <server-group name="siccr" profile="full-ha-siccr">
62569:        <server-group name="sifec-api" profile="full-ha-sifec-api">
[jboss@sbrdeapllx0001 configuration]$
