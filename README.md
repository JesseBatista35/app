Com a autorização, dá para fazer. Entendo "o IP que estava antes" como o 192.168.243.3, o IP de backup original do 1790. É o que está no GestioIP e no InfraFácil e o que já está liberado nos dois exports do Isilon. Se o combinado com o Carlos foi outro IP, me avise antes de aplicar.

1. vCenter: só conferir, não mexer
O Network adapter 3 (MAC 00:50:56:82:24:9d) já está no NPRD_BKP-ap|VL3697, a mesma rede da placa original. Confirme que está com Connected marcado. Não precisa adicionar outra placa.

2. Confirmar que o IP continua livre (no 1790)

bash
sudo arping -D -I ens256 -c 3 192.168.243.3
s
O resultado tem que ser Recebida(s) 0 resposta(s).

3. Ver se a conexão é persistente

bash
nmcli -f NAME,DEVICE,FILENAME con show
Se a ens256 apontar para /etc/NetworkManager/system-connections/...:
bash
sudo nmcli con mod ens256 ipv4.method manual ipv4.addresses 192.168.243.3/19 ipv4.gateway "" ipv4.never-default yes
sudo nmcli con up ens256
Se apontar para /run/... ou vier vazia, crie uma conexão persistente para o IP não sumir no reboot:
bash
sudo nmcli con add type ethernet ifname ens256 con-name ens256-bkp \
  ipv4.method manual ipv4.addresses 192.168.243.3/19 ipv4.never-default yes ipv6.method disabled
sudo nmcli con up ens256-bkp

4. Validar

bash
ip -br addr show ens256
ip route get 192.168.224.102
timeout 5 bash -c '</dev/tcp/nfsctcnprd.ctc.caixa/2049' && echo "2049 OK"

O esperado:

a ens256 aparece com 192.168.243.3/19;
a rota sai por dev ens256;
o último comando imprime 2049 OK.

5. Rodar a release
O InfraFácil já está com 192.168.243.3, e o port group é o que o Terraform espera, então ele não deve mexer em nada.

Me manda a saída do passo 3 antes de aplicar o IP, para eu confirmar qual das duas opções usar.












[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo arping -D -I ens256 -c 3 192.168.243.3
[sudo] senha para p585600:
ARPING 192.168.243.3 de 0.0.0.0 ens256
Enviadas 3 sondas (3 broadcast(s))
Recebida(s) 0 resposta(s)
[p585600@caddeapllx1790 ~]$ nmcli -f NAME,DEVICE,FILENAME con show
NAME                         DEVICE  FILENAME
ens256                       ens256  /etc/sysconfig/network-scripts/ifcfg-ens256
VMware customization ens192  ens192  /etc/NetworkManager/system-connections/VMware-customization-ens192.nmconnection
lo                           lo      /run/NetworkManager/system-connections/lo.nmconnection
Conexão cabeada 1            --      /run/NetworkManager/system-connections/Conexão cabeada 1.nmconnection
VMware customization ens224  --      /etc/NetworkManager/system-connections/VMware-customization-ens224.nmconnection
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo nmcli con mod ens256 ipv4.method manual ipv4.addresses 192.168.243.3/19 ipv4.gateway "" ipv4.never-default
Erro: o valor para “ipv4.never-default” está faltando.
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo nmcli con up ens256
Erro: Ativação da conexão falhou: A configuração IP não pode estar reservada (nenhum endereço disponível, timeout, etc)
Dica: use “journalctl -xe NM_CONNECTION=9f45e94f-1726-dd68-8a33-8022f72b550f + NM_DEVICE=ens256” para obter mais detalhes.
[p585600@caddeapllx1790 ~]$
