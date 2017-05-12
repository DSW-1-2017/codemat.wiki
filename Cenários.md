Data|Versão|Responsável|Descrição
----|------|----------|---------
10/05|1.0.0|Victor Arnaud|Cenários.

Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas, assim como elicitar a parte comportamental do software, sua dinâmica e/ou seu fluxo.

### Cenário 01

|||
|-----|-----|
|**Título**|Authenticação|
|**Objetivo**|Descrever como funciona o sistema de autenticação|
|**Contexto**|Software|
|**Atores**|Usuário|
|**Recursos**|Software|
|**Episódios**|O usuário baixa o software, cadastra sua conta e insere o login e senha cadastrados para ter acesso ao sistema|

### Cenário 02

|||
|-----|-----|
|**Título**|Criar dojo|
|**Objetivo**|Descrever como o usuário cria um dojo|
|**Contexto**|Software|
|**Atores**|Usuário Mediador|
|**Recursos**|Software, Ementa, local|
|**Episódios**|O usuário ao criar o dojo deve definir a ementa do dojo, definir o número máximo de pessoas que podem estar no dojo, definir a localização, se o dojo será privado ou publico, se será pago ou gratuito, além de difinir a modalidade do dojo, podendo ser kata ou randori, para que ao criar o usuário espectador possa filtrar esses dados e não ter surpresas.|

### Cenário 03

|||
|-----|-----|
|**Título**|Procurar dojo|
|**Objetivo**|Descrever como o usuário procura um dojo|
|**Contexto**|Software|
|**Atores**|Usuário Espectador, Viewer|
|**Recursos**|Software|
|**Episódios**|O usuário ao logar no sistema pode ter declarado interesse em algum tema ou localização, com isso o sistema informa ao usuário as aulas de um tema especifico e sua respectiva localização, ou o usuário pode pesquisar aulas de um determinado tema|

### Cenário 04

|||
|-----|-----|
|**Título**|Participar do dojo|
|**Objetivo**|Descrever como o usuário participa do dojo|
|**Contexto**|Dojo|
|**Atores**|Usuário Espectador, Viewer, Mediador|
|**Recursos**|local, dojo, computadores|
|**Episódios**|O usuário ao achar o dojo de interesse e sua localização, ele irá de encontro a esse dojo, no dojo é realizado sessões de coding, utilizando TDD e par programing, e retrospectiva, todo o dojo é realizando em passos de bebê para que todos entendam, no final também há uma sessão para sanar duvidas antes da retrospectiva|

### Cenário 05

|||
|-----|-----|
|**Título**|Dojo kata|
|**Objetivo**|Descrever como funciona o dojo kata|
|**Contexto**|Dojo|
|**Atores**|Usuário Espectador, Mediador|
|**Recursos**|local, dojo, computadores|
|**Episódios**|O mediador exerce o papel de apresentador, na qual ele em passos de bebê para que todos entendam, explica uma solução pré pronta para que os participantes possam acompanhar e aprender, a solução dever ser didatica e os espectadores devem conseguir realizar os mesmos passos até o final do dojo|

### Cenário 06

|||
|-----|-----|
|**Título**|Dojo Randori|
|**Objetivo**|Descrever como funciona o dojo randori|
|**Contexto**|Dojo|
|**Atores**|Usuário Espectador, Mediador|
|**Recursos**|local, dojo, computadores|
|**Episódios**|A partir de um problema dado os espectadores utilizam de TDD e pair programming para resolver o problema, na qual todos exercem o papel de piloto codificando a solução durante um intervalo de tempo e co-piloto que auxilia o piloto na resolução do problema, de tempo em tempo até o final do dojo vai alternando os papeis de piloto e co-piloto entre os espectadores do dojo|

### Cenário 07

|||
|-----|-----|
|**Título**|Avaliação|
|**Objetivo**|Descrever como funciona o sistema de avaliação|
|**Contexto**|Dojo, Software|
|**Atores**|Usuário Espectador, Viewer, Mediador|
|**Recursos**|Software|
|**Episódios**|O usuário espectador ou viewer ao terminar o dojo pode avaliar o dojo, sua localização e o professor, já o mediador pode avaliar o desempenho dos alunos no dojo|

### Cenário 08

|||
|-----|-----|
|**Título**|Relatorio|
|**Objetivo**|Descrever como funciona a parte de relatorios|
|**Contexto**|Dojo, Software|
|**Atores**|Usuário Mediador|
|**Recursos**|Software|
|**Episódios**|O mediador ao final do dojo pode gerar um relatorio sobre o dojo para que sirva de base para futuros dojos|

### Cenário 09

|||
|-----|-----|
|**Título**|Stream|
|**Objetivo**|Descrever como criar e acessar streams|
|**Contexto**|Software|
|**Atores**|Usuário Mediador, Viewer|
|**Recursos**|Software|
|**Episódios**|O mediador pode filmar o dojo para gerar as streams ao final dele para que usuários que não estavam presentes e tenham interesse no tema, Viewer, possam usufruir da vídeo aula acessando ela através do software|