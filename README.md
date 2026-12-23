[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ L=/infra_app/logs/sicnl
[p585600@srjdeapllx156 ~]$ ls -lht $L | head -15
total 168K
-rw-r--r-- 1 spjbodr2 jboss 167K Dec 23 04:12 server-srjdeapllx156_sicnl_inter_8083.log
-rw-r--r-- 1 spjbodr2 jboss    0 Dec 23 01:11 srjdeapllx156_sicnl_inter_8083.log
[p585600@srjdeapllx156 ~]$ grep -c "Token is not active" $L/*.log*
/infra_app/logs/sicnl/server-srjdeapllx156_sicnl_inter_8083.log:0
/infra_app/logs/sicnl/srjdeapllx156_sicnl_inter_8083.log:0
[p585600@srjdeapllx156 ~]$ grep -h "Token is not active" $L/*.log* | sort | tail -10
[p585600@srjdeapllx156 ~]$ grep -hE "PKIX|SSLHandshake|CertificateExpired|publicKey|Invalid token" $L/*.log* | sort | tail -20
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ date -u; curl -skI --noproxy '*' https://logindes.caixa.gov.br/auth/ | grep -i '^date'
Wed Dec 23 19:14:02 UTC 2026
Date: Wed, 23 Dec 2026 19:14:03 GMT
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$
[p585600@srjdeapllx156 ~]$ sed -n '2288,2305p' $J/domain/configuration/domain.xml | sed -E 's#(<credential[^>]*>)[^<]*#\1***#'
            <subsystem xmlns="urn:jboss:domain:jsr77:1.0"/>
            <subsystem xmlns="urn:jboss:domain:sar:1.0"/>
            <subsystem xmlns="urn:jboss:domain:keycloak:1.1">
                <secure-deployment name="sicnl-web.war">
                    <realm>internet</realm>
                    <resource>cli-web-cnl</resource>
                    <public-client>true</public-client>
                    <auth-server-url>https://logindes.caixa.gov.br/auth</auth-server-url>
                    <ssl-required>EXTERNAL</ssl-required>
                </secure-deployment>
            </subsystem>
        </profile>
        <profile name="siaud">
            <subsystem xmlns="urn:jboss:domain:logging:3.0">
                <console-handler name="CONSOLE">
                    <level name="INFO"/>
                    <formatter>
                        <named-formatter name="COLOR-PATTERN"/>
[p585600@srjdeapllx156 ~]$ echo | openssl s_client -connect logindes.caixa.gov.br:443 -servername logindes.caixa.gov.br 2>/dev/null | openssl x509 -noout -subject -issuer -dates
subject= /CN=logindes.caixa.gov.br
issuer= /C=GB/O=Sectigo Limited/CN=Sectigo Public Server Authentication CA DV R36
notBefore=Nov 18 00:00:00 2026 GMT
notAfter=Jun  4 23:59:59 2027 GMT
[p585600@srjdeapllx156 ~]$ /opt/open/java/jdk1.8.0_261/bin/keytool -list -v -keystore /infra_app/config/sicnl/cacerts -storepass changeit 2>/dev/null | grep -E 'Alias name|Owner:|Valid from'
Alias name: acicptestessub
Owner: CN=AC Icptestes Sub, O=Caixa Economica Federal, C=BR
Valid from: Fri Dec 23 12:47:17 BRT 2022 until: Tue Dec 23 12:05:14 BRT 2042
Alias name: webdavdescorerjcaixa.crt
Owner: CN=webdav.des.corerj.caixa, OU=AC Corporativa Aplicacoes v4, O=Caixa Economica Federal, C=BR
Valid from: Tue Feb 19 15:49:33 BRT 2019 until: Sun Feb 18 15:49:33 BRT 2024
Alias name: globalsign_root_ca_r1
Owner: CN=GlobalSign Root CA, OU=Root CA, O=GlobalSign nv-sa, C=BE
Valid from: Tue Sep 01 09:00:00 BRT 1998 until: Fri Jan 28 09:00:00 BRT 2028
Alias name: validcertificadorarsadvsslca
Owner: CN=Valid Certificadora RSA DV SSL CA, O=Valid Certificadora Digital LTDA, C=BR
Valid from: Tue Aug 01 21:00:00 BRT 2023 until: Mon Aug 01 20:59:59 BRT 2033
Alias name: sectigopublicserverauthenticationca
Owner: CN=Sectigo Public Server Authentication CA DV R36, O=Sectigo Limited, C=GB
Valid from: Sun Mar 21 21:00:00 BRT 2021 until: Fri Mar 21 20:59:59 BRT 2036
Alias name: webdav.des.corerj.caixa-2026
Owner: CN=webdav.des.corerj.caixa, O=Caixa Economica Federal, C=BR
Valid from: Mon Jan 15 18:00:31 BRT 2024 until: Mon Jan 15 18:10:31 BRT 2029
Alias name: alphassl_ca_sha256_g2
Owner: CN=AlphaSSL CA - SHA256 - G2, O=GlobalSign nv-sa, C=BE
Valid from: Thu Feb 20 07:00:00 BRT 2014 until: Tue Feb 20 07:00:00 BRT 2024
Alias name: usertrustrsaaaaca
Owner: CN=USERTrust RSA Certification Authority, O=The USERTRUST Network, L=Jersey City, ST=New Jersey, C=US
Valid from: Mon Mar 11 21:00:00 BRT 2019 until: Sun Dec 31 20:59:59 BRT 2028
Alias name: alphasslrootcertificate
Owner: CN=Alpha CA, O=Alpha, OU=Alpha CA
Valid from: Wed Apr 11 09:00:00 BRT 2007 until: Tue Apr 11 09:00:00 BRT 2017
Alias name: logindes.caixa.gov.br
Owner: CN=logindes.caixa.gov.br
Valid from: Tue Apr 28 16:33:36 BRT 2020 until: Fri Apr 29 16:33:36 BRT 2022
Alias name: aaacertificateservices
Owner: CN=AAA Certificate Services, O=Comodo CA Limited, L=Salford, ST=Greater Manchester, C=GB
Valid from: Wed Dec 31 22:00:00 BRST 2003 until: Sun Dec 31 20:59:59 BRT 2028
Alias name: webdav.des.corerj.caixa
Owner: CN=webdav.des.corerj.caixa, O=Caixa Economica Federal, C=BR
Valid from: Mon Jan 15 18:00:31 BRT 2024 until: Mon Jan 15 18:10:31 BRT 2029
Alias name: desanalyticsmobilidadecaixagovbr
Owner: CN=des.analytics.mobilidade.caixa.gov.br, OU=InstantSSL, OU=Hosted by Comodo Brasil Tecnologia LTDA, O=Caixa Economica Federal, STREET=SBS Q 4 Bloco A Lote 3/4 - PRESI/GECOL 21 andar, L=Brasilia, ST=Distrito Federal, OID.2.5.4.17=70092-900, C=BR
Valid from: Thu May 10 21:00:00 BRT 2018 until: Sun Jun 14 20:59:59 BRT 2020
Alias name: acicptestesraiz
Owner: CN=AC Icptestes Raiz, O=Caixa Economica Federal, C=BR
Valid from: Fri Dec 23 11:55:17 BRT 2022 until: Tue Dec 23 12:05:14 BRT 2042
Alias name: sectigopublicserverauthenticationrootr46
Owner: CN=Sectigo Public Server Authentication Root R46, O=Sectigo Limited, C=GB
Valid from: Sun Mar 21 21:00:00 BRT 2021 until: Wed Mar 21 20:59:59 BRT 2046
[p585600@srjdeapllx156 ~]$
