Espere 1 ou 2 minutos e consulte de novo:

/host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet2_node1_lx0067:read-attribute(name=status)

Conforme o resultado:

STARTING ou STARTED: o restart seguiu normalmente. Espere até STARTED.
STOPPED ou DISABLED: ele parou e não subiu. Suba manualmente:
/host=azure_teste_dr_sbrdeapllx067/server-config=sifec-intranet2_node1_lx0067:start(blocking=false)
Ainda STOPPING depois de uns 5 minutos: ele travou no shutdown. Aí é preciso olhar o processo e o log no host sbrdeapllx067, e eu te passo os comandos.

O erro Node path format is wrong aconteceu porque você colou o comando de shell dentro do CLI. Como você já estava conectado, era só ignorar essa linha.
