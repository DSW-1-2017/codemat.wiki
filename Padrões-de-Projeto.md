# Padrões GoF
### 1. Decorator
#### 1.1 Contexto

Com o crescimento do software e o desenvolvimento de novas funcionalidades, a tendência dos arquivos da view é tornarem-se um grande impedimento à garantia de manutenibilidade do programa. A redução desses arquivos pode ser feita de diversas maneiras diferentes. Uma das abordagens mais utilizadas é a separação desses diversos arquivos em _partials_, pequenas porções de HTML embarcado que juntos constituem uma página completa.  
O grande problema se concentra no excesso de condicionais inseridos nas views, os quais servem para renderizar diferentes parciais dependendo das informações dos objetos que estão sendo inseridas.  
Uma maneira de evitar que isso aconteça e as _views_ fiquem carregadas de lógica é implementar decorators que sabem qual template renderizar para uma determinada chamada genérica, reduzindo significativamente a quantidade de caminhos condicionais nas _views_.


#### 1.2 Padrão Original

<a href="Decorator UML"><img src="https://raw.githubusercontent.com/wiki/DSW-1-2017/codemat/images/decorator_pattern.png"  width="400" ></a>

#### 1.3 Adaptação para Ruby on Rails

A classe nativa do Ruby, Simple Delegator, retira a necessidade de se implementar uma herança direta entre Dojo e DojoDecorator. A utilização dessa classe é explicada no item 1.4.  
Além disso, a utilização de Procs do Ruby, blocos de código tratados como objetos, permite a implementação dinâmica de diferentes comportamentos dependendo do objeto decorado. No nosso caso, os métodos de renderização passam diferentes parâmetros para diferentes templates, isso simula a criação das classes RandoriDecorator e KataDecorator.  

<a href="Decorator UML"><img src="https://raw.githubusercontent.com/wiki/DSW-1-2017/codemat/images/my_decorator.png"  width="400" ></a>

#### 1.4 Simple Delegator

Implementação do padrão Delegator nativo do Ruby. Essa classe provê uma maneira de delegar todas as chamadas de métodos para um determinado objeto passado no construtor. Também é possível modificar o objeto a partir de sua instância.

### 2. Factory Method
#### 2.1 Contexto

O objetivo desse padrão é encapsular a escolha da classe concreta a ser utilizada para a criação de objetos de um determinado tipo. Ou seja, define uma interface para a criação de um objeto, mas deixa as subclasses decidirem qual classe instanciar. Ele é interessante para reutilização, manutenibilidade, coesão de código. 

Como ele permite delegar o processo de instanciação às subclasses, pode ser aplicado quando um gargalo da aplicação é o grande número de instanciações, podendo, dessa forma, melhorar o desempenho da aplicação nessa situação.

Ao utilizar esse padrão, se optássemos por criar novos tipos de Dojos, bastaria adicionarmos uma classe fábrica para o novo tipo de dojo, e esta seguiria a interface definida previamente, não sendo necessárias muitas alterações no restante do código. Percebe-se, portanto, que o foco do grupo ao utilizar este padrão foi em facilitar a manutenção e expansão do software, apesar de ele também ser útil em outros aspectos.


#### 2.2 Padrão Original

<a href="Factory Method UML"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKcUU3cmVGMkk0TUE"  width="400" ></a>

#### 2.3 Adaptações para Ruby on Rails

Visto que a camada de persistencia utilizada é baseada em um banco de dados relacional, os dados das classes filhas poderiam ser armazenadas das seguinte formas:

* Uma tabela para cada classe filha e nenhuma tabela para a classe pai.

* Uma tabela para cada classe filha e uma classe pai com dois campos adicionais (armazenando a ID e o tipo) das classes filhas - **Polymorphic Association**.

* Somente uma tabela na qual os dados das classes filhas são salvos juntamente com os dados das classes pai - **STI (Single Table Inheritance)**.

