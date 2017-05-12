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

![Template Method UML](https://lh3.googleusercontent.com/7uiTVvCRCHO1TdmFQ-13fcuTWTmR1XONHB9sRWwQ8SqwXv9v6Ef8PvYBXyFjXQWIYyisUE-_LzSDu-k=w1788-h1464-rw)

### Adaptações para Ruby on Rails

![Template Method Implementation]
Diagrama da Implementação:

(https://lh3.googleusercontent.com/EV2PN_tjoqmRoo6SbRbdynpXu2JcKUTrPRFt4eA3LliqbU_Y6KvyWYOAhJJeuo4Jj0gqthUJ3WheDzU=w2270-h1464-rw)

Código da Implementação:

Foram utilizados os seguinte arquivos para a implementação desse padrão:
![](https://lh6.googleusercontent.com/AUwzhpOQ24Ea7TfHA3U9Ir43puxZBZtiYFMy_q0Gxs-CPvP2YZuO3fwuIjAoh2X1NHyjBzjPmjClckk=w2270-h1464)

Classe abstrata (DojoCreator) em que o template é definido:
![](https://lh4.googleusercontent.com/82gy4rVDa3XQ50RBsgxmO4PMfMNjatl4fOyopNkg1dMBQi8OqYNCr4_uZSV3fe2E_CP-38Z3jywQ4F0=w2270-h1464-rw)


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