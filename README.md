
[domain@10.116.88.20:9999 /]
[domain@10.116.88.20:9999 /] quit

[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# cd /opt/jboss/jboss-eap/bin
[root@sbrdeapllx0001 bin]# C="./jboss-cli.sh --connect --controller=10.116.88.20:9999"
[root@sbrdeapllx0001 bin]# cd /opt/jboss/jboss-eap/bin
[root@sbrdeapllx0001 bin]# C="./jboss-cli.sh --connect --controller=10.116.88.20:9999"
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# for h in $($C --command="ls /host" </dev/null | tr -s ' \t' '\n'); do
>   $C --command="/host=$h/server-config=*:read-resource(include-runtime=true)" </dev/null \
>   | awk -F'"' -v h="$h" '$2=="server-config"{n=$4} $2=="auto-start"{a=$3} $2=="group"{g=$4} $2=="status"{print h" | "n" | "g" | auto-start"a" | "$4}'
> done > /tmp/status_domain.txt
[root@sbrdeapllx0001 bin]# wc -l /tmp/status_domain.txt
56 /tmp/status_domain.txt
[root@sbrdeapllx0001 bin]# grep -i fec /tmp/status_domain.txt
azure_teste_dr_sbrdeapllx067 | sifec-intranet2_node1_lx0067 | sifec-intranet2 | auto-start => true, | FAILED
azure_teste_dr_sbrdeapllx067 | sifec-intranet3_node1_lx067 | sifec-intranet3 | auto-start => true, | FAILED
azure_teste_dr_sbrdeapllx067 | sifec-intranet4_lx067 | sifec-intranet4 | auto-start => true, | FAILED
azure_teste_dr_sbrdeapllx067 | sifec-intranet5_lx0067 | sifec-intranet5 | auto-start => true, | FAILED
azure_teste_dr_sbrdeapllx067 | sifec-internet_node1_lx0067 | sifec-internet | auto-start => true, | FAILED
credito_cbrdeapllx242 | sifec-api_node1_lx242 | sifec-api | auto-start => false, | DISABLED
credito_sbrdeapllx0009 | sifec-intranet_node1_lx0009 | sifec-intranet | auto-start => true, | STARTED
[root@sbrdeapllx0001 bin]# echo "== Todas as que não estão no ar"
== Todas as que não estão no ar
[root@sbrdeapllx0001 bin]# grep -v "STARTED" /tmp/status_domain.txt
azure_teste_dr_sbrdeapllx067 | sifec-intranet2_node1_lx0067 | sifec-intranet2 | auto-start => true, | FAILED
azure_teste_dr_sbrdeapllx067 | sifec-intranet3_node1_lx067 | sifec-intranet3 | auto-start => true, | FAILED
azure_teste_dr_sbrdeapllx067 | sifec-intranet4_lx067 | sifec-intranet4 | auto-start => true, | FAILED
azure_teste_dr_sbrdeapllx067 | sifec-intranet5_lx0067 | sifec-intranet5 | auto-start => true, | FAILED
azure_teste_dr_sbrdeapllx067 | sifec-internet_node1_lx0067 | sifec-internet | auto-start => true, | FAILED
corporativo_sbrdeapllx0010 | sigct_node1_lx0010 | sigct | auto-start => true, | FAILED
corporativo_sbrdeapllx0010 | siatd-internet_node1_lx0010 | siatd-internet | auto-start => true, | FAILED
corporativo_sbrdeapllx0010 | siatd-intranet_node1_lx0010 | siatd-intranet | auto-start => true, | FAILED
corporativo_sbrdeapllx0010 | siatd-pauta-intranet_node1_lx0010 | siatd-pauta-intranet | auto-start => false, | DISABLED
corporativo_sbrdeapllx0010 | siatd-pauta-internet_node1_lx0010 | siatd-pauta-internet | auto-start => false, | DISABLED
corporativo_sbrdeapllx0010 | siatd_node1_lx0010 | siatd | auto-start => true, | FAILED
corporativo_sbrdeapllx0010 | siatd-analise-pauta_node1_lx0010 | siatd-analise-pauta | auto-start => false, | DISABLED
credito_cbrdeapllx242 | sifec-api_node1_lx242 | sifec-api | auto-start => false, | DISABLED
credito_sbrdeapllx0009 | sipon_node1_lx0009 | sipon | auto-start => false, | DISABLED
credito_sbrdeapllx0009 | sineb_node1_lx0009 | sineb | auto-start => false, | DISABLED
habitacao_sbrdeapllx0004 | sigch_node1_lx0004 | sigch | auto-start => false, | DISABLED
habitacao_sbrdeapllx0004 | simph_node1_lx0004 | simph | auto-start => false, | DISABLED
habitacao_sbrdeapllx0004 | siccr_node1_lx0004 | siccr | auto-start => false, | DISABLED
habitacao_sbrdeapllx0004 | sigcr_node1_lx0004 | sigcr | auto-start => false, | DISABLED
habitacao_sbrdeapllx0004 | sigtc_node1_lx0004 | sigcr | auto-start => false, | DISABLED
habitacao_sbrdeapllx0005 | sicve-api_node1_lx0005 | sicve-api | auto-start => false, | DISABLED
habitacao_sbrdeapllx0005 | sicve-internet_node1_lx0011 | sicve-internet | auto-start => false, | DISABLED
habitacao_sbrdeapllx0005 | sicve_node1_lx0011 | sicve | auto-start => false, | DISABLED
habitacao_sbrdeapllx0005 | sicve-msw-intranet_node1_lx0011 | sicve-msw | auto-start => false, | DISABLED
habitacao_sbrdeapllx0005 | sicve-anexo_node1_lx0011 | sicve-anexo | auto-start => false, | DISABLED
negocial_sbrdeapllx0003 | sirta_node1_lx0003 | sirta | auto-start => false, | DISABLED
negocial_sbrdeapllx0003 | sirta2_node1_lx0003 | sirta2 | auto-start => false, | DISABLED
negocial_sbrdeapllx0003 | sirta3_node1_lx0003 | sirta3 | auto-start => false, | DISABLED
negocial_sbrdeapllx0003 | sirta4_node1_lx0003 | sirta4 | auto-start => false, | DISABLED
negocial_sbrdeapllx0003 | sirta5_node1_lx0003 | sirta5 | auto-start => false, | DISABLED
risco_sbrdeapllx093 | siopi-batch_node1_lx0093 | siopi-batch | auto-start => true, | FAILED
risco_sbrdeapllx093 | siopi-apps_node1_lx0093 | siopi-apps | auto-start => true, | FAILED
risco_sbrdeapllx093 | sipld-teste_node1_lx0093 | sipld-teste | auto-start => false, | DISABLED
risco_sbrdeapllx093 | sigfi_node1_lx0093 | sigfi | auto-start => false, | DISABLED
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]#
[root@sbrdeapllx0001 bin]# awk '/<server-group /{g=tolower($0)~/fec/} g && /<server-group |<deployment /' /opt/jboss/jboss-eap/dc/configuration/domain.xml
        <server-group name="sifec-intranet" profile="full-ha-sifec-intranet">
                <deployment name="framework_sisgd-1.0.0" runtime-name="framework_sisgd.jar"/>
                <deployment name="ojdbc6.jar" runtime-name="ojdbc6.jar"/>
                <deployment name="jconn4.jar" runtime-name="jconn4.jar"/>
                <deployment name="wmq.jmsra.rar" runtime-name="wmq.jmsra.rar"/>
                <deployment name="framework-2.0.1-des.jar" runtime-name="framework.jar"/>
                <deployment name="guia.ear" runtime-name="guia.ear"/>
                <deployment name="SQLSERVER-sqljdbc4.jar" runtime-name="SQLSERVER-sqljdbc4.jar"/>
                <deployment name="SIFEC-EMP-MGE" runtime-name="mge-1.0.0-b14.ear"/>
                <deployment name="SICCR-TRIBUTOS" runtime-name="sifec-tributos-1.1.0-b7.ear"/>
                <deployment name="SICCR-MINUTAS" runtime-name="sifec-minutaGarantias-1.0.0-b36.ear"/>
                <deployment name="SIFEC-IR" runtime-name="sifec-ir-1.3.0.1-b36.ear"/>
                <deployment name="SICCR-BDCAIXA" runtime-name="sifec-bdcaixa-2.0.1-b39.ear"/>
                <deployment name="SIBAN-CONSTRUCARD" runtime-name="construcard-ma-1.0.0-b5.ear"/>
                <deployment name="SICCR-DOCUMENTOS" runtime-name="SIFEC-MANTERDOCUMENTO-2.2.7-b91.ear"/>
                <deployment name="SIEMP-EMPRESAS" runtime-name="empresas-1.2.3-b15.ear"/>
                <deployment name="SIAPX_JavaWeb" runtime-name="sifec-apx-1.7.9.4-b40.ear"/>
                <deployment name="SIFEC-NOVOEX" runtime-name="sifec-novoex-0.0.0.1-b32.ear"/>
                <deployment name="SIFEC-BNDES-ONLINE" runtime-name="sifec-bndes-1.1.0-b8.ear"/>
                <deployment name="SICCR-INTEGRACAO" runtime-name="componente-calculo-web-1.0.0-b74.war"/>
                <deployment name="SIFEC-MINUTAS-FRONT" runtime-name="gerenciador-minutas-web-1.0.0-b14.ear"/>
                <deployment name="SILCR" runtime-name="silcr-1.19.0-b152.ear"/>
                <deployment name="SIFEC-CCR-API" runtime-name="originacao-api-parent-1.0.0-b9.ear"/>
                <deployment name="idmsjdbc.jar" runtime-name="idmsjdbc.jar"/>
                <deployment name="SIFEC-PEN" runtime-name="pen-1.1.0.4-b25.ear"/>
                <deployment name="SIRUR" runtime-name="sifec-sirur-2.9.3-b928.ear"/>
                <deployment name="idmsjdbc-17.1.4.0.jar" runtime-name="idmsjdbc-17.1.4.0.jar"/>
                <deployment name="SIFEC-GARANTIAS" runtime-name="garantias-1.9.0-b187.ear"/>
                <deployment name="SICCR-HUB-FRONTEND" runtime-name="hub-web-1.4.0-b378.ear"/>
                <deployment name="SIFEC-CONSTRUCARD" runtime-name="construcard-1.23.1.2-b64.ear"/>
                <deployment name="ojdbc7-12.1.0.2.jar" runtime-name="ojdbc7-12.1.0.2.jar"/>
                <deployment name="jconn42.jar" runtime-name="jconn42.jar"/>
                <deployment name="SIBAN-MCM" runtime-name="mcm-1.0.1.23-b47.ear"/>
                <deployment name="SIFEC-INTEGRACAO" runtime-name="componente-dataprev-web-1.0.0-b488.war"/>
                <deployment name="SIFEC-BAN" runtime-name="sifec-ban-1.8.1-b122.ear"/>
                <deployment name="ojdbc8-19.19.0.0.jar" runtime-name="ojdbc8-19.19.0.0.jar"/>
                <deployment name="SIFEC" runtime-name="fec-2.160.0.0-b2436.ear"/>
                <deployment name="SIFEC-RURAL" runtime-name="rural-3.0.4-b2478.ear"/>
                <deployment name="SIFEC-EMP" runtime-name="emp-4.0.0-b1540.ear"/>
                <deployment name="SICCR-PJ" runtime-name="sifec-ccr-pj-8.44.0.1-b5941.ear"/>
                <deployment name="SICCR-PARAMETROS" runtime-name="sifec-ccr-parametros-3.4.0.2-b1229.ear"/>
                <deployment name="SIFEC-CCR" runtime-name="SIFEC-CCR-6.6.0-b4623.ear"/>
                <deployment name="SICDT-FEC" runtime-name="sifec-cdt-00017782.001-b2487.ear"/>
        <server-group name="sifec-intranet2" profile="full-ha-sifec-intranet2">
                <deployment name="framework_sisgd-1.0.0" runtime-name="framework_sisgd.jar"/>
                <deployment name="ojdbc6.jar" runtime-name="ojdbc6.jar"/>
                <deployment name="jconn4.jar" runtime-name="jconn4.jar"/>
                <deployment name="wmq.jmsra.rar" runtime-name="wmq.jmsra.rar"/>
                <deployment name="framework-2.0.1-des.jar" runtime-name="framework.jar"/>
                <deployment name="guia.ear" runtime-name="guia.ear"/>
                <deployment name="SQLSERVER-sqljdbc4.jar" runtime-name="SQLSERVER-sqljdbc4.jar"/>
                <deployment name="SIRUR2" runtime-name="sifec-sirur-0.5.0.1-0.5.0.1-b231.ear"/>
                <deployment name="SICCR-DOCUMENTOS2" runtime-name="SIFEC-MANTERDOCUMENTO-2.2.7-b94.ear"/>
                <deployment name="SIFEC-MINUTA-API2" runtime-name="gerenciador-minutas-api-1.0.0-b97.ear"/>
                <deployment name="idmsjdbc.jar" runtime-name="idmsjdbc.jar"/>
                <deployment name="idmsjdbc-17.1.4.0.jar" runtime-name="idmsjdbc-17.1.4.0.jar"/>
                <deployment name="SIFEC-GARANTIAS2" runtime-name="garantias-1.9.0-b186.ear"/>
                <deployment name="ojdbc7-12.1.0.2.jar" runtime-name="ojdbc7-12.1.0.2.jar"/>
                <deployment name="SIBAN-MCM2" runtime-name="mcm-1.0.0.25-b45.ear"/>
                <deployment name="SIFEC-INTEGRACAO2" runtime-name="componente-dataprev-web-1.0.0-b491.war"/>
                <deployment name="SIFEC-ORIGINACAO2" runtime-name="sifec-originacao-3.11.1-b344.ear"/>
                <deployment name="SIFEC-BAN2" runtime-name="sifec-ban-1.8.1-b120.ear"/>
                <deployment name="SICDT-FEC2" runtime-name="sifec-cdt-3.22.1-b2421.ear"/>
                <deployment name="ojdbc8-19.19.0.0.jar" runtime-name="ojdbc8-19.19.0.0.jar"/>
                <deployment name="SICCR-HUB-FRONTEND2" runtime-name="hub-web-1.10.0.1-b418.ear"/>
                <deployment name="SICCR-HUB-BACKEND2" runtime-name="hub-api-2.2.0-b809.ear"/>
                <deployment name="SIFEC-CCR2" runtime-name="SIFEC-CCR-6.5.0-b4597.ear"/>
                <deployment name="SIFEC-EMP2" runtime-name="emp-3.95.0.1-b1498.ear"/>
                <deployment name="SIFEC-RURAL2" runtime-name="rural-2.115.0.1-b2453.ear"/>
                <deployment name="SIFEC2" runtime-name="fec-2.162.0.1-b2506.ear"/>
                <deployment name="SICCR-PJ2" runtime-name="sifec-ccr-pj-8.42.0.2-b5947.ear"/>
        <server-group name="sifec-intranet3" profile="full-ha-sifec-intranet3">
                <deployment name="framework_sisgd-1.0.0" runtime-name="framework_sisgd.jar"/>
                <deployment name="ojdbc6.jar" runtime-name="ojdbc6.jar"/>
                <deployment name="jconn4.jar" runtime-name="jconn4.jar"/>
                <deployment name="wmq.jmsra.rar" runtime-name="wmq.jmsra.rar"/>
                <deployment name="framework-2.0.1-des.jar" runtime-name="framework.jar"/>
                <deployment name="guia.ear" runtime-name="guia.ear"/>
                <deployment name="SQLSERVER-sqljdbc4.jar" runtime-name="SQLSERVER-sqljdbc4.jar"/>
                <deployment name="SICCR-DOCUMENTOS3" runtime-name="SIFEC-MANTERDOCUMENTO-2.2.7-b88.ear"/>
                <deployment name="idmsjdbc.jar" runtime-name="idmsjdbc.jar"/>
                <deployment name="SIFEC-GARANTIAS3" runtime-name="garantias-1.8.0.2-b178.ear"/>
                <deployment name="idmsjdbc-17.1.4.0.jar" runtime-name="idmsjdbc-17.1.4.0.jar"/>
                <deployment name="SIFEC-INTEGRACAO3" runtime-name="componente-srcc-web-1.0.0-b449.war"/>
                <deployment name="SICCR-HUB-FRONTEND3" runtime-name="hub-web-1.7.0-b397.ear"/>
                <deployment name="ojdbc7-12.1.0.2.jar" runtime-name="ojdbc7-12.1.0.2.jar"/>
                <deployment name="SICCR-HUB-BACKEND3" runtime-name="hub-api-1.18.0-b744.ear"/>
                <deployment name="SIFEC-BAN3" runtime-name="sifec-ban-1.7.0-b117.ear"/>
                <deployment name="ojdbc8-19.19.0.0.jar" runtime-name="ojdbc8-19.19.0.0.jar"/>
                <deployment name="SIFEC-ORIGINACAO3" runtime-name="sifec-originacao-4.0.0-b377.ear"/>
                <deployment name="SIFEC-CCR3" runtime-name="SIFEC-CCR-6.5.0-b4605.ear"/>
                <deployment name="SIFEC-RURAL3" runtime-name="rural-2.115.0.1-b2454.ear"/>
                <deployment name="SIFEC-EMP3" runtime-name="emp-3.98.0.0-b1530.ear"/>
                <deployment name="SICCR-PARAMETROS3" runtime-name="sifec-ccr-parametros-3.3.1.1-b1218.ear"/>
                <deployment name="SICCR-PJ3" runtime-name="sifec-ccr-pj-8.42.0.2-b5945.ear"/>
                <deployment name="SIFEC3" runtime-name="fec-2.162.0.1-b2507.ear"/>
                <deployment name="SICDT-FEC3" runtime-name="sifec-cdt-3.24.3-b2484.ear"/>
        <server-group name="sifec-intranet4" profile="full-ha-sifec-intranet4">
                <deployment name="framework_sisgd-1.0.0" runtime-name="framework_sisgd.jar"/>
                <deployment name="ojdbc6.jar" runtime-name="ojdbc6.jar"/>
                <deployment name="jconn4.jar" runtime-name="jconn4.jar"/>
                <deployment name="wmq.jmsra.rar" runtime-name="wmq.jmsra.rar"/>
                <deployment name="framework-2.0.1-des.jar" runtime-name="framework.jar"/>
                <deployment name="guia.ear" runtime-name="guia.ear"/>
                <deployment name="SQLSERVER-sqljdbc4.jar" runtime-name="SQLSERVER-sqljdbc4.jar"/>
                <deployment name="idmsjdbc.jar" runtime-name="idmsjdbc.jar"/>
                <deployment name="SIFEC-GARANTIAS4" runtime-name="garantias-1.8.0.3-b183.ear"/>
                <deployment name="SIFEC-INTEGRACAO4" runtime-name="componente-dataprev-web-1.0.0-b385.war"/>
                <deployment name="SIFEC-FBN4" runtime-name="sifec-fbn-1.0.1.0-b84.ear"/>
                <deployment name="idmsjdbc-17.1.4.0.jar" runtime-name="idmsjdbc-17.1.4.0.jar"/>
                <deployment name="SICCR-HUB-FRONTEND4" runtime-name="hub-web-1.4.0-b383.ear"/>
                <deployment name="ojdbc7-12.1.0.2.jar" runtime-name="ojdbc7-12.1.0.2.jar"/>
                <deployment name="SICCR-HUB-BACKEND4" runtime-name="hub-api-1.18.0-b745.ear"/>
                <deployment name="SIFEC-BAN4" runtime-name="sifec-ban-1.7.0-b104.ear"/>
                <deployment name="SIFEC-CCR4" runtime-name="SIFEC-CCR-4.24.1-b4437.ear"/>
                <deployment name="ojdbc8-19.19.0.0.jar" runtime-name="ojdbc8-19.19.0.0.jar"/>
                <deployment name="SICDT-FEC4" runtime-name="sifec-cdt-3.23.5.5-b2449.ear"/>
                <deployment name="SIFEC4" runtime-name="fec-2.161.2.202612010950-b2499.ear"/>
                <deployment name="SIFEC-EMP4" runtime-name="emp-3.98.1.2-b1538.ear"/>
                <deployment name="SICCR-PARAMETROS4" runtime-name="sifec-ccr-parametros-3.4.0.1-b1216.ear"/>
                <deployment name="SICCR-PJ4" runtime-name="sifec-ccr-pj-8.43.0.5-b5944.ear"/>
        <server-group name="sifec-intranet5" profile="full-ha-sifec-intranet5">
                <deployment name="framework_sisgd-1.0.0" runtime-name="framework_sisgd.jar"/>
                <deployment name="ojdbc6.jar" runtime-name="ojdbc6.jar"/>
                <deployment name="jconn4.jar" runtime-name="jconn4.jar"/>
                <deployment name="wmq.jmsra.rar" runtime-name="wmq.jmsra.rar"/>
                <deployment name="framework-2.0.1-des.jar" runtime-name="framework.jar"/>
                <deployment name="guia.ear" runtime-name="guia.ear"/>
                <deployment name="SQLSERVER-sqljdbc4.jar" runtime-name="SQLSERVER-sqljdbc4.jar"/>
                <deployment name="idmsjdbc.jar" runtime-name="idmsjdbc.jar"/>
                <deployment name="idmsjdbc-17.1.4.0.jar" runtime-name="idmsjdbc-17.1.4.0.jar"/>
                <deployment name="ojdbc7-12.1.0.2.jar" runtime-name="ojdbc7-12.1.0.2.jar"/>
                <deployment name="SICCR-HUB-FRONTEND5" runtime-name="hub-web-1.10.0.1-b417.ear"/>
                <deployment name="SIFEC-INTEGRACAO5" runtime-name="componente-dataprev-web-1.0.0-b490.war"/>
                <deployment name="SIFEC-BAN5" runtime-name="sifec-ban-1.8.1-b119.ear"/>
                <deployment name="ojdbc8-19.19.0.0.jar" runtime-name="ojdbc8-19.19.0.0.jar"/>
                <deployment name="SIFEC-ORIGINACAO5" runtime-name="sifec-originacao-4.0.0-b376.ear"/>
                <deployment name="SIFEC-EMP5" runtime-name="emp-3.98.0.0-b1514.ear"/>
                <deployment name="SIFEC5" runtime-name="fec-2.160.0.0-b2495.ear"/>
                <deployment name="SIFEC-RURAL5" runtime-name="rural-2.115.2.0-b2463.ear"/>
                <deployment name="SICCR-HUB-BACKEND5" runtime-name="hub-api-2.2.0-b813.ear"/>
                <deployment name="SICDT-FEC5" runtime-name="sifec-cdt-00017782.002-b2475.ear"/>
                <deployment name="SIFEC-CCR5" runtime-name="SIFEC-CCR-6.6.0-b4622.ear"/>
                <deployment name="SICCR-PARAMETROS5" runtime-name="sifec-ccr-parametros-3.4.0.1-b1224.ear"/>
                <deployment name="SICCR-PJ5" runtime-name="sifec-ccr-pj-9.0.0-b5943.ear"/>
        <server-group name="sifec-batch" profile="full-ha-sifec-batch">
                <deployment name="framework_sisgd-1.0.0" runtime-name="framework_sisgd.jar"/>
                <deployment name="ojdbc6.jar" runtime-name="ojdbc6.jar"/>
                <deployment name="jconn4.jar" runtime-name="jconn4.jar"/>
                <deployment name="wmq.jmsra.rar" runtime-name="wmq.jmsra.rar"/>
                <deployment name="framework-2.0.1-des.jar" runtime-name="framework.jar"/>
                <deployment name="guia.ear" runtime-name="guia.ear"/>
                <deployment name="SQLSERVER-sqljdbc4.jar" runtime-name="SQLSERVER-sqljdbc4.jar"/>
                <deployment name="SIFEC-BATCH" runtime-name="fec-2.47.0.0-b2.ear"/>
                <deployment name="ojdbc7-12.1.0.2.jar" runtime-name="ojdbc7-12.1.0.2.jar"/>
        <server-group name="sifec-internet" profile="full-ha-sifec-internet">
                <deployment name="framework_sisgd-1.0.0" runtime-name="framework_sisgd.jar"/>
                <deployment name="ojdbc6.jar" runtime-name="ojdbc6.jar"/>
                <deployment name="jconn4.jar" runtime-name="jconn4.jar"/>
                <deployment name="wmq.jmsra.rar" runtime-name="wmq.jmsra.rar"/>
                <deployment name="framework-2.0.1-des.jar" runtime-name="framework.jar"/>
                <deployment name="guia.ear" runtime-name="guia.ear"/>
                <deployment name="SQLSERVER-sqljdbc4.jar" runtime-name="SQLSERVER-sqljdbc4.jar"/>
                <deployment name="SIFEC-INTERNET-EMP" runtime-name="emp-3.2.3-b3.ear"/>
                <deployment name="SIRUR-INTERNET" runtime-name="sifec-sirur-3.5.10.1-b187.ear"/>
                <deployment name="SICCR-PJ-INTERNET" runtime-name="sifec-ccr-pj-5.8.0.1-b72.ear"/>
                <deployment name="ojdbc7-12.1.0.2.jar" runtime-name="ojdbc7-12.1.0.2.jar"/>
                <deployment name="SIFEC-INTERNET" runtime-name="fec-2.2.0.2-b132.ear"/>
        <server-group name="sifec-api" profile="full-ha-sifec-api">
                <deployment name="framework_sisgd-1.0.0" runtime-name="framework_sisgd.jar"/>
                <deployment name="ojdbc6.jar" runtime-name="ojdbc6.jar"/>
                <deployment name="jconn4.jar" runtime-name="jconn4.jar"/>
                <deployment name="wmq.jmsra.rar" runtime-name="wmq.jmsra.rar"/>
                <deployment name="framework-2.0.1-des.jar" runtime-name="framework.jar"/>
                <deployment name="SQLSERVER-sqljdbc4.jar" runtime-name="SQLSERVER-sqljdbc4.jar"/>
                <deployment name="SIFEC-API" runtime-name="fec-2.50.0.0-b6.ear"/>
                <deployment name="ojdbc7-12.1.0.2.jar" runtime-name="ojdbc7-12.1.0.2.jar"/>
[root@sbrdeapllx0001 bin]#
