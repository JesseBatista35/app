Demanda pendente – Avaliação de disponibilidade do .NET 10 – SISEI-csharp-batch (build 7011)

Foi solicitada a atualização da esteira de build e release do .NET SDK 8 para o .NET 10.

Na análise realizada, verificou-se que hoje o .NET 10 não está disponível no ambiente de esteiras:

Agentes de build: os pools Build-Linux-OKD4 (usado pela build 7011) e Build-Linux têm SDKs até as versões 8.0.303 e 6.0.411, respectivamente. Nenhum agente testado tem o SDK 10.
Imagem de runtime (release): no InfraFácil, a imagem dotnet-runtime está disponível somente nas versões 5.0, 6.0, 6.0.411 e 8.0.

Constatou-se também que o repositório do projeto já tem um global.json exigindo o SDK 10.0.401. Por isso, a build não executa nos agentes atuais.

A demanda fica pendente para avaliação com a gestão da Caixa sobre a disponibilidade, ou previsão de disponibilização, do .NET 10 no ambiente de esteiras. Para atender, seriam necessários:

a instalação do SDK 10.0.401 (ou um 10.0.4xx igual ou mais novo) nos agentes do pool Build-Linux-OKD4;
a publicação da imagem dotnet-runtime:10.0 no InfraFácil.

Após a disponibilização, o ajuste na esteira consiste em atualizar as variáveis DOTNET_VERSION (10.0.401) e tag_imagem (10.0).

Até lá, caso seja necessário gerar uma nova versão da aplicação, o time do projeto precisa retornar temporariamente o global.json e o TargetFramework para a versão 8.
