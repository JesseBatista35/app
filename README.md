Mano, dei uma olhada aqui. Repositório no Azure DevOps é Git, só pra código, não serve pra aplicação ficar gravando e consultando imagem. O que a IA te falou é o Blob Storage, que é outra coisa: é um recurso da nuvem Azure, e quem cria é o time de Nuvem, não sou eu.

Só que o Blob dá mais trabalho: geralmente precisa mudar o código, liberar rede do OKD até o Azure e configurar credencial. No NFS a aplicação continua lendo e gravando numa pasta normal, e consultar várias imagens não é problema pra ele.

Me diz aí:

Quantas imagens, mais ou menos, e qual o tamanho total?
Quem consulta: só o backend ou o navegador acessa a imagem direto?
Hoje o código lê de pasta (/siavl/imagens)?
Por que vocês acham que o NFS não atende?

Se for só o backend lendo de pasta, eu iria de NFS mesmo.
