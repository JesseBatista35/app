Verificar a falha na esteira durante a etapa "Create BT Sidecar", identificando a causa que está impedindo a continuidade da execução da pipeline e a conclusão do processo de build/deploy, conforme detalhamento em REQ.


Histórico de Informações de Trabalho da Ordem de Trabalho
ID da Ordem de Trabalho	 WO0000082526547
Criado em	 02/12/2026 15:03:19
Criado por	 C158457
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 A parte do spring boot nem roda, o problema ocorre antes de ele sequer iniciar.
ID da Ordem de Trabalho	 WO0000082526547
Criado em	 02/12/2026 12:24:03
Criado por	 C158457
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Boa tarde, o erro do spring pode ser normal, o problema é que o "Create BT Sidecar" não está funcionando: 2026-12-02T14:27:17.7962288Z ##[section]Starting: Create BT Sidecar
2026-12-02T14:27:17.7965827Z ==============================================================================
2026-12-02T14:27:17.7965915Z Task         : Bash
2026-12-02T14:27:17.7965958Z Description  : Run a Bash script on macOS, Linux, or Windows
2026-12-02T14:27:17.7966035Z Version      : 3.227.0
2026-12-02T14:27:17.7966225Z Author       : Microsoft Corporation
2026-12-02T14:27:17.7966297Z Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/utility/bash
2026-12-02T14:27:17.7966406Z ==============================================================================
2026-12-02T14:27:18.3680952Z Generating script.
2026-12-02T14:27:18.3693860Z ========================== Starting Command Output ===========================
2026-12-02T14:27:18.3707240Z [command]/bin/bash /opt/ads-agent/_work/_temp/711ca3dc-82d4-4ec6-835e-41c9377894cd.sh
2026-12-02T14:27:18.3789666Z /opt/ads-agent/_work/_temp/711ca3dc-82d4-4ec6-835e-41c9377894cd.sh: line 3: RESOURCE_APP: comando não encontrado
2026-12-02T14:27:18.5945920Z error: resource name may not be empty
2026-12-02T14:27:18.5991391Z O initContainer 'secrets-agent-sidecar' já existe no deploymentconfig ''. Removendo para recriar...
2026-12-02T14:27:18.8178849Z error: resource name may not be empty
2026-12-02T14:27:19.0565390Z error: resource name may not be empty
2026-12-02T14:27:19.0613525Z Adicionando o container 'secrets-agent-sidecar' ao deploymentconfig ''...
2026-12-02T14:27:19.2822747Z error: resource name may not be empty
2026-12-02T14:27:19.2866795Z Falha ao adicionar o container 'secrets-agent-sidecar'. Verifique os logs e parâmetros.
2026-12-02T14:27:19.2891877Z ##[error]Bash exited with code '1'.
2026-12-02T14:27:19.2925735Z ##[section]Finishing: Create BT Sidecar
ID da Ordem de Trabalho	 WO0000082526547
Criado em	 02/12/2026 11:11:26
Criado por	 P767992
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Campo "Notas" ajustado pelo Operação Datacenter conforme abaixo:

Verificar a falha na esteira durante a etapa "Create BT Sidecar", identificando a causa que está impedindo a continuidade da execução da pipeline e a conclusão do processo de build/deploy, conforme detalhamento em REQ.
ID da Ordem de Trabalho	 WO0000082526547
Criado em	 02/12/2026 11:11:07
Criado por	 P719371
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 favor verificar o erro que está apresentando na Release.

Log em anexo.

Caused by: org.springframework.security.oauth2.common.exceptions.UnauthorizedClientException: Invalid client secret
at org.springframework.security.oauth2.common.exceptions.OAuth2ExceptionJackson2Deserializer.deserialize(OAuth2ExceptionJackson2Deserializer.java:83)
at org.springframework.security.oauth2.common.exceptions.OAuth2ExceptionJackson2Deserializer.deserialize(OAuth2ExceptionJackson2Deserializer.java:33)
at com.fasterxml.jackson.databind.deser.DefaultDeserializationContext.readRootValue(DefaultDeserializationContext.java:322)
at com.fasterxml.jackson.databind.ObjectMapper._readMapAndClose(ObjectMapper.java:4674)
at com.fasterxml.jackson.databind.ObjectMapper.readValue(ObjectMapper.java:3682)
at org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.readJavaType(AbstractJackson2HttpMessageConverter.java:378)
at org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.readInternal(AbstractJackson2HttpMessageConverter.java:350)
at org.springframework.http.converter.AbstractHttpMessageConverter.read(AbstractHttpMessageConverter.java:199)
at org.springframework.security.oauth2.client.token.OAuth2AccessTokenSupport$AccessTokenErrorHandler.handleError(OAuth2AccessTokenSupport.java:237)
at org.springframework.web.client.ResponseErrorHandler.handleError(ResponseErrorHandler.java:63)
at org.springframework.web.client.RestTemplate.handleResponse(RestTemplate.java:819)
at org.springframework.web.client.RestTemplate.doExecute(RestTemplate.java:777)
at org.springframework.web.client.RestTemplate.execute(RestTemplate.java:732)
at org.springframework.security.oauth2.client.token.OAuth2AccessTokenSupport.retrieveToken(OAuth2AccessTokenSupport.java:137)
... 72 common frames omitted
ID da Ordem de Trabalho	 WO0000082526547
Criado em	 02/12/2026 11:10:56
Criado por	 P767992
Origem de Comunicação	 
Exibir Acesso	 Público
Notas	 Demanda inicial com viés de falha, erro, degradação ou esgotamento de infraestrutura, serviço, máquina, armazenamento, rotina ou situação que esteja na iminência de tornar-se incidente. Previsto atendimento em até 8 horas.

[CENTRAL-SID]
Impresso por P585600 em Quinta-feira, 03/12/2026 14:54:01


<img width="1740" height="408" alt="image" src="https://github.com/user-attachments/assets/5d1c1bd4-d94a-4953-8428-0ee45aaab892" />


o marinho marinho ajaustou me ajdua co m anota para fechar a demanda

o deploy ja foi relaizado com sucesso 


<img width="1866" height="656" alt="image" src="https://github.com/user-attachments/assets/8e7c441e-dd4f-4cbe-b85f-60d48a19cb4d" />
