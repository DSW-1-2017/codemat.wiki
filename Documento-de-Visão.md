# 1 Introdução

## 1.1. Finalidade

Este documento tem a finalidade de estabelecer uma visão geral sobre o aplicativo CodeMat, esclarecendo suas características e necessidades.

## 1.2. Escopo

É possível perceber no mundo acadêmico a falta de compartilhamento de conhecimento entre alunos de graduação. Um dos principais motivos disso, é a dificuldade de associar os estudantes interessados em ensinar um assunto e estudantes interessados em aprender. Com isso em mente, o software CodeMat tem como objetivo facilitar a comunicação entre os interessados em aprender aos interessados em ensinar e, dessa forma, suprir a oferta e demanda, tornando esse processo bastante simples

## 1.3. Visão Geral

Este documento contém detalhes das características a respeito da aplicação a ser construída, evidenciando os problemas que estimularam sua criação e as soluções a eles propostas. Serão portanto, evidenciadas, inicialmente as razões que influenciaram o desenvolvimento da aplicação e a descrição dos envolvidos. Posteriormente, serão indicados os recursos e funcionalidades do projeto.

# 2 Posicionamento

## 2.1. Oportunidade de negócio

O universo acadêmico é incontestavelmente abrangente e dinâmico, sendo o acesso à informação e a transformação dessa informação em conhecimento um dos pilares mais importantes na longa jornada dos estudantes dentro da Universidade. A flexibilidade de se poder escolher um conjunto de disciplinas optativas no processo de formação abre portas para que os envolvidos escolham caminhos completamente diferentes e se especializem em uma diversidade inimaginável de assuntos. Nesse aspecto, não só na academia mas em diversos ambientes de propagação da informação existe um enorme problema de integração entre aqueles que detém o conhecimento e aqueles que buscam por esse conhecimento.  
Com o rápido avanço da ciência e da tecnologia e a necessidade de aprender sobre diferentes assuntos, o processo de disseminação do conhecimento se tornou uma área de extrema importância para a computação. É bem verdade que graças a ela, a metodologia de ensino que mais cresce atualmente é o ensino a distância, a partir do uso intensivo de plataformas online. Todavia, essa abordagem se mostra por vezes ineficiente e não abrangente o suficiente para sanar diversos problemas que as pessoas interessadas encontram no decorrer do processo de aprendizagem.  
De acordo com Nonaka e Takeuchi (1997) o conhecimento dentro de qualquer organização possui duas bases, a ontológica e a epistemológica. A primeira diz que o conhecimento só é criado por indivíduos e que o único papel da organização é apoiar e proporcionar contextos para a criação e propagação do conhecimento; já a dimensão epistemológica, segundo Michael Polanyi (1966) possui dois conceitos fundamentais: o conhecimento tácito que é pessoal e específico ao contexto e o conhecimento explícito que pode ser transmitido em linguagem formal, codificada e sistemática. Levando a máxima de que o conhecimento só pode ser propagado quando há uma interação entre esses dois tipos de conhecimento, ou seja, quando aquilo que é ensinado é realmente efetivo e passa a compor o conhecimento tácito daquele que recebeu a informação.  
Na perspectiva epistemológica, existe um percentual significativo de pessoas que se adaptam melhor ao ensino presencial, já que essa favorece de certa forma a interação entre a entidade detentora do conhecimento e aquela que busca o conhecimento. E do ponto de vista ontológico, falta dentro das organizações iniciativas que favoreçam a propagação e a criação de conhecimento. Evidenciando assim o desafio de encontrar mecanismos tecnológicos que facilitem a integração das pessoas em ambientes que tenham como um dos pilares principais de sua cultura organizacional a propagação do conhecimento.  
Da perspectiva tecnológica, esses usuários que buscam aulas, monitorias presenciais podem ter dificuldades de encontrar professores capacitados e com vontade de ensinar determinado assunto, devido a falta de tecnologias voltadas à essa finalidade. Dessa forma, o software proposto tem como objetivo suprir essa demanda existente na sociedade e no mercado atual.

## 2.2. Descrição do Problema

| **O problema é**          | a dificuldade de conectar pessoas interessadas em aulas sobre assuntos específicos              |
|-------------------------|-------------------------------------------------------------------------------------------------|
| **que afeta**              | pessoas interessadas em ensinar ou aprender determinado assunto em um ambiente presencial       |
| **cujo o impacto é**       | o prejuízo na disseminação de conhecimentos, afetando a educação da sociedade como um todo.     |
| **e uma boa solução seria**| Uma aplicação capaz de conectar interessados em ensinar e aprender sobre um assunto específico. |


