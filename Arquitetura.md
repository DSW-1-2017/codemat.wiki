### 1. Introdução
A razão deste documento é apresentar a arquitetura que será utilizada na plataforma de dojos _CodeMat_. Assim, procura-se atingir a compreensão mútua entre os desenvolvedores do projeto, de forma que se torne completamente clara e significante a estrutura utilizada para desenvolver o _software_, além das consequências que a escolha de tal arquitetura implica na construção em si da solução.

#### 1.2. Escopo
O _CodeMat_ é um _software_ projetado para a otimização do processo ensino-aprendizagem sobre a metodologia de dojos. Este documento especificará a arquitetura utilizada no projeto, visando uma padronização para as decisões que serão tomadas durante o desenvolvimento da plataforma, de forma a maximizar, assim, a objetividade do desenvolvimento e reduzir o riscos inirentes a má compreensão do objeto a ser construído por algum membro da equipe.

# Diagrama Arquitetural

### Versão 1
A tecnologia utilizada para a construção da aplicação foi o framework Ruby on Rails, que possui uma arquitetura MVC padrão.
* _Model_: Camada de persistência dos dados.
* _View_: Camada de apresentação (UI - User Interface)
* _Controllers_: Camada entre a view e a model, que faz a comunicação entre elas.
* _Routers_: As rotas são as urls que referenciam a determinadas controllers.

[[images/arquitetura.jpg]]


### Versão 2
Visando dinamizar a forma como a interação entre o _software_ e os usuários ocorre, faremos a utilização do _Action Cable_ do _Rails 5_, uma _gem_ nativa que implementa um protocolo _websocket_ entre cliente e servidor. Isso implica em uma maior autonomia e velocidade para realizar atualizações em tempo real nos diferentes navegadores que acessam a plataforma simultaneamente, entregando para o usuário uma sensação de controle, resposta e dinamica.
	
* _Action Cable Channel_: É o canal onde ocorre a comunicação persistente, que conecta o servidor ao usuário utilizando-se do _Rack_ e _Redis_.

* _Rack_: Interface para o desenvolvimento de aplicações _Web_, controlando as requisições e respostas HTTP. Por um lado, mantêm a conexão entre o _browser_ e as _controllers_ normalmente, através do padrão requisição/resposta HTTP. Por outro lado, abre e mantêm uma conexão persistente com o servidor, para cada instância da aplicação que necessita de atuar em _real time_.

* _Redis_: Estrutura de armazenamento de dados _open source_ utilizada como banco de dados, cache e/ou organizador de fluxo de mensagens. Atua aqui como banco de dados à nível de memória, guardando as informações mais voláteis (perguntas e respostas em tempo real), enviando pacotes de dados, de tempos em tempos, para a gravação persistente.


* _Model_: Contém dados ou Informações sobre a aplicação, além do estado da mesma, juntamente com as regras do negócio, ou seja, representa os dados do sistema a partir de informações abstraídos do mundo real.;

* _View_: Interface da aplicação, renderizando formulários, páginas, informações, etc. É passiva, ou seja, não faz processamento lógico dos dados.

* _Controller_: Realiza operações ou manipulações nos dados/informações interagindo com a _Model_ e interpretando os eventos realizados na _View_. Dessa maneira, essa camada é responsável por fazer a interação entre o usuário e o sistema.

[[images/arquitetura-websocket.png]]
