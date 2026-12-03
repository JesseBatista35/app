Solicitamos padronizar o SICOW NIA OKD

Ao acessar o módulo na esteira, ocorre erro 404 Not Found.


Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082545609
Criado em	 03/12/2026 13:41:37
Criado por	 F730914
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Erro permanece

Solicitamos, por gentileza, a avaliação e implementação do ajuste de contexto da aplicação pela equipe de infraestrutura, de forma que o acesso possa ocorrer diretamente pela URL raiz, conforme necessidade identificada.

Caso seja necessária alguma adequação adicional por parte da equipe de desenvolvimento, pedimos a gentileza de detalhar os requisitos técnicos para que possamos providenciar os ajustes necessários.

Ficamos no aguardo do retorno sobre a viabilidade e os procedimentos para atendimento da solicitação.
ID da Ordem de Trabalho	 WO0000082545609
Criado em	 03/12/2026 13:08:45
Criado por	 P981778
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 À CAIXA,


Foram validados os componentes de infraestrutura da aplicação (Route, Service, Endpoints e Pod), não sendo identificada qualquer inconsistência na plataforma OKD.

Os testes demonstraram que a requisição está chegando corretamente ao JBoss EAP 7, descartando falha de roteamento ou publicação da aplicação no ambiente.

Durante a análise dos logs de inicialização do JBoss foi identificado o seguinte registro:

WFLYUT0021: Registered web context: '/sicow-nia-okd'


O deploy realizado corresponde ao artefato:

sicow-nia-okd.war


Dessa forma, a aplicação foi publicada no contexto /sicow-nia-okd, motivo pelo qual o acesso à URL raiz:

https://sicow-nia-okd-des.apps.nprd.caixa/


retorna HTTP 404.

Foi validado que o acesso utilizando o contexto registrado pela aplicação:

https://sicow-nia-okd-des.apps.nprd.caixa/sicow-nia-okd

ocorre com sucesso.


Conclusão: não foram identificados problemas na infraestrutura OKD. O comportamento observado está relacionado à configuração do contexto da aplicação definida no artefato implantado (sicow-nia-okd.war). Caso seja necessário disponibilizar a aplicação na raiz da URL (/), será necessária adequação da configuração da aplicação e geração de nova versão pela equipe de desenvolvimento.


Thiago Silva
Analista
CTIS / CESTI Esteira DEVOPS DES TQS NPRD
ID da Ordem de Trabalho	 WO0000082545609
Criado em	 03/12/2026 12:29:00
Criado por	 P730708
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Campo "Notas" ajustado pelo Operação Datacenter conforme abaixo:

Padronizar o SICOW NIA OKD, pois, ao acessar o módulo na esteira, ocorre erro 404 Not Found. Conforme detalhamento em REQ.
ID da Ordem de Trabalho	 WO0000082545609
Criado em	 03/12/2026 12:28:43
Criado por	 P730708
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento em até 8 horas.

[CENTRAL-SID]
ID da Ordem de Trabalho	 WO0000082545609
Criado em	 03/12/2026 11:40:55
Criado por	 Remedy Application Service
Origem de Comunicação	 E-mail
Exibir Acesso	 Interno
Notas	 Este ticket foi criado a partir do sistema de solicitação de serviço.
Impresso por P585600 em Quinta-feira, 03/12/2026 15:02:32




esse cara ta de sancangem a aploicacao do sicow funciona em um link só, se ele que acesar pela raiz e ele com odev que tem que fzer nao agente de infra né isso?
