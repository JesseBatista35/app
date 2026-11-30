Favor atualizar a esteira de build e release para o .NET SDK versão 10 (atualmente está 8)

https://devops.caixa/projetos/Caixa/_apps/hub/ms.vss-ciworkflow.build-ci-hub?_a=edit-build-definition&id=7011&view=Tab_Variables


Skip to main content
Azure DevOps
projetos
/
Caixa
/
Pipelines
Search


Caixa

Overview

Boards

Repos

Pipelines
Pipelines
Environments
Releases
Library
Task groups
Deployment groups
Portal Infra

Test Plans

Artifacts
Project settings

sisei

SISEI-csharp-batch

Tasks

Variables

Triggers

Options

History
Predefined variables
DOTNET_BUILDARGS
--configuration Release
DOTNET_STARTUP_ASSEMBLY
SISEI-csharp-batch.dll
DOTNET_TESTARGS
--configuration Release --collect:"XPlat Code Coverage" -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format="cobertura%2copencover"

DOTNET_VERSION
8.0.303
nome_imagem
dotnet-runtime
SITE
okd4_nprd
system.collectionId
7b4c9d5c-b041-4798-8dcb-fb11786a173b
system.debug
false
system.definitionId
7011
system.teamProject
Caixa
tag_imagem
8.0
version.app
01.00.00



JESSE BATISTA
p585600
Sem sistema |
  Trocar:  
Digite o sistema
:  
Wiki Fácil
Chamados
Aprovações
Gestão
Buscar
Home
Consultas
Ambientes
Esteiras DevOps
Cadastros
Sistemas Tradicionais
Soluções Departamentais
Serviços
Nuvem Pública
Rede
Armazenamento
Data Center
Transferências
Banco de Dados
Esteiras Ágeis
Suporte Multiplataforma
Ajuda
Analytics
Consulta / Relacionamento de Imagens
Plataforma: *Container
Nome da Imagem: *dotnet-runtime
Versão:8.0
Sistema:Todos
dotnet-runtime (8.0)
DOTNET_APP_PATH: /opt/app-root/app
DOTNET_DATA_PATH: /opt/app-root/data
DOTNET_CORE_VERSION:
DOTNET_FRAMEWORK:
DOTNET_SSL_CERT_DIR:
Sistema	Módulo	Ambiente	Versão
Sistema
Módulo
Ambiente
Versão
sicpu
sicpu-cpu-proxyrelay
des, prd
8.0
sigaq
sigaq-api-gestao-documental
des, tqs
8.0
simov
simov-backend
des
8.0
simov
simov-imoveiscaixa-backend
des, prd, tqs
8.0
siopi
siopi-simulado-orquestrador
des, tqs
8.0
siopl
siopl-backend
des, prd
8.0
sipgc
sipgc-api-agrupamento
des, prd, tqs
8.0
sipgc
sipgc-api-informacoes
des, prd, tqs
8.0
sipgc
sipgc-api-membros
des, prd, tqs
8.0
sipgc
sipgc-api-papel
des, prd, tqs
8.0
sipgc
sipgc-api-portfolio
des, prd, tqs
8.0
sipgc
sipgc-api-seguranca
des, prd, tqs
8.0
sirmc
sirmc-atendimento-api
des, prd, tqs
8.0
sirmc
sirmc-csat-comunicacao-worker
des, prd, tqs
8.0
sirmc
sirmc-csat-internet-backend
des, prd, tqs
8.0
sirmc
sirmc-marcas-api
des, prd, tqs
8.0
sirmc
sirmc-marcas-backend
des, prd, tqs
8.0
sirmc
sirmc-suitability-api
des, prd, tqs
8.0
sirmc
sirmc-suitability-backend
des, prd, tqs
8.0
sisei
sisei-csharp-batch
des, prd, tqs
8.0
sisou
sisou-api-ouvidoria
des, tqs
8.0
sisou
sisou-api-ouvidoria-internet
des, tqs
8.0
sisou
sisou-api-ouvidoria-publica
des, tqs
8.0
sisou
sisou-api-sac-internet
des, prd, tqs
8.0
sisou
sisou-api-sac-privada
des, prd, tqs
8.0
sisou
sisou-bff-lai
des, tqs
8.0



cara eu ach oque aqui na cixa so ai ate a vessoa 8




