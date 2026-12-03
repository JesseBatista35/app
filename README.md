Favor encaminhar preferencialmente ao Jessé Mouta Pereira Batista - P585600.

Ajsutar a release SIACG-agenda-gde (https://devops.caixa/projetos/Caixa/_release?definitionId=6743)

Infelizmente no momento da criação da release não escolhemos o template correto. Atualmente está OKD4 e precisamos ajustar para VM.

Favor configurar o EC DES para VM springboot. Imagino que o template seja algo como: springboot-caixa-release

Nesse momento somente DES. Assim que estiver validado é possível evoluir para TQS.

Adicionar também as tasks: NFS e CONTROL-M

Favor criar a library SIACG-AGENDA-GDE-DES com as informações  do arquivo Library_SIACG-AGENDA-GDE-DES.txt disponível no link:
   https://fontes.des.caixa/-/snippets/1126/raw/main/Library_SIACG-AGENDA-GDE-DES.txt?inline=false

A VM de destino em DES será uma nova VM.

Os dados do NFS estão na library citada acima.

Os dados do ControlM são:

Servidor de DES: https://controlmdesbaixa.caixa:8443/
Agente: A expectativa é que o agente Control-M esteja na VM e somente ele será startado pela esteira. A porta de comunicação do agente deve ser alguma padrão.

VM Linux
│
├── Control-M Agent
│
├── mensageria-dda.jar
├── importador-agenda.jar
├── importador-boletos-pagos.jar
├── conciliador-boletos.jar
└── exportador-boleto-dinamico.jar
