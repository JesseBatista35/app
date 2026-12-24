1. Teste o TQS numa aba anônima nova e espere terminar de carregar:

https://sifec2.tqs.caixa/fec-web/
https://sifec.tqs.caixa/fec-web/
https://sifec3.tqs.caixa/fec-web/, e também o 4 e o 5
O que aparecer	Significado
Login com redirect_uri de tqs.caixa	Esse TQS está no ar
Tela azul com Erro ...	Está fora; o rodapé mostra o servidor
Não encontrado, ou carrega até dar timeout	A URL não existe ou a VIP não responde

2. No CMD do seu Windows, já que o bastion não resolveu nenhum nome:

nslookup sifec.tqs.caixa
nslookup sifec2.tqs.caixa
nslookup sifec2.des.caixa

O último serve de comparação. Se só ele resolver, a URL de TQS é outra, e ela deve estar na REQ.

3. As VMs 10.116.20.x: descarte. A 214 ainda tem a configuração de fábrica (ServerName __FQDN__, apontando para localhost:8080), sem nada do SIFEC. A 213 parece estar igual. O cadastro as reserva para o SIFEC, mas pelo visto nunca foram configuradas. Não inicie nada nelas.

4. SIFEC 3 de DES: já são 15:09. Na janela do DC:

bash
st sifec-intranet3_node1_lx067

Me mande o resultado do 1, do 2 e esse status. Se o SIFEC 3 caiu, o próximo passo é falar com o time do SIFEC sobre o módulo que trava.
