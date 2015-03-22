#Distribuições de probabilidades univariadas e discretas

###Bernoulli
Supondo uma experiência com 2 resultados possiveis: sucesso ou insucesso, sendo que sucesso tem probabilidade p e insucesso 1-p.

Uma variável aleatoria que assume o valor de 1 em caso de sucesso e 0 em caso de insucesso é chamada uma variável aleatoria de Bernoulli - ou diz-se que se trata de uma distribuição de Bernoulli.


![](http://qph.is.quoracdn.net/main-qimg-622a0a1103f817fc714cb338a918a1f1?convert_to_webp=true)

**Definição**
As variaveis aleatórias de Bernoulli caracterizam-se da seguinte forma:

Sendo X uma variável aleatória discreta, e o seu suporte (todos os pontos que tem probabiliade positiva de ocorrer) ser Rx={0,1}. 

Sendo também p ∈ (0,1), diz-se que X tem uma distribuição de Bernoulli com parametero p se a sua função de probabiliade é 

![](http://images1.statlect.com/Bernoulli_distribution__10.png) 

Na função acima, qualquer indicador(variavel aleatoria que assume o valor 1 se um evento de X ocorre e 0 se não) é uma variavel aleatoria Bernoulli.

**Valor esperado**
E[X] = p

**Variância**
Var[X] = p(1-p)

**Função de distribuição Bernoulli**
![](http://images1.statlect.com/Bernoulli_distribution__31.png)


**Relação entre a distribuição Bernoulli e a binomial**
A soma das variaveis aleatorias independentes de Bernoulli é uma variavel aleatoria binomial.

###Distribuição binomial
Considerando novamente uma experiência com dois resultados possiveis: sucesso ou insucesso.
Suponha-se que essa experiência é repetida várias vezes e que os resultados são independentes entre si.
O numero de vezes em que a experiência foi um sucesso é uma variável aleatória cuja distriuição se diz **binomial**. 

Esta distribuição, tem dois parameteros, **n**, numero de repetições da experiência e **p**, a probabilidade de uma experiência isolada.

Pode ser vista como **a soma das experiências individuais Bernoulli  mutuamente independentes** que assumem o valor 1 para o caso de sucesso e 0 caso contrário.

**Definição**
A distribuição de Bernoulli caracteriza-se da seguinte forma:

Sendo X uma variável aleatória discreta e n ∈ ℕ e p ∈ (0,1). Sendo o suporte(conjunto de pontos amostrais cuja probabilidade de ocorrer é positiva) de X :

Rx={0,1,..,n}

Diz-se que X tem uma distribuição binomial com parâmetros n e p se a sua funçao de distribuição é:

![](http://upload.wikimedia.org/math/1/d/5/1d53e4a0d17e17adfeb7f53ecca9df5d.png)

onde![](http://upload.wikimedia.org/math/c/2/d/c2d02458d8c35f11e465c639ba62f081.png) é um coeficiente binomial.

**Relação com a distribuição de Bernoulli**

A distribuição binomial está relacionada com a distribuição de Bernoulli.
As seguintes proposições mostram como.

**Proposição**
Se uma variável aleatória X tem uma distribuição binomial com parameteros n e p, com n=1,  então X é uma distribuição de Bernoulli com parameteros p.

**Proposição**
Se uma variavel aleatoria X tem uma distribuição binomial com parameteros n e p, então X é uma soma de n variaveis aleatorias de Bernoulli juntas e independentes com parametero p.

**Valor esperado**
E[X] = np

**Variancia** 
Var[X] = np(1-p)

**Função de distribuição**
|arranjar gráfico|


### Poisson
A distribuição de Poisson é relacionada com a distribuição exponencial.


#Distribuições de probabilidades univariadas e continuas

###Exponencial 


 

