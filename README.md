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



<img width="1853" height="1041" alt="image" src="https://github.com/user-attachments/assets/39d17f42-2891-4e6d-9e8a-23daa29fd9da" />

sifec2
<img width="1876" height="1075" alt="image" src="https://github.com/user-attachments/assets/691b41f1-3e8d-410c-916d-b0af7a3a9be0" />


<img width="1869" height="1071" alt="image" src="https://github.com/user-attachments/assets/0e385ce1-d8c9-4f90-abff-75bc4dd4845b" />

o 2 e 3 e 4 funciona
Microsoft Windows [versão 10.0.26200.9911]
(c) Microsoft Corporation. Todos os direitos reservados.

C:\Users\p585600>nslookup sifec.tqs.caixa
Servidor:  dfaddssd001.corp.caixa.gov.br
Address:  10.222.149.10

Nome:    sifec.tqs.caixa
Address:  10.116.16.25


C:\Users\p585600>nslookup sifec2.tqs.caixa
Servidor:  dfaddssd001.corp.caixa.gov.br
Address:  10.222.149.10

Nome:    sifec2.tqs.caixa
Address:  10.116.16.25


C:\Users\p585600>nslookup sifec2.des.caixa
Servidor:  dfaddssd001.corp.caixa.gov.br
Address:  10.222.149.10

Nome:    sifec2.des.caixa
Address:  10.116.81.66


C:\Users\p585600>