Starting: Restore DotnetCore
==============================================================================
Task         : .NET Core
Description  : Build, test, package, or publish a dotnet application, or run a custom dotnet command
Version      : 2.221.0
Author       : Microsoft Corporation
Help         : https://docs.microsoft.com/azure/devops/pipelines/tasks/build/dotnet-core-cli
==============================================================================
Info: .NET Core SDK/runtime 2.2 and 3.0 are now End of Life(EOL) and have been removed from all hosted agents. If you're using these SDK/runtimes on hosted agents, kindly upgrade to newer versions which are not EOL, or else use UseDotNet task to install the required version.
/opt/ads-agent/cache-tools/.dotnet//dotnet restore /opt/ads-agent/_work/15/s/SISEI-csharp-batch/SISEI-csharp-batch.csproj --configfile /opt/ads-agent/_work/15/Nuget/tempNuGet_880551.config --no-cache --verbosity Diagnostic
/opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/MSBuild.dll -nologo -distributedlogger:Microsoft.DotNet.Tools.MSBuild.MSBuildLogger,/opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/dotnet.dll*Microsoft.DotNet.Tools.MSBuild.MSBuildForwardingLogger,/opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/dotnet.dll -maxcpucount -property:RestoreConfigFile=/opt/ads-agent/_work/15/Nuget/tempNuGet_880551.config -property:RestoreNoCache=true -target:Restore -verbosity:m -verbosity:diagnostic /opt/ads-agent/_work/15/s/SISEI-csharp-batch/SISEI-csharp-batch.csproj
Compilação de 16/11/2026 14:53:20 iniciada.
Ambiente no início da compilação:
DOTNET_STARTUP_ASSEMBLY = SISEI-csharp-batch.dll
DOTNET_TESTARGS = --configuration Release --collect:"XPlat Code Coverage" -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format="cobertura%2copencover"
DOTNET_NUGET_SIGNATURE_VERIFICATION = True
MSBUILDFAILONDRIVEENUMERATINGWILDCARD = 1
MSBuildSDKsPath = /opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/Sdks
DOTNET_ROOT = /opt/ads-agent/cache-tools/.dotnet/
DOTNET_CLI_TELEMETRY_SESSIONID = 16b60ecc-4389-480e-8457-fc807e7cd590
DOTNET_HOST_PATH = /opt/ads-agent/cache-tools/.dotnet/dotnet
DOTNET_VERSION = 8.0.303
MSBuildLoadMicrosoftTargetsReadOnly = true
MSBuildExtensionsPath = /opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/
DOTNET_BUILDARGS = --configuration Release
DOTNET_VERSIONS = 5.0.301-linux-x64 6.0.411-linux-x64 7.0.410-linux-x64 8.0.303-linux-x64
MSBUILDUSESERVER = 0

14:53:20.239     0>Processo = "/opt/ads-agent/cache-tools/.dotnet/dotnet"
                   Caminho executável do MSBuild = "/opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/MSBuild.dll"
                   Argumentos de linha de comando = "/opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/MSBuild.dll -maxcpucount -verbosity:m -nologo -target:Restore -property:RestoreConfigFile=/opt/ads-agent/_work/15/Nuget/tempNuGet_880551.config -property:RestoreNoCache=true -verbosity:diagnostic /opt/ads-agent/_work/15/s/SISEI-csharp-batch/SISEI-csharp-batch.csproj -distributedlogger:Microsoft.DotNet.Tools.MSBuild.MSBuildLogger,/opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/dotnet.dll*Microsoft.DotNet.Tools.MSBuild.MSBuildForwardingLogger,/opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/dotnet.dll"
                   Diretório atual = "/opt/ads-agent/_work/15/s/SISEI-csharp-batch"
                   Versão do MSBuild = "17.10.4+10fbfbf2e"
                   Assembly carregado durante Evaluation: System.Reflection.Metadata, Version=8.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a (local: /opt/ads-agent/cache-tools/.dotnet/shared/Microsoft.NETCore.App/8.0.7/System.Reflection.Metadata.dll, MVID: 6a8d52f3-3d62-4da3-8b4f-a8dd17a8d101, AssemblyLoadContext: Default)
                   O SDK "Microsoft.NET.Sdk.Web" foi resolvido com êxito pelo resolvedor "DefaultSdkResolver" para o local "/opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/Sdks/Microsoft.NET.Sdk.Web/Sdk" e a versão "".
                   Assembly carregado durante Evaluation: Microsoft.NET.StringTools, Version=1.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a (local: /opt/ads-agent/cache-tools/.dotnet/sdk/8.0.303/Microsoft.NET.StringTools.dll, MVID: a8215d72-494e-46bc-80f3-3ce7f496c99c, AssemblyLoadContext: Default)


                   como que consisgo ver se ja tem essa versao 10
