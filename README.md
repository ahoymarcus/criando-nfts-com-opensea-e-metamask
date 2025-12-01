# Criando um NFT na Prática - desafio 3
 
Olá, este é o meu repositório para o terceiro desafio do bootcamp "Binance - Blockchain Developer with Solidity 2025" da Dio.me! 

<br>

## Entendendo o Problema

O professor Ricardo Zago, neste laboratório, tem como objetivo apresentar de forma prática a criação de token NFT, que é um token não fungível, uma das muitas tecnologias que fazem parte de todo esse novo conjunto do ecossistema das blockchains. 


Além disso, o professo Ricardo também pretende fazer uso das Plataforma Opensea Polygon e da Uptick, além da ferramenta Metamask que é uma carteira crypto usada tanto para gerenciar ativos digitais numa rede blockchain, como para estabelecer conexões no contexto do padrão da Internet descentralizada da Web3:

- [Opensea Polygon](https://opensea.io/learn/blockchain/what-is-polygon): o Polygon da Opensea é considerado um sidechain da rede blockchain Etherium, o qual é também compatível com a EVM ou Ethereum Virtual Machine, de forma que, segundo o seu portal, as principais razões para a escolha de tal arquitetura teria sido **"to reduce Ethereum transaction costs and improve speed[...]Polygon was designed to be a scalable solution for some of Ethereum's pain ponts."**. 
- [Uptick Marketplace](https://www.uptick.network/marketplace.html): em sua plataforma, a Uptick se apresenta como uma NFT Multi-hain e Cross-chain, pensada para prover implementação de NFTs através de múltiplas plataformas e para suportar **"interoperability betwwen all homogeneous Cosmos chains and heterogeneous EVM chains"**.
- [Metamask.io](https://metamask.io/): entre as diversas características dessa carteira de criptomoedas, é possível fazer a armazenagem de moedas, tokens e chaves, realizar trocas ou exchanges, realizar compras, recolher recompensas, etc.


>[!NOTA]
> Interessante notar que ao se tratar da questão dos Tokens em geral, haveria aí um grande diferencial em relação ao funcionameto de todo esse novo ecossistema das blockchains, pois a Bitcoin com a sua arquitetura e protocolo simplificados e focados na descentralização da rede blockchain tratariam os NFTs como artefatos, enquanto que para as redes influenciadas pela Ethereum com a sua EVM tratariam tudo isso como diferentes padrões dentro de uma mesma rede mais complexa, formada por moeda, contratos inteligentes, tokens, DApps, etc.
> [Canal Área Bitcoin: NFTs NO BITCOIN: entenda o que é ORDINALS, como criar INSCRIPTIONS e as consequências pro bitcoin](https://www.youtube.com/watch?v=HGi9m42avu4&t=618s)


<br>

## Trabalhando na Plataforma Opensea Polygon 

Tal qual fora dito anteriormente sobre a solução Polygon da Opensea para escalar o ecossistema de transações de NFT, a Opensea é, em si mesma, considerado o maior marketplace online para gerenciar transações de tokens não fungíveis ou NFTs, permitindo a compra, a venda e a conhagem de itens digitais como arte, etc.

![opensea-nft-online-marketplace](./public/opensea-nft-online-marketplace.png)


<br>

Assim, para podermos criar NFTs dentro da própria plataforma, precisamos fazer o login no site da [Opensea](https://opensea.io/) com a nossa carteira de criptomoedas, que para este laboratório está sendo utilizada a ferramenta Metamask. Observe, ainda, que a plataforma tem compatibilidade com diversas criptomoedas, mas que para efeito desse aprendizado estará sendo utilizada a moeda Polygon e fora buscada uma imagem gratuita no Google:

![criando-primeira-nft-com-opensea-polygono](./public/criando-primeira-nft-com-opensea-polygono-2.png)


<br>

## Trabalhando na Plataforma Uptick

Agora, observando a imagem abaixo, podemos ver que o funcionamento da plataforma Uptick é bastante semelhante ao outro marketplace visto acima, com a diferença que a plataforma Uptick é conectada por meio da ferramenta **keplr** para gerenciamento de carteira de criptomoedas, como podemos ver no exemplo realizado pelo professor Ricardo:

![uptick-nft-online-marketplace](./public/uptick-nft-online-marketplace.png)


<br>

A seguir, o processo para a criação do NFT é muito semelhante ao anterior, subindo a imagem escolhida, definindo nome, descrição e definindo mais alguns valores de configuração da plataforma:

![professor-ricardo-criando-nft-com-uptick-e-carteira-keplr](./public/professor-ricardo-criando-nft-com-uptick-e-carteira-keplr.png)


<br>

## O Que São os NFTs?

Os NFTs são ativos digitais, próprios das redes blockchains, tendo sido criados primeiramente na rede Bitcoin, em 2012, como forma de se tentar representar com cores (as **Colored Coins**) os ativos únicos da própria blockchain, de modo que essa teria sido a base conceitual para o surgimento da funcionalidade.


Contudo, esse uso inicial na rede Bitcoin acabou ficando mais como uma moda passageira, de modo que a popularização do conceito só viria posteriormente com as novidades trazidas pela rede blockchain da Ethereum, que pelo uso de sua EVM e pela aplicação de uma padronização com a **ERC-721** (Ethereum Request for Coments), tornou a funcionaliade mais flexível e com uso extendido, tendo o famoso jogo **CryptoKitties** se tornado uma grande sensação para a criação e a negociação de NFTs naquele momento. 


Assim, segundo a **ERC-721**, os tokens não fungíveis seriam aqueles que não poderiam ser trocados por outro de igual valor, de modo que isso abriria a oportunidade para a representação de um **ativo único** ou coleconável, isto sem contar todas as outras caractertísticas herdadas das redes blockchain das quais pertencem:

- Identificação e metadados armazenados seguramente na rede blockchain.
- Propriedade digital identificável (baseada em pseudoanimato), que pode ser transferida ou transacionada.
- Poder fazer parte ou integrar uma infinidade de aplicações ou sistemas descentralizados, como a de jogos (CryptoKitties), arte digital, colecionáveis, bilhetes de eventos, etc.
- Histórico e rastreabilidade assegurados com a imutabilidade das redes blockchain.


<br>

## Duas Diferentes Arquiteturas para o Uso de NFTs

Como visto, embora os ativos conhecidos como NFTs sejam naturais das rede blockchains, eles não existiriam sempre da mesma forma em cada uma dessas redes, uma vez que isto dependem principalmente das arquiteturas e dos modelos de implementação de cada rede específica, sendo que, de forma geral, dois seriam os padrões mais distintos:

1. **Bitcoin**: dentro da rede Bitcoin, os NFTs ainda são um conceito em construção, apesar de terem aparecidos aqui ainda em 2012.
2. **Ethereum**: foi o ecossistema que popularizou o ativo e o que já possui definições e padrões já mais robustos pensando em termos da integração do ativo à rede e à realização das transações.


Nesse sentido, lembramos, aqui, que o padrão arquitetural do Ethereum é o de virtualização do processamento com as suas EVM e um tendência a se buscar expandir ao máximo a constituição de diferentes ativos e até mesmo aplicações executando por sobre a rede Ethereum de modo que tudo isso pudesse ser absorvido mais facilmente pela sua complexa rede de blockchain.


Do outro lado, o Bitcoin é uma blockchain com um conceito mais simples de rede voltado a garantir de forma mais completa a descentralização e a defesa contra a censura ou restrições por agentes externos. Ademais, devido a sua arquitetura mais simples, bem como pela sua aplicação de um modelo de consenso mais robusto, embora mais custoso em termos energéticos, a rede Bitcoin é considerada também a rede mais segura e resiliente para enfrentar problemas em geral.  


Em termos mais específicos para o uso dos NFTs, como fora dito, a rede ainda se encontra em um momento de teste para decidir sobre os melhores caminhos para realizar a padronização do uso dessa forma de ativo digital (e de outros semelhantes).


Isto porque, no momento, haveria duas formas de se trabalhar com os NFTs:

1. Pelo uso do NFT integrado à blockchain principal.
2. Pelo uso do NFT por meio da aplicação das **Sidechains**.


Seja como for, essa é uma questão ainda candente na comunidade Bitcoin, porque existem boas razões para defender tanto um, quanto a outra forma de uso, cada qual trazendo benefícios de dificuldades particulares.


Assim, a ideia de se integrar diretamente os ativos ou artefatos digitais à blockchain principal poderia enfraquecer todos os ideais tradicionais de uma rede simples, voltada principalmente à descentralização das operações e à resistência contra restrições e censura vindas de fora da comunidade. Além de haver uma competição desses novos ativos com a base monetária ou **suplly** da rede, por causa do uso de recursos de processamento em geral.


E, do outro lado, os argumentos em favor do uso das Sidechains, embora pudesem servir para evitar todos esses efeitos descritos acima, isto traria restrições inclusive para a rede principal, que por causa da base monetária escassa, possui um problema de **interesse** na mineração a ser definido à medida em que cai a própria produção de novas moedas, problema que poderia facilmente ser resolvido pela inserção dos novos ativos digitais na rede, que consequentemente traria aumento de receita para a mineração dos blocos da rede como um todo.   
 

<br>

## Outros links:

 - [linkedin:] https://www.linkedin.com/in/marcus-vinicius-richa-183104199/
 - [Github:] https://github.com/ahoymarcus/
 - [My Old Web Portfolio:] https://redux-reactjs-personal-portfolio-webpage-version-2.netlify.app/