##### 2.3.1 STI
SIT ou Single Table Inheritance é um técnica interessante para ser utilizada quando as classes filhas tem os mesmos atributos ou muito poucos atributos diferentes.
Isso porque, caso existam diversos atributos diferentes, muitos campos da tabela serão vazios.

Diagrama UML da implementação:

<a href="Factory Method Impl UML"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKbHN0LVdPNzZyUmc"  width="500" ></a>

Código da implementação:

Classes "fábricas":

<a href="Factory Method Impl Code"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKdV9ldWhUWDRRakU"  width="300" ></a>

Controller de onde DojoFactory é chamado:

<a href="Factory Method Impl Code 2"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKSkZsaHJhd1JUV0U"  width="300" ></a>

"Hash" dojos_factories:

<a href="Factory Method Impl Code 3"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKaWdiZHFmWjZBV2M"  width="300" ></a>


##### 2.3.2 Polymorphic Association **(REMOVIDO)**

Ao longo do projeto, foi utilizado Polymorphic Association, prevendo que tipos diferentes de Dojos teriam uma quantidade relevante de atributos diferentes. Dessa forma, seria interessante ter uma tabela para cada tipo de Dojo.

Nesta situação, diferentemente do STI, a tabela Dojo seria criada na classe relacionada a "fábrica genérica" e as tabelas dos tipos de Dojo nas "fábricas" específicas (relacionadas a eles). Isso ocorreria devido a necessidade de criação de uma tabela para a classe Dojo. Portanto, o foco não seria em melhorar a performance na criação, mas sim facilitar a manutenção e expansão do software.

<a href="Factory Method Impl"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKT3B6RS1yZVFKakk"  width="500" ></a>

Controller de onde DojoFactory é chamado:

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKbE5RdVB4R2tMcmM"  width="400" ></a>

Classe abstrata (DojoCreator) em que o template é definido:

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKbWdDY0pVU0F4UUE"  width="300" ></a>


Classe concreta (KataCreator):

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKaFNjYmRuNUY3YUU"  width="300" ></a>


Classe concreta (RandoriCreator):

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKN1dpbWdQVGRmREU"  width="300" ></a>

**Observações:**

* A implementação desse padrão utilizando Polymorphic Association foi substituída por STI, pois percebeu-se que os atributos entre os diversos Dojos seriam muito parecidos. Somado a isso o STI tornava o código mais simples e se adequava melhor ao padrão Factory Method.

### 3. Template Method **(REMOVIDO)**
#### 3.1 Contexto

O objetivo deste padrão é definir a ordem na qual determinados passos devem ser realizados a fim de resolver um problema, mas permitir que esses passos sejam realizados de formas diferentes de acordo com o contexto.

Dessa forma, o padrão foi utilizado em conjunto com o Factory Method a fim de definir quais os passos deveriam ser feitos ao criar um Dojo.
 
Pensamos inicialmente que todos os tipos de Dojo teriam alguns atributos (e relações com outras classes) diferentes e outros semelhantes. Portanto, ao criar um tipo de Dojo, os atributos (e as relações com outros objetos) que fossem comuns seriam especificados diretamente na função “template”, porém os específicos de cada tipo de Dojo seriam definidos nas classes correspondentes e chamadas pela função “template".

#### 3.2 Padrão Original

<a href="Template Method UML"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKWHhCRU9SX0ZRbUU"  width="300" ></a>

#### 3.3 Adaptações para Ruby on Rails

**Diagrama da Implementação:**

<a href="Template Method Implementation"><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKekpaaU42ZGRWZEk"  width="300" ></a>

**Código Implementado:**

Foram utilizados os seguinte arquivos para a implementação desse padrão:

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKem1EcDhqMEdIQUU"  width="150" ></a>


Classe abstrata (DojoCreator) em que o template é definido:

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKbWdDY0pVU0F4UUE"  width="300" ></a>


