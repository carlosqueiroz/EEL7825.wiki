Tiro descritores do objeto, tiro os padrões e separo por classes, exemplo (folha) largura e altura (escolho  o descritor e rotulo de acordo com os dados do especialista)


- separação ( escolher descritores que separem os padrões) 


Padrão  desconhecido ( padrão X) - QUal é a classe mais proxima do padrão desconhecido?
quao proximo o meu padrão esconhecido está de uma classe conhecida?


O que é o padrão = Vetor de descritores. (

Classe = similaridade de valores entre os descritores..

Exemplo bolinha amarela - descritor cor...

--

Separar circulos de quadrados

classe 1 - circulo

classe 2 quadrado

descritor = assinatura ( pra cada circulo da base eu extraio a assinatura - discretizo e pego o valor e coloco em vetor de valores"Descritores")

se chegar padrão desconhecido vou comparar se ele está proximo a classe...

como comparo = conceito de distancia 

- Decision theoric methods
-- vetor de escalares ( altura, comprimento, etc...)
-- (podemos usar rede neora, classificador de bayes, distancia)

- classificador de minima distancia (minimum distance classifier)- Calcular centroid para cada classe (é o ponto de referencia que eu uso para calcular o quanto o objeto desconhecido está longe um do outro)
comparo a distancia euclidiana....
X = padrao desconhecido
Mj - classe... ou prototipos....
x = [w;l]
mi=[media de toras altura, medias de todas largura]  = [4,3;1,3]
mj = [media de toras altura, medias de todas largura]  = [1,4;5,3] 

[w;l] = [1,2 5,3] - 1/2[1,5;5,3][1,5;0,3]

...
..
..
acho a fronteira de decisão ( quando a função é igual a zero) 

função de desição =  se maior que zero pertence a uma classe sefor menor que zero pertence a outra. 

técnica muito utilizada, porem não leva em consideração o espalhamento dos padrões.... (vejo a matriz covariancia(correlação) entre os padrçoes proximos ( figura 12.6) se  dois padrões são próximos, eu adiciono um descritor para tentar resolver...
na teoria posso colocar infinitos descritores.... no mesmo padrão vejo o desvio padrão pra ver se ele está bom...

se não diferenciar eu uso outro classificador...

DESCRITORES DEVEM SER BONS SEPARADORES!!!!  SE PLOTAR NO R2 PLOTO E VEJO QUAIS SEPARAM MAIS OS PONTOS...




CLASSIFICADOR BAESIANO - OPTIMUM STATISTICAL CLASSIFIERS
qual é a perda que eu tenho se escolhi a classe k se era a j - calculo o risco....


pra minimizar o riscto faço com o primeiro produto seja menor que o outro... P1<P2

essa abordagem leva em conta a covariancia....
se escolher a distribuição de densidade seja normal tiro o log para se livrar da exponensial uso os protoripos com a matrix de covariancia

a desizão é mais inteligente para covariancia...

probabilidade a priore ln P(w) = pego dos dados, exemplo a flor de lotus tem a maior folha ou tem a probabilidade de ter mais dela no mundo....

vou ter um numero quando calculo...




NAO POSSO MISTURAR TESTE COM TREINAMENTO

não uso dados do treinamento no teste!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

separar dados de teste para treinamento!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

tenho que ter os dados rotulados!!!!!!

....
se não tiver a função bem definida eu uso rede neural.........

neuronio é um produto interno  de peso com o valor de entrada....

W = peso
x= padrão de entrada

consigo elaborar planos de decisão mais complexos...


usar backpropagation...

época == rodo o backpropagation até não mudar mais....

não é legal pq ele adapta os pesos de forma que você não controla....


consigo com ela generalizar conceitos...

se teno poucos exempolos uso bootstrap para treinar a rede ( coloco varias versoes com ruido do meu dado e uso pra treinar...)





CLASSIFICADOR POR CORRELAÇÃO (MATCHIN BY CORRELATION)

coisas com formato parecido... onde está a letra D...em uma foto com A B C D....  faço correlação e divido pela energia, o pronto que der o maior valor é o objeto que eu quero...

nao funciona em rotação e escalamento...




posso casar com decisão...




CLASSIFICADOR NÃO PARAMETRICO - FUNCIONA BEM -  PROBLEMAS QUE NAO TENHO IDEIA DA DISTRIBUICAO...
CLASSIFICAÇÃO NÃO SUPERVISIONADA -
pra funcionar tenho que saber o numero de classes...

K - MEANS ( aprende por si só onte estão os prototipos) - problemas 

sei o numero de classe ( 2 tipos de objetos, 3 tipos... etc..

suponho que tenho dois descritores ( que separam bem) ...

neste problema eu nao uso um especialista ( não tenho como treinar)  - jogo valores aleatorios  no espaço  e vejo quais sao os valores proximos...  processo interativo... o prototipo converge para o centroide da classe mais proxima...

posso usar junto processo de decisão....


SVM - outra tecnica onde separa duas classes por um vetor  ( não é superior a rede neural em alguns) muitos dados não funciona direito... eu nao uso o centroid uso a borda pra tomar decisam parece com o conceito de distancia....







..............





COMO ESCOLHO O DSCRITOR?

MAIS GENERICA = TÉCNICA N-1 - USO DEZ DESCRITORES, TIRO 1 DESCRITOR, CAIU O DESEMPENHO? NÃO ENTÃO TIRO MAIS UM DESCRITOR....
TIRO ATÉ O DESEMPENHO NÃO CAIR... 

NA TEORIA QUANTO MAIS DESCRITOS MELHOR....

BOM DESEMPENHO COM MUITOS DESCRITORES USO MUITOS DADOS...







PROCURAR BIBLIOTECA BLOBS EM OPEN CV



EM ALGORITHM - APRENDIZADO ESTATISTICO DE FORMA INTERATIVO.. É EXTENSÃO DO K-MENS (CONSIDERA A MERIA DOS CENTROIDES E CALCULA O ESPALHAMENTO DAS NUVENS) MELHOR QUE O K-MEANS - PROBLEMA REAL... COISAS NÃO GAUSSIANAS...