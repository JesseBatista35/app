À CAIXA,

Em razão da reabertura do chamado, comparamos o SICOW NIA OKD com o SICOW PORTAL OKD em DES. Os dois têm o mesmo comportamento: a URL raiz (/) retorna HTTP 404 e o contexto da aplicação retorna HTTP 200. O NIA está, portanto, no mesmo padrão do PORTAL, e o acesso deve ser feito por:

https://sicow-nia-okd-des.apps.nprd.caixa/sicow-nia-okd

Não há ajuste de infraestrutura a fazer. Se a equipe de desenvolvimento quiser disponibilizar a aplicação na raiz (/), a alteração é no artefato: incluir em src/main/webapp/WEB-INF/jboss-web.xml a configuração <context-root>/</context-root> e gerar nova versão.

Sugerimos o encerramento da demanda.

Atenciosamente,
Jessé Batista
CTIS / CESTI Esteira DEVOPS DES TQS NPRD