# 3 Descrição dos Stakeholders

## 3.1. Resumo dos envolvidos

| **Nome**                      | **Descrição**                                                                 | **Responsabilidade**                                                                                                    |
|---------------------------|---------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Equipe de Desenvolvimento | Estudantes da Universidade de Brasília da disciplina Desenho de Software. | Desenvolver e implementar a aplicação descrita neste documento.                                                     |
| Orientador                | Professora e monitores da disciplina Desenho de Software.                 | Responsável por orientar o grupo no desenvolvimento da solução proposta e do processo de desenvolvimento associado. |


## 3.2. Resumo dos usuários

| **Nome**        | **Descrição**                                            |
|-------------|------------------------------------------------------|
| Alunos      | Interessados em aprender sobre determinado assunto.  |
| Professores | Interessados em dar aula sobre um tópico específico. |

## 3.3. Perfis dos Envolvidos

### 3.3.1. Equipe de Desenvolvimento


| **Representantes**        | Alexandre Torres KryonidisEliseu EgewarthHenrique DutraLeonardo CambraiaLuan GuimarãesLucas CostaMiguel Victor Arnaud Wesley Araujo |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Descrição**             | Desenvolvedores                                                                                                                     |
| **Responsabilidades**     | Desenvolvimento, teste e implantação da aplicação.                                                                                  |
| **Critérios de Sucesso**  | Entrega do software com as funções requisitadas implementadas dentro do prazo estipulado.                                           |
| **Envolvimento**          | Alto                                                                                                                                |
| **Comentários/Problemas** |                                                                                                                                     |




### 3.3.2. Orientador



| **Representantes**        | Dr. Milene Serrano (Professora)Rafael Akiyoshi (Monitor)Arthur Temporim (Monitor)                                                                    |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descrição**             | Orientar a equipe de desenvolvimento.                                                                                                                |
| **Responsabilidades**     | Orientar a equipe de desenvolvimento a fim de que a solução final obtida seja de qualidade e aplique os conceitos aprendidos ao longo da disciplina. |
| **Critérios de Sucesso**  | O aplicativo produzido ser de qualidade seguindo os padrões de software e uma arquitetura recomendada.                                               |
| **Envolvimento**          | Alto                                                                                                                                                 |
| **Comentários/Problemas** |                                                                                                                                                      |





## 3.4. Perfis dos Usuários

### 3.4.1. Professores


| **Representantes**        | Professores, Monitores, Coaches                                                                                                               |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Descrição**             | Qualquer pessoa interessada em dar aula.                                                                                                      |
| **Responsabilidades**     | Cadastrar informações relacionadas ao curso que pretende dar. Cadastrar informações relacionadas a sua área de interesse e a sua experiência. |
| **Critérios de Sucesso**  | Aumento na disseminação de conhecimento via aulas e monitorias.                                                                               |
| **Envolvimento**          | Baixo                                                                                                                                         |
| **Comentários/Problemas** |                                                                                                                                               |




### 3.4.2. Estudantes


| **Representantes**        | Alunos                                                                                                                     |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------|
| **Descrição**             | Qualquer pessoa interessada em aprender algum assunto.                                                                     |
| **Responsabilidades**     | Cadastrar informações relacionadas a aula que pretende cursar. Cadastrar informações relacionadas a sua área de interesse. |
| **Critérios de Sucesso**  | Aumento na disseminação de conhecimento via aulas e monitorias.                                                            |
| **Envolvimento**          | Baixo                                                                                                                      |
| **Comentários/Problemas** |                                                                                                                            |




# 4 Visão Geral do Produto
## 4.1. Perspectiva do produto
A plataforma tem como objetivo a facilitação da interação entre pessoas interessadas em compartilhar de alguma forma o conhecimento. A interação será feita de maneira que os usuários interessados em ministrar aulas presenciais poderão criar eventos públicos ou particulares que descrevam além das datas e locais, a ementa do que será ensinado. Ao mesmo tempo, os usuários serão capazes de assinar ou buscar por temáticas para terem acesso às aulas cadastradas.  
Os usuários poderão selecionar locais dentro de uma área específica, o que facilitaria o acesso às aulas presenciais. Haverá maneiras de analisar professores e aulas, para que os demais usuários possam discernir sobre a qualidade da matéria.  
Além disso será possível monetizar ou não cada aula, selecionando um método de pagamento específico.

