Há um detalhe na linha do tempo: o deploy 259 terminou há 26h, por volta das 13h de 02/12. Isso é depois da abertura da W.O. (09:08) e do complemento dizendo que o portal estava indisponível (09:10). De manhã ainda rodava o 258. Então pode ter havido indisponibilidade real naquela hora, e alguém fez um deploy novo à tarde que resolveu. Para ver o que disparou o 259:

bash
oc rollout history dc/sisko-frontend-portal-des -n sisko-des
oc describe rc sisko-frontend-portal-des-259 -n sisko-des | grep -iE "cause|created|image"

Teu oc client é antigo (v4.2) e não aceita logs -l. Vai pelo nome do pod:

bash
oc logs sisko-frontend-portal-des-259-zh22g -c sisko-frontend-portal-des -n sisko-des --tail=50

O certificado:

issuer: CN=AC Icptestes Sub, O=Caixa Economica Federal
expire: Jul 18 2029

O certificado está válido, mas é emitido pela AC Icptestes, a AC de testes. Se a estação do solicitante não tem essa cadeia instalada, o navegador mostra ERR_CERT_AUTHORITY_INVALID. Na tua máquina não aparece porque a cadeia já está instalada. É o mesmo caso do SIEPR na estação do Christian. A correção é instalar a cadeia AC Icptestes (raiz e Sub) na estação dele, pelo suporte à estação. Não é algo para mudar na esteira nem na rota.

Resumo:

sisko-frontend-des: ok. O certificado válido e o acesso pelo SSO funcionam, e o teu teste e o log de 25/11 confirmam.
sisko-frontend-portal-des: ok agora. A indisponibilidade de 02/12 de manhã pode ter sido real, e o deploy 259 à tarde provavelmente resolveu. O rollout history deve mostrar o que aconteceu.
"Erro de certificado": é a estação do solicitante sem a cadeia AC Icptestes.

Se quiser, quando fechar o histórico do 259 eu monto o texto de encerramento da W.O.
