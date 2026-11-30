
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]# LOG=/logs/jboss/jboss-eap/standalone/sirta-legado-esteira/server.log
L=$(grep -n "WFLYSRV0049" $LOG | tail -1 | cut -d: -f1)
sed -n "${L},\$p" $LOG | grep -A25 -E "WFLYCTL0183|WFLYCTL0184|WFLYCTL0186" | head -60
sed -n "${L},\$p" $LOG | grep -E "WFLYUT0021|contexto da Web|context" | head -20
2026-11-30 16:41:45,368 INFO  [org.jboss.as.controller] (Controller Boot Thread) WFLYCTL0183: Relatório
 de status de serviçoWFLYCTL0184: Não falta/insatisfaz nenhuma das dependências:
service jboss.naming.context.java.jboss.DefaultJMSConnectionFactory (faltam) dependentes: [service jboss.naming.context.java.comp.sirta-ear."sirta-ejb-06.68.01.04".MarcaContaEspecificaDao.DefaultJMSConnectionFactory, service jboss.naming.context.java.comp.sirta-ear."sirta-ejb-06.68.01.04".AgendaCancelamentoProtocoloDao.DefaultJMSConnectionFactory, service jboss.naming.context.java.comp.sirta-ear."sirta-ejb-06.68.01.04".RelatorioDao.DefaultJMSConnectionFactory, service jboss.naming.context.java.comp.sirta-ear."sirta-ejb-06.68.01.04".SSOServiceBean.DefaultJMSConnectionFactory, WFLYCTL0208: ... e mais 170 ]
WFLYCTL0448: 1026 serviços adicionais estão inativos devido a ausência ou falha das suas dependências
2026-11-30 16:41:45,434 INFO  [org.jboss.as.server] (Controller Boot Thread) WFLYSRV0212: Retomando servidor
2026-11-30 16:41:45,442 ERROR [org.jboss.as] (Controller Boot Thread) WFLYSRV0026: JBoss EAP 7.4.23.GA (WildFly Core 15.0.43.Final-redhat-00001) iniciado (com erros) em 17036ms - Iniciado(s) 6455 de serviços 7751 (1051 serviços falharam ou tinham dependências ausentes, os serviços 562 estão lentos, passivos ou sob demanda)
2026-11-30 16:41:45,447 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: A interface de gerenciamento http escutando em http://0.0.0.0:9990/management
2026-11-30 16:41:45,447 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: O console de administração escutando em http://0.0.0.0:9990
2026-11-30 16:41:45,753 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 44) WFLYCTL0013: Falha na operação ("read-attribute") - endereço ([
    ("subsystem" => "messaging-activemq"),
    ("server" => "default")
]) - falha na descrição: "WFLYMSGAMQ0054: Nenhum servidor ActiveMQ disponível com o nome default"
2026-11-30 16:41:46,131 ERROR [org.jboss.as.controller.management-operation] (ServerService Thread Pool -- 44) WFLYCTL0013: Falha na operação ("read-attribute") - endereço ([
    ("deployment" => "sirta-ear.ear"),
    ("subdeployment" => "sibar-ejb-06.68.01.04.jar"),
    ("subsystem" => "ejb3"),
    ("stateless-session-bean" => "SicliJmsServiceBean")
]) - falha na descrição: "WFLYEJB0370: Jakarta Enterprise Beans component for address [
    (\"deployment\" => \"sirta-ear.ear\"),
    (\"subdeployment\" => \"sibar-ejb-06.68.01.04.jar\"),
    (\"subsystem\" => \"ejb3\"),
    (\"stateless-session-bean\" => \"SicliJmsServiceBean\")
] is in
 state DOWN, must be in state UP"
2026-11-30 16:41:57,372 INFO  [stdout] (elastic-apm-remote-config-poller) 2026-11-30 16:41:57.372 [elastic-apm-remote-config-poller] ERROR co.elastic.apm.agent.configuration.ApmServerConfigurationSource - connect timed out
2026-11-30 16:42:12,283 INFO  [stdout] (elastic-apm-server-reporter) 2026-11-30 16:42:12.283 [elastic-apm-server-reporter] ERROR co.elastic.apm.agent.report.IntakeV2ReportingEventHandler - Failed to handle event of type METRICS with this error: connect timed out
2026-11-30 16:41:33,231 WARN  [org.jboss.as.server.deployment] (MSC service thread 1-2) WFLYSRV0059: A entrada do caminho da classe fscontext.jar em /content/wmq.jmsra.rar/com.ibm.mqjms.jar não direciona a um jar válido para a referência do caminho da classe.
    "WFLYCTL0412: Serviços necessários que não estão instalados:" => ["jboss.naming.context.java.jboss.DefaultJMSConnectionFactory"],
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".AtendimentoVirtualDao.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".DetalheMovimentoAuditoriaPorModuloConfAlcadaAutorizacaoArquivoCampanha.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sibar-ejb-06.68.01.04\".Sid01Client.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".RelatorioContabilDao.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.module.sirta-ear.\"sirta-api-tarifa-06.68.01.04\".DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".RelatorioProcessamentoArquivoCampanhaServiceBean.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".FeriadoDao.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sibar-ejb-06.68.01.04\".ConsultaCPFServiceBean.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".ParametrizacaoRoteiroPadraoServiceBean.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".MovimentoGuiaTarifaDao.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".PrazoAvisoPublicacaoDAO.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".ValorTarifaCadastroDao.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".ProdutoServiceBean.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".IsencaoPixServiceBean.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".DetalheMovimentoAuditoriaPorModuloConfFaixaHistoricoExtrato.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".RegistroCampanhaDao.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".DetalheMovimentoAuditoriaPorModuloConfGrupoServico.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
        "jboss.naming.context.java.comp.sirta-ear.\"sirta-ejb-06.68.01.04\".PeriodicidadeCobrancaBean.DefaultJMSConnectionFactory faltam [jboss.naming.context.java.jboss.DefaultJMSConnectionFactory]",
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
[root@caddeapllx2898 configuration]#
