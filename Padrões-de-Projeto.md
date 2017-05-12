# Padrões GoF
## Decorator
### Contexto
### Padrão Original
### Adaptação para Ruby on Rails
#### Simple Delegator

## Factory Method
### Contexto

### Padrão Original

### Adaptações para Ruby on Rails

#### 1) STI

#### 2) Polymorphic Association

## Template Method
### Contexto

O objetivo deste padrão é definir a ordem na qual determinados passos devem ser realizados a fim de resolver um problema, mas permitir que esses passos sejam realizados de formas diferentes de acordo com o contexto.
Dessa forma, o padrão foi utilizado em conjunto com o Factory Method a fim de definir quais os passos deveriam ser feitos ao criar um Dojo. 
Pensamos inicialmente que todos os tipos de Dojo teriam alguns atributos (e relações com outras classes) diferentes e outros semelhantes. Dessa forma, ao criar um tipo de Dojo, os atributos (e as relações com outros objetos) que fossem comuns seriam especificados diretamente na função “template”, porém os específicos de cada tipo de Dojo seriam definidos nas classes correspondentes e chamadas pela função “template".

### Padrão Original

![Template Method UML](https://lh5.googleusercontent.com/OAhVr3UpJo6jH_dKNuZqpcB8i0O4qiTo-QLxuXFRyeRUuIwUJ6w2QMH5DgdzZ2OwE4Vh-fXOL77W_bE=w2270-h1464-rw)

### Adaptações para Ruby on Rails

Diagrama da Implementação:
![Template Method Implementation](https://lh3.googleusercontent.com/EV2PN_tjoqmRoo6SbRbdynpXu2JcKUTrPRFt4eA3LliqbU_Y6KvyWYOAhJJeuo4Jj0gqthUJ3WheDzU=w2270-h1464-rw)

Código da Implementação:

Foram utilizados os seguinte arquivos para a implementação desse padrão:
![](https://lh3.googleusercontent.com/D55GvP85cT4CEqCjHnKViv9zoQX-9ZibJiQeGhTLPcp4AAUzr8EX40wqQu4nChf7QWhe1DYWT-nSWEU=w2270-h1464)

Classe abstrata (DojoCreator) em que o template é definido:
![](https://lh4.googleusercontent.com/ibgDGs4Gk_n5-CWzAyDFLq6bQHF8SXTPDEoHBAr0VtFZrzdcpZG3a--BLOVAd3Ph8fCw7rJq9HOi1qU=w2270-h1464-rw)


Classe concreta (KataCreator):
![](https://lh6.googleusercontent.com/XHroZEBn6hneYqCQEDby5e1BvCTcHkTrUlU-7bzaZqSiZ3Nic9Z-iNz6UdrFm9ueRyPfSIF-QOK1PFc=w1788-h1464)


Classe concreta (RandoriCreator):
![](https://lh5.googleusercontent.com/Ceo4m7lj6Vf5UQYqUY1r-pI-C3_g6dn_A4AzUFS19TxFkAXENOJ_lEQ2vF9qJsfE_CJuvF5oAbhEyxg=w2270-h1464)

## Observer x Pub Sub
## Facade

# Padrões Grasp
## Creator
## High Coesion
## Controller