Classe concreta (KataCreator):

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKaFNjYmRuNUY3YUU"  width="300" ></a>


Classe concreta (RandoriCreator):

<a href=""><img src="https://drive.google.com/uc?export=view&id=0B8jEDVP6IcfKN1dpbWdQVGRmREU"  width="300" ></a>


**Observações:**

* Esse padrão foi removido do projeto pois percebeu-se que os atributos entre os diversos Dojos seriam muito parecidos, não sendo necessário um template para a criação deles. Somado a isso, considerando a complexidade adicionada ao código, e ao contexto associado, optamos por remover o padrão.



### 4. Observer

#### 4.1 Padrão Original

[[images/observer_pattern.png]]

#### 4.2 Adaptação para Ruby on Rails

[[images/my_observer_pattern.png]]

## Padrões Grasps aplicados

### 1. Criador

O Criador é um padrão que define quem tem a responsabilidade de criar uma nova instância de uma classe.

Ao longo do projeto como um todo tentamos aplicar esse padrão, definindo qual a classe mais recomendada para criar determinada instância.

### 2. Alta coesão e Baixo acoplamento

São dois padrões sempre buscado no desenvolvimento do projeto, alta coesão é criar classes com comportamentos bem definidos e especificos, e o baixo acoplamento é a descentralização de certas atividades

Tentamos aplicar esse padrão ao longo do projeto como um todo.

### 3. Controller

Controlador é um objeto dentro do sistema que manipula parâmetros de entrada e delegar trabalho para outros.

Isso é o "C" no "MVC". No Rails, temos nossos controladores, que tratam de solicitações de entrada. Mas, de acordo com GRASP, eles devem atender a alguns requisitos:

* O controlador deve delegar o trabalho que precisa ser feito para outros objetos
* Ele só coordena ou controla a atividade
* Ele não deve fazer muito trabalho em si

Assim, é um padrão que o rails tem.

### 4. Polimorfismo

Esse é um princípio de OO bem como um padrão GRASP muito relevante. Ele possibilita definirmos diferentes comportamentos baseado no tipo do elemento no qual esse padrão foi aplicado

Foi utilizado em diversos locais do software, um bom exemplo é que ele serviu como base para os padrões GoFs comportamentais como o observer.

### 5. Variação protegida

Esse princípio está relacionado a proteger objetos, sistemas e subsitemas para que as variações ou instabilidades nesses elementos não tenham um impacto indesejável nos demais.

É utilizado de diversas formas na aplicação. Alguns exemplos são, utilização de atributos e métodos privados ou protegidos e a utilização de classes abstratas ( forçando as classes filhas, implementarem seus métodos abstratos).


### 6. Indireção

Esse princípio prega a criação de uma entidade intermediária a fim de diminuir o acoplamento entre outras duas.

Um simples exemplo da aplicação desse padrão foi a utilização da arquitetura MVC. Ao utilizá-la, automaticamente estamos aplicando a indireção, visto que criamos uma classe intermediária (controller) que realiza a comunicação entre as models e as views.

### 7. Especialista na informação

Esse padrão está relacionado ao fato de entregamos uma responsabilidade a ser realizada para a classe que tem informação suficiente para realizá-la.
Porém, este não deve entrar em conflito com o padrão de Alta Coesão, ou seja, produzir classes exageradamente grandes, com muitas informações.

Ao longo do software, inconscientemente, aplicamos esse padrão, ao criar classes que contém as informações necessárias para realizar operações relacionadas a elas.

### 8. Especialista na informação

Nesse padrão, inventamos uma nova classe, que poderia não existir no domínio do sistema, a fim de, normalmente, aumentar a coesão. É interessante utilizar invenção pura quando o comportamento desejado não pertence a nenhuma outra classe. 

O Factory Method (GOF utilizado) é um tipo de invensão pura, assim como o uso de Controllers e de plugins.