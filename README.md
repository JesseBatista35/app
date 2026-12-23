uliano, preciso de uma ação no vCenter 10.122.144.195 para liberar o SIGEC-comercial-web TQS. A VM CADDEAPLLX1893 parece ter sido criada pelo apply interrompido em 18/12 e está fora do state do Terraform. Por isso nem o destroy a remove, e o apply falha com "name already exists".

Você pode confirmar nos eventos que ela foi criada em 18/12 por volta das 23:50 e que não há nada nela para guardar? Se estiver certo, pode desligar, desconectar as duas placas de rede e renomear para CADDEAPLLX1893_OLD_20261223? Depois eu rodo a release, que cria a VM nova com os mesmos IPs.
