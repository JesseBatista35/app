Boa tarde! Verifiquei o batch legado do SIGEC Portabilidade (DES) no SBRDEAPLLX104. Ele está parado, e o Host Controller desse servidor está fora desde 13/12. Também desativei a inicialização automática da instância, para ela não voltar a concorrer com a versão nova.

Os IPs 10.116.98.52 e 10.116.98.53 informados são dos servidores Apache (SBRDEAPRLX052 e 053), e o batch não roda neles. O SBRDEAPLLX104 é o 10.116.94.211. Também não há outra instância do SIGEC Portabilidade nos servidores ativos desse domínio JBoss.

Podem refazer o teste da versão nova, por favor? Se algum lançamento ainda for consumido indevidamente, me enviem o identificador, a data e a hora. E o sigec-portabilidade2 legado, no mesmo servidor, também deve ficar desativado?
