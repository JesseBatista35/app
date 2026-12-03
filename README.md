Solicitamos padronizar o SICOW NIA OKD

Ao acessar o módulo na esteira, ocorre erro 404 Not Found.


Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082545609
Criado em	 03/12/2026 13:41:37
Criado por	 F730914
Origem de Comunicação	 
Exibir Acesso	 Público1. Pelo log de cada pod: em que contexto cada módulo subiu

bash
for app in portal penhor lg conres mte imp nia seg; do
  echo "== $app"
  oc logs dc/sicow-$app-okd-des 2>/dev/null | grep WFLYUT0021
done

Se aparecer Registered web context: '/', aquele módulo está na raiz. Se aparecer '/sicow-xxx-okd', está no contexto, igual ao NIA. Se o nome do DC for diferente, pegue com oc get dc | grep sicow. Se o log já tiver rotacionado, use o próximo método.

2. Pela URL: teste a raiz e o contexto de cada um

bash
for app in portal penhor lg nia; do
  h=https://sicow-$app-okd-des.apps.nprd.caixa
  echo "$app raiz: $(curl -sk -o /dev/null -w '%{http_code}' $h/)  contexto: $(curl -sk -o /dev/null -w '%{http_code}' $h/sicow-$app-okd/)"
done

Um 200 (ou 302) na raiz quer dizer que o módulo abre direto. Um 404 na raiz com 200 no contexto quer dizer que segue o mesmo padrão do NIA.

3. Pelo repositório ou pelo pod: de onde vem a raiz, se algum módulo abrir nela

No Azure DevOps, em cada repositório SICOW-xxx-okd, procure src/main/webapp/WEB-INF/jboss-web.xml e veja se ele tem <context-root>. Na config, veja o default-web-module direto no pod:

bash
oc rsh <pod>
grep -E 'default-web-module|welcome-content|context-root' /opt/jboss/standalone/configuration/standalone*.xml

Se todos derem 404 na raiz, o NIA já está no padrão, e a resposta é usar a URL com /sicow-nia-okd. Se algum abrir na raiz, o item 3 mostra exatamente o que copiar para o NIA.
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
