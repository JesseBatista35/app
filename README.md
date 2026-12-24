1. No caddeapllx1501, veja o que o script monta:

bash
grep -nE 'mount|nfs|blob|/etc/hosts|fstab' /opt/jboss-eap/standalone/configuration/custom.sh
findmnt -t nfs,nfs4

2. Teste o destino encontrado (troque HOST_DO_NFS):

bash
H=HOST_DO_NFS
getent hosts $H
ip route get $(getent hosts $H | awk '{print $1; exit}')
for p in 2049 111; do timeout 5 bash -c "</dev/tcp/$H/$p" && echo "$p OK" || echo "$p FALHOU"; done

3. Siga conforme o resultado:

Resultado	Ação
2049 falhou e o destino está correto	Pedir a Redes/Nuvem a liberação do caddeapllx1501 para o destino na 2049 (e na 111, se ela falhar e a montagem precisar), além da checagem do endpoint
Destino antigo ou errado	O dev corrige o custom.sh no repositório SIOPI-web-config
2049 OK	Me mandar a linha do mount, para checarmos versão e opções do NFS
Montagem não é mais necessária	O dev confirma e remove do custom.sh

Veja também o histórico do custom.sh no SIOPI-web-config, porque no SIOPI-ws ele tinha sido alterado pouco antes da falha.

Não edite o arquivo direto no servidor: a esteira copia a versão do repositório a cada release. E não comente o mount só para a release passar sem o dev confirmar, porque a aplicação pode depender desses arquivos.

Me mande a saída dos passos 1 e 2. Se aparecer senha ou chave no script, apague antes de colar.
