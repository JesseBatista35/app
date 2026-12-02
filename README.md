1. Alterar

/server-group=sifec-intranet/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:write-attribute(name=value,value=false)
/server-group=sifec-intranet/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:write-attribute(name=value,value=false)
/server-group=sifec-intranet2/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:write-attribute(name=value,value=false)
/server-group=sifec-intranet2/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:write-attribute(name=value,value=false)

Cada um deve retornar "outcome" => "success". A resposta pode trazer junto um aviso de restart-required, o que é normal porque as propriedades são boot-time.

2. Conferir

/server-group=sifec-intranet/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:read-attribute(name=value)
/server-group=sifec-intranet/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:read-attribute(name=value)
/server-group=sifec-intranet2/system-property=SICCR_PJ_TESTE_MOCK_RETORNO_SICLI:read-attribute(name=value)
/server-group=sifec-intranet2/system-property=SICCR_PJ_IS_SICLI_REST_MOCK:read-attribute(name=value)

Os quatro devem retornar "result" => "false".

3. Reiniciar

Antes de rodar, avise o Thiago, porque os dois ambientes ficam fora do ar por alguns instantes:

/server-group=sifec-intranet:restart-servers
/server-group=sifec-intranet2:restart-servers
quit

4. Gerar a evidência no shell

bash
diff domain.xml backup/domain.xml.WO0000082530092.02122026

Me manda a saída, principalmente a do diff.
