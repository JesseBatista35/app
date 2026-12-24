1. Descobrir se o erro é da borda ou do PMF

Do bastion, teste pela URL pública:

bash
curl -vk https://dessp-pmf.mobilidade.caixa.gov.br/mfpconsole/login.html

Depois, teste direto no servidor, sem passar pela Azion:

bash
curl -vk --resolve dessp-pmf.mobilidade.caixa.gov.br:<PORTA>:<IP_PMF> \
  https://dessp-pmf.mobilidade.caixa.gov.br:<PORTA>/mfpconsole/login.html

Se a porta for HTTP, troque por http://.

Direto no servidor	Conclusão
200 ou 302	PMF no ar. O problema está na Azion ou no caminho até a origem: encaminhar para Redes/CETEL
Recusa, timeout ou 5xx	PMF ou servidor web com problema: reciclar
400 também	Ver o log do servidor web/PMF (Host, certificado, HTTP em porta HTTPS)

Se for para Redes, mande estes dados do print:

Request ID: c552137dc5834f42d16c9a5865a31ede
Horário: 23/12/2026 16:44:50 (19:44:50 na página, provavelmente UTC)
IP de origem: 200.201.175.73
Edge: SDU
2. Reciclar, se a origem estiver com problema

O ambiente pode ser compartilhado com outros apps, então confirme isso e avise antes. Para identificar onde o PMF roda:

bash
ps -ef | grep -Ei 'liberty|ws-server|websphere|mfp' | grep -v grep
df -h; free -m

Se for Liberty, use o mesmo usuário dono do processo:

bash
<WLP_HOME>/bin/server stop <SERVIDOR>
<WLP_HOME>/bin/server start <SERVIDOR>
tail -f <WLP_HOME>/usr/servers/<SERVIDOR>/logs/messages.log

Se for WebSphere tradicional ou container, o procedimento muda.

3. Publicar o adapter
Consiga o arquivo. Aqui só chegou o print com o nome dele. Confira também na W.O. se o anexo está lá.
Faça backup da versão atual, se o adapter já existir: o binário e as configurações (URLs, usuários).
Publique pelo console, em Actions > Deploy Adapter, no runtime correto.
Confira as configurações do adapter depois do deploy.

Se o console continuar inacessível só pela Azion, dá para publicar pelo mfpadm, direto no servidor:

bash
MFP="./mfpadm --url=https://<IP_PMF>:<PORTA>/mfpadmin --user=<USUARIO>"

$MFP list adapters <RUNTIME>
$MFP adapter <RUNTIME> <ADAPTER> get binary > backup.adapter
$MFP adapter <RUNTIME> <ADAPTER> show user-config > backup-config.json
$MFP deploy adapter <RUNTIME> "ecobrancamobile_boleto_v2_ra 40.adapter"

Mantenha as aspas, porque o nome do arquivo tem espaço. O <ADAPTER> é o nome que aparece no list adapters, que pode ser diferente do nome do arquivo.

Pergunta para o solicitante

O erro "Bad Request" ocorre somente ao abrir o console do PMF ou também no aplicativo, ao chamar o adapter de boleto? Se ocorrer no aplicativo, favor informar a URL chamada, o horário e o retorno completo.

Me mande a saída dos dois curl e do ps que eu te digo qual caminho seguir e ajusto os comandos.

Sources:

Azion: códigos de erro HTTP
IBM: comandos do mfpadm para adapters
