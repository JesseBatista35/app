Oi! Consegui acessar a cxextrlx040 (10.192.228.85) e achei o motivo de a última aplicação nunca subir: a máquina está sem memória. Restava menos de 1 GB livre e o swap estava 100% usado.

Além do Tellus e do Argus, há mais 5 JBoss rodando nela: ceres-tqs, hawk-tqs, juno-tqs, odin-tqs e themis-tqs. Juntos, eles usam uns 11 GB. Pelo log, foram iniciados manualmente em 07/12, por volta das 14:20, pela matrícula p544858, e tudo indica que estavam parados antes disso. Bate com a época em que o problema começou.

Por isso a ordem não importa: as três primeiras sobem e não sobra memória para a quarta. O Linux inclusive já derrubou processos Java por falta de memória em 16/12 e 18/12.

Outro ponto é que o Tellus DES está usando uns 8 GB, com heap configurado de 4 GB. Vale o time da aplicação olhar isso depois.

Ainda não parei nem alterei nada. A ideia é parar esses 5 e subir o tellus-tqs, que é o único dos 4 fora do ar. Você sabe se eles ainda são usados, ou quem pode confirmar? Até lá, melhor não tentar subir o tellus-tqs, porque pode derrubar as que estão no ar.
