Boa noite, pessoal! Fiz um levantamento sobre a tqs.inter.corerj.caixa e compartilho o que encontrei.

Servidor: a URL é atendida pelo srjtqaprlx014 (10.116.20.75). Cada sistema tem sua própria instância de Apache, em uma porta 86xx.

O que foi apontado por vocês: APIs usando cifras TLS obsoletas, com necessidade de TLS 1.2. O levantamento confirma isso para parte dos sistemas.

Aceitam somente TLS 1.0:
SIBNS (8613), SIPAR (8615), SIOBR (8618), SISEM (8622), SIFAP (8625), SICNL (8628), SISGR (8629), SIAUD (8630) e SIAHA (8632)

Aceitam TLS 1.2, mas negociaram cifras sem ECDHE:
SIIES (8602), SIFUG (8603), SICRB (8606), SIFAG (8607), SINOT (8608), SICSE (8612) e SICNL (8627)

Já aceitam TLS 1.2 com ECDHE:
SIDUN (8600), SIISO (8605), SIAMT-novo (8616), SICRF (8617), SICNS (8620), SITKN (8621), SIBEC (8623), SISFG (8626) e SICSD (8631)

Causa identificada: os sistemas dos dois primeiros grupos rodam no Apache 2.4.6, e os do terceiro, no 2.4.46. No teste, o 2.4.6 instalado nesse servidor não reconheceu a configuração de TLS 1.2 (Illegal protocol 'TLSv1.2'), enquanto o 2.4.46 aceitou normalmente.

O levantamento foi somente de consulta, nenhuma configuração foi alterada.
