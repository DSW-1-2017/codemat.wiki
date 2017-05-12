# Padrões GoF
## Decorator
### Contexto
### Padrão Original

[[images/decorator_pattern.png]]

### Adaptação para Ruby on Rails

[[images/my_decorator.png]]

#### Simple Delegator

## Factory Method
### Contexto

O objetivo desse padrão é encapsular a escolha da classe concreta a ser utilizada para a criação de objetos de um tipo específico.Ele é interessante para reutilização, manutenibilidade, coesão de código.


Se optarmos por ampliar as categorias de dojo, basta adicionarmos uma classe construtora para a classe associada. << FATA COMPLEMENTAR.
### Padrão Original

![Factory Method UML](https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKcUU3cmVGMkk0TUE)
<a href="Factory Method UML"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKcUU3cmVGMkk0TUE" align="left" width="250" ></a>

### Adaptações para Ruby on Rails

#### 1) STI

#### 2) Polymorphic Association

## Template Method
### Contexto

O objetivo deste padrão é definir a ordem na qual determinados passos devem ser realizados a fim de resolver um problema, mas permitir que esses passos sejam realizados de formas diferentes de acordo com o contexto.

Dessa forma, o padrão foi utilizado em conjunto com o Factory Method a fim de definir quais os passos deveriam ser feitos ao criar um Dojo.
 
Pensamos inicialmente que todos os tipos de Dojo teriam alguns atributos (e relações com outras classes) diferentes e outros semelhantes. Portanto, ao criar um tipo de Dojo, os atributos (e as relações com outros objetos) que fossem comuns seriam especificados diretamente na função “template”, porém os específicos de cada tipo de Dojo seriam definidos nas classes correspondentes e chamadas pela função “template".

### Padrão Original

![Template Method UML](https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKWHhCRU9SX0ZRbUU)

### Adaptações para Ruby on Rails

**Diagrama da Implementação:**
![Template Method Implementation](https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKekpaaU42ZGRWZEk)

**Código Implementado:**

Foram utilizados os seguinte arquivos para a implementação desse padrão:
![](https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKem1EcDhqMEdIQUU)

Classe abstrata (DojoCreator) em que o template é definido:
![](https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKbWdDY0pVU0F4UUE)


Classe concreta (KataCreator):
![](https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKaFNjYmRuNUY3YUU)


Classe concreta (RandoriCreator):
![](https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKN1dpbWdQVGRmREU)

**Observações**

Esse padrão foi removido do projeto DEVIDO a...

## Observer

### Padrão Original

[[images/observer_pattern.png]]

### Adaptação para Ruby on Rails

[[images/my_observer_pattern.png]]

### Observer x PubSub

## Facade

# Padrões Grasp
## Creator
## High Coesion
## Controller