1. Saia do Apache e entre no Domain Controller
bash
exit
exit
ssh p585600@10.116.89.0
sudo su
hostname

Tem que aparecer sbrdeapllx069. Se aparecer outro nome, pare aí.

2. Abra o CLI
bash
/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=10.116.89.0:9999

O prompt muda para algo como [domain@10.116.89.0:9999 /]. Só continue quando ele aparecer.

3. Dentro do CLI, só consulte
/host=sbrdeapllx104_credito/server-config=sigec-portabilidade-batch_node1_lx104:read-resource(include-runtime=true)
4. Em outra janela, veja o processo no LX104
bash
ssh p585600@10.116.94.211
hostname; ps -ef | grep -i 'sigec-portabilidade' | grep -v grep | cut -c1-250

Me mande as saídas do 3 e do 4 antes de rodar o write-attribute e o stop. Se o batch estiver ativo lá, esses dois são o próximo passo, no mesmo CLI. Enquanto isso, vale confirmar com o solicitante que ninguém mais usa o batch legado em DES.
