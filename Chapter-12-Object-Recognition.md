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
Mj - classe...
x = [w;l]
mi=[media de toras altura, medias de todas largura]  = [4,3;1,3]
mj = [media de toras altura, medias de todas largura]  = [1,4;5,3] 

[w;l] = [1,2 5,3] - 1/2[1,5;5,3][1,5;0,3]

...
..
..
acho a fronteira de decisão ( quando a função é igual a zero) 

função de desição =  se maior que zero pertence a uma classe sefor menor que zero pertence a outra. 

técnica muito utilizada, porem não leva em consideração o espalhamento dos padrões.... (vejo a covariancia(correlação) entre os padrçoes proximos ( figura 12.6) se  dois padrões são próximos, eu adiciono um descritor para tentar resolver...
na teoria posso colocar infinitos descritores.... no mesmo padrão vejo o desvio padrão pra ver se ele está bom...



DESCRITORES DEVEM SER BONS SEPARADORES!!!!  SE PLOTAR NO R2 PLOTO E VEJO QUAIS SEPARAM MAIS OS PONTOS...










