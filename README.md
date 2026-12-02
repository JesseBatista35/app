Com a confirmação, siga os passos abaixo.

1. Fazer o backup

bash
cd /opt/jboss/jboss-eap/dc/configuration
cp -p domain.xml backup/domain.xml.<NUMERO_WO>.$(date +%d%m%Y)

2. Alterar pelo CLI

É EAP 6.4, então a porta é 9999. Rodando como jboss no próprio DC, normalmente o CLI não pede senha.

bash
/opt/jboss/jboss-eap/bin/jboss-cli.sh --connect --controller=localhost:9999

Dentro do CLI:

/server-group=sifec-intranet/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:write-attribute(name=value,value=false)
/server-group=sifec-intranet/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:write-attribute(name=value,value=false)
/server-group=sifec-intranet2/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:write-attribute(name=value,value=false)
/server-group=sifec-intranet2/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:write-attribute(name=value,value=false)

Se o --controller=localhost:9999 não conectar, troque localhost pelo IP ou hostname do sbrdeapllx0001.

3. Conferir

Ainda no CLI:

/server-group=sifec-intranet/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:read-attribute(name=value)
/server-group=sifec-intranet2/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:read-attribute(name=value)

As duas devem retornar "result" => "false".

4. Reiniciar os servidores

As propriedades são boot-time, então só passam a valer depois do restart. Avise o Thiago antes de rodar:

/server-group=sifec-intranet:restart-servers
/server-group=sifec-intranet2:restart-servers

Para sair do CLI, digite quit.

5. Gerar a evidência

bash
diff domain.xml backup/domain.xml.<NUMERO_WO>.<data>

O diff deve mostrar quatro linhas trocadas de true para false, nas faixas próximas das linhas 58029 e 58336. Me manda a saída que eu te passo o texto de fechamento.
