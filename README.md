trocando a VM.

IPs:

Internet: caddeapllx2854 = 10.116.202.45 ✅ (tenho)
Boleto: não tenho o host/IP anotado — me passa (ou pega com hostname -i dentro dele)
Fonte (legado): 10.116.88.96

Comandos (rodar na VM do internet e depois na do boleto):

bash
sudo su -
mkdir -p /usr/share/fonts/lucida

# puxa as fontes Lucida do legado
scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/fonts/Lucida*.ttf' /usr/share/fonts/lucida/
scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/oblique-fonts/Lucida*.ttf' /usr/share/fonts/lucida/

chmod 644 /usr/share/fonts/lucida/*.ttf
fc-cache -f

# confirma
fc-list | grep -i lucida

# reinicia o JBoss
systemctl restart jboss-eap-standalone

Depois do restart, o fc-list tem que mostrar Lucida Sans e o PDF daquele módulo gerar normal.

Ordem sugerida:

Internet (10.116.202.45) — já pode fazer agora.
Boleto — me passa o host/IP que eu confirmo contigo (é onde mais vai usar, por causa das guias).

Lembrando: isso é fonte do SO, a esteira de config não persiste. Pra não perder numa recriação de VM, o ideal a médio prazo é o dev empacotar o font-extension do Jasper no WAR.

Me manda o fc-list depois de cada um que eu confirmo. Qual o host do boleto?
