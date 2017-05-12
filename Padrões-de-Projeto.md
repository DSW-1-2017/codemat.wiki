# Padrões GoF
## Decorator
### Contexto

Com o crescimento do software e o desenvolvimento de novas funcionalidades, a tendência dos arquivos da view é tornarem-se um grande impedimento à garantia de manutenibilidade do programa. A redução desses arquivos pode ser feita de diversas maneiras diferentes. Uma das abordagens mais utilizadas é a separação desses diversos arquivos em _partials_, pequenas porções de HTML embarcado que juntos constituem uma página completa.  
O grande problema se concentra no excesso de condicionais inseridos nas views, os quais servem para renderizar diferentes parciais dependendo das informações dos objetos que estão sendo inseridas.  
Uma maneira de evitar que isso aconteça e as _views_ fiquem carregadas de lógica é implementar decorators que sabem qual template renderizar para uma determinada chamada genérica, reduzindo significativamente a quantidade de caminhos condicionais nas _views_.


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

<a href="Factory Method UML"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKcUU3cmVGMkk0TUE"  width="400" ></a>

### Adaptações para Ruby on Rails

Visto que a camada de persistencia utilizada é baseada em um banco de dados relacional, os dados das classes filhas poderiam ser armazenadas das seguinte formas:

* Uma tabela para cada classe filha e nenhuma tabela para a classe pai.

* Uma tabela para cada classe filha e uma classe pai com dois campos adicionais (armazenando a ID e o tipo) das classes filhas - **Polymorphic Association**.

* Somente uma tabela na qual os dados das classes filhas são salvos juntamente com os dados das classes pai - **STI (Single Table Inheritance)**.

#### 1) STI
SIT ou Single Table Inheritance é um técnica interessante para ser utilizada quando as classes filhas tem os mesmos atributos ou muito poucos atributos diferentes.
Isso porque, caso existam diversos atributos diferentes, muitos campos da tabela serão vazios.


_#### 2) Polymorphic Association (REMOVIDO)_
_Ao longo do projeto, foi utilizado Polymorphic Association, prevendo que tipos diferentes de Dojos teriam uma quantidade relevante de atributos diferentes. Dessa forma, seria interessante ter uma tabela para cada tipo de Dojo._

_Pode ser verificado no commit: COLOCAR HEAD..._


_Controller onde DojoFactory é chamado:_

_<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKbE5RdVB4R2tMcmM"  width="400" ></a>_

_Classe abstrata (DojoCreator) em que o template é definido:_

_<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKbWdDY0pVU0F4UUE"  width="300" ></a>_


_Classe concreta (KataCreator):_

_<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKaFNjYmRuNUY3YUU"  width="300" ></a>_


_Classe concreta (RandoriCreator):_

_<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKN1dpbWdQVGRmREU"  width="300" ></a>_



## Template Method (REMOVIDO)

Pode ser verificado nos commits: 

### Contexto

O objetivo deste padrão é definir a ordem na qual determinados passos devem ser realizados a fim de resolver um problema, mas permitir que esses passos sejam realizados de formas diferentes de acordo com o contexto.

Dessa forma, o padrão foi utilizado em conjunto com o Factory Method a fim de definir quais os passos deveriam ser feitos ao criar um Dojo.
 
Pensamos inicialmente que todos os tipos de Dojo teriam alguns atributos (e relações com outras classes) diferentes e outros semelhantes. Portanto, ao criar um tipo de Dojo, os atributos (e as relações com outros objetos) que fossem comuns seriam especificados diretamente na função “template”, porém os específicos de cada tipo de Dojo seriam definidos nas classes correspondentes e chamadas pela função “template".

### Padrão Original

<a href="Template Method UML"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKWHhCRU9SX0ZRbUU"  width="400" ></a>

### Adaptações para Ruby on Rails

**Diagrama da Implementação:**

<a href="Template Method Implementation"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKekpaaU42ZGRWZEk"  width="400" ></a>

**Código Implementado:**

Foram utilizados os seguinte arquivos para a implementação desse padrão:

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKem1EcDhqMEdIQUU"  width="150" ></a>


Classe abstrata (DojoCreator) em que o template é definido:

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKbWdDY0pVU0F4UUE"  width="300" ></a>


Classe concreta (KataCreator):

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKaFNjYmRuNUY3YUU"  width="300" ></a>


Classe concreta (RandoriCreator):

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKN1dpbWdQVGRmREU"  width="300" ></a>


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