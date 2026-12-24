1. Na 214, onde você já está como root:

bash
/opt/httpd/sbin/httpd -f /opt/httpd/conf/httpd.conf -S 2>&1 | head -30
grep -rniE "sifec|fec-web|ServerName|ServerAlias|ProxyPass|BalancerMember|AdvertiseGroup|EnableMCPMReceive|JkMount|worker\..*host" /opt/httpd/conf* 2>/dev/null | grep -vE ":[0-9]+:[[:space:]]*#" | head -50
ls -laS /logs/httpd | head -15
Aparece sifec com ServerName e ProxyPass: temos a URL e o servidor do JBoss.
Só aparece xxxxxx.caixa: essas VMs são modelos sem uso, e o TQS real está em outro lugar.

2. Na janela do bastion, descubra para onde a URL de TQS aponta:

bash
for n in sifec sifec1 sifec2 sifec3 sifec4 sifec5; do for d in tqs.caixa tqs.intranet.caixa; do
  r=$(getent hosts $n.$d) && echo "$r"
done; done

Teste também no navegador: https://sifec.tqs.caixa/fec-web/
