
Erro de State Blob Locked no Terraform Apply
Ir para navegaçãoIr para pesquisar
Solução do problema Terraform apply apresentar erro state lock, aqui vou dar como exemplo o SIFES-APP.

Terraform apply apresentar o erro 2024-07-18T16:42:55.8225889Z Error: Error acquiring the state lock

2024-07-18T16:42:55.8227213Z Error message: state blob is already locked"



Imagestateblob1.png[1]




Para realizar o desbloqueio do Path:  esteiratfstate/sifes-app/app.tfstateenv:des

Temos alguns passos a fazer:

1 – Acessar o portal.azure.com

https://login.microsoftonline.com/organizations/oauth2/v2.0/authorize?redirect_uri=https%3A%2F%2Fportal.azure.com%2Fsignin%2Findex%2F&response_type=code%20id_token&scope=https%3A%2F%2Fmanagement.core.windows.net%2F%2Fuser_impersonation%20openid%20email%20profile&state=OpenIdConnect.AuthenticationProperties%3DGHXc5cUYMKC8W20QIfKpMCkta8nVEdR0zqx1VRv8Yyg7PY6ENn0zA46yf-ApGUkILdm7SoYnwlZipkqppoAyA1ZKa9Ez9Vj2HZKMS920iO8M8gPbi4xbHaJaqsYPOyqZf7CCozjdBG5SZoiPksIYvIvstvXA2zgyf5sYT4rJW1jHa_5aq8GvHlQqq3gVrRbEZ0PTJrSv3t1hoZkFYLIh71DasqhzUFaPJR8pa7tmrZRH2Z0fiTLKt-OCp0Nu9D4oy6w96vZs2AUJBfSUJPbBxePtEMWeYH41atxsZIFboMDcOE_mWY12hOKQ2UQbK4ZBXK7hxnkjZiRKhJwZ9JxMkc0KUO5rdd4x9kNDxVmGLA5sFwRo8E7vl6JeIFJdq82LC430MsFYZft8UcgAfxKRNo15qPdUDdFnOisLywSXE1vt9oeMTo85Ek1bGOOUCruCpcF1ATdWJuWs27PtdNfS-R0HBkYc8u7t9xCwALQhJODJqUzjbMz0yRNa6foB037M8Dv7jwUXbDq2AKX-hasTRfcMK5zwL7cLgyqqqHyEXzybiCpkneilad2lN61fIHjZPByGAJX88j0ODQKXAYQBQQ&response_mode=form_post&nonce=638576005162512478.NTA3YzI5MzAtMzYyMS00Njc3LWJmNGEtYTQ0NGM4NWFmZjcyYWY2MjkwZTMtMDMyZi00NTczLWE5ZDUtZTQ4YjJmNGExZWQz&client_id=c44b4083-3bb0-49c1-b47d-974e53cbdf3c&site_id=501430&client-request-id=4673b3a1-893d-49f6-9348-b51889ecf39b&x-client-SKU=ID_NET472&x-client-ver=7.5.0.0&sso_reload=true


2 – Após fazer o Login, na barra de pesquisa, procurar por stesteiracaixatfstate como mostra exemplo abaixo:








3 – Acesso o stesteiracaixatfstate mostrado na tela abaixo, procure por Containers:





4 – Acesso esteiratfstate vai listas todos os sistemas cadastrados no esteiratfstate, após listar vamos procurar o SIFES-APP:







5 – Localizar o sifes-app exemplo abaixo:



6 – Clicar na pasta a mesma irá abrir igual a tela abaixo:






8 – Cliclar nos 3 pontinhos e irá listar as opções disponíveis como mostrar a tela abaixo:







9 - Clicar em Break Lease ou interromper concessão para desbloquear como mostra a imagem abaixo:


Imagestateblob9.png


10 - Após clicar em "OK", o desbloqueio terá sucesso mostrado na imagem abaixo:


Imagestateblob10.png

Menu de navegação
P585600DiscussãoPreferênciasPáginas vigiadasContribuiçõesSair
PáginaDiscussão
LerEditarEditar código-fonteVer históricoVigiar
Mais
Pesquisa
Pesquisar em WikiPRDCetad
Página principal
Mudanças recentes
Página aleatória
Ajuda do MediaWiki
Processos
Atendimento às Comunidades
Equipe
Pessoas
Redes
Instalações
Multiplataforma
Contratos
Plataforma Alta
Infraestrutura de Banco de Dados
Armazenamento
Nuvem Pública e Capacidade
Aplicação Multiplataformas (Esteiras)
Operação Contínua
Gerência de Centralizadora
Informações
Manual de Usuário
Ferramentas
Páginas afluentes
Mudanças relacionadas
Enviar arquivo
Páginas especiais
Versão para impressão
Ligação permanente
Informações da página
Esta página foi modificada pela última vez em 26 de fevereiro de 2026, às 20h11min.
Política de privacidadeSobre WikiPRDCetadTermo de responsabilidade
Powered by MediaWiki


a solucoa nao seria essa??