## 4.2. Resumo dos recursos
| Beneficio para o cliente | Recursos de Suporte |
|--------------------------|---------------------|
| Interação entre interessados em assuntos semelhantes ampliada | Usuários poderão buscar e participar de eventos com uma temática específica de interesse |
| Alunos bem avaliados têm prioridade | As aulas com limitações de vagas serão populadas primeiramente pelos alunos que foram melhor avaliados nas aulas anteriores pelos professores |
| Usuários terão acesso prioritariamente às aulas mais relevantes para seu perfil | Os usuários selecionarão temas e localidade para a busca por aulas, encontrando aulas de seu interesse ordenadas por proximidade |
| Sistema de avaliação baseada na opinião dos envolvidos | Professores e aulas poderão ser avaliados pelos alunos em uma escala de qualidade pré-definida de forma que outros alunos tenham acesso a média das avaliações. Da mesma forma os professores poderão avaliar os alunos para garantir que bons alunos tenham prioridade em aulas com número de vagas limitadas |
| Monetização das aulas | Pessoas interessadas em monetizar suas aulas terão acesso a recursos de pagamento para que possam definir os valores e as formas como este será efetuado |
| Aulas públicas e privadas | O professor poderá selecionar o tipo da aula, divulgando para todos quando é pública ou obtendo acesso apenas via link para aulas privadas |
| Notificação de aulas de interesse | Os usuários receberão notificações sobre aulas de possível interesse dentro de uma área previamente especificada |

# 5 Recursos do Produto

| Recurso | Descrição |
|--------------------------|---------------------|
| Autenticação do usuário | O usuário pode cadastrar, logar e deslogar do sistema a qualquer momento |
| Criação de Dojos | O usuário autenticado pode criar dojos kata ou randori, criar a ementa, definir o número máximo de alunos, definir o local entre outros recursos para criar um dojo |
| Criar streams | O usuário dono do dojo pode filmar o dojo e criar streams para que usuários não presentes do dojo possa usufruir do mesmo |
| Gerar relatorios | Ao final do dojo tendo a retrospectiva, o dono do dojo poderá gerar um relatorio do dojo ministrado |
| Avaliações | O dono do dojo poderá avaliar o desempenho dos alunos para que possam ter criterios de entrar em proximos dojos, e os alunos podem avaliar o dojo, o desempenho do professor para que sirva de feedback para outros alunos usufruirem |
| Sistema de busca e informação | Usuário poderão ser informados de dojos de temas especificos ou em localizações especificas e poderá fazer buscas de determinados dojos |

# 6 Restrições

A proposta do serviço ofertado que é abrangida nesse documento, envolve a utilização de certos recursos que necessitam de um navegador. De modo que tais recursos implicam em certas limitações do produto, estas limitações seriam:

* O usuário deve dispor de um provedor de internet;
* O usuário deve dispor de um navegador;

# 7 Requisitos de Qualidade

* **Arquitetura**: O sistema deve seguir a arquitetura MVC - Model-View-Controller.

* **Sistema**: O sistema poderá ser acessado em computadores pessoais - notebook, desktop – utilizando-se de um serviço de internet. Sendo uma aplicação Web compatível com os principais sistemas operacionais (Linux, Mac, Windows), acessada através do browser ou então através do navegador de um dispositivo móvel.

* **Qualidade**: O sistema deve seguir uma folha de estilo a ponto de o código ser legivel e de fácil manutenção, tendo como base boas práticas de programação. 

* **Usabilidade**: O sistema deve ser responsivo, adaptando-se à plataforma que o usuário estiver utilizando e o design deve ser fácil de usar e aprender e seguir todos as heurísticas de usabilidade.

* **Desempenho**: Por ser um sistema web o software necessita de uma conexão estável com a internet para seu funcionamento. A velocidade da internet tem impacto direto no desempenho da aplicação, sendo necessário uma velocidade suficiente para processar as informações e executar as funcionalidades do sistema.

* **Suportabilidade**: O sistema será disponibilizado em formato de site, de modo que será melhor acessado através dos navegadores Google Chrome e/ou Firefox. Devido as características flexíveis apresentadas pela aplicação, o sistema será acessível também via browser no celular.

* **Confiabilidade**: O sistema deve se comprometer em apresentar informações confiáveis para o usuário do sistema, entretanto dependerá diretamente dos demais usuários, uma vez que o conteúdo apresentado será de autoria destes e o sistema deve apresentar uma boa percentagem de cobertura de testes.

* **Padrões de projeto**: O sistema deve apresentar soluções envolvendo melhores práticas utilizando padrões de projeto, tendo um sistema flexivel a mudanças e a evolução do mesmo

