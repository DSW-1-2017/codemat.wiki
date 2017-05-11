Data|Versão|Responsável|Descrição
----|------|----------|---------
03/04|0.1.0|Wesley Araujo|Criação da estrutura inicial do documento, com diagrama UML.
30/03|0.2.0|Victor Arnaud|Criação do diagrama i*.
05/04|0.3.0|Victor Arnaud|Criação do diagrama NFR.
05/04|0.3.1|Wesley Araujo|Modelo de Domínio refinado.
09/04|0.4.0|Victor Arnaud|Criação do diagrama de sequência.

# Diagrama UML

#### Modelo de dominio

[[images/modelo-dominio.jpg]]

#### Diagrama de classe

Em construção...

#### Restrições

* Não existe apenas uma modalidade de Dojo, mas sim duas: Randori e Kata.
  * Randori: Feito em pair programming a partir de um problema dado.
  * Kata: Existe o papel do apresentador e a solução para determinado problema para que os participantes possam         acompanhar
* Mediador será o apresentador ou o criador do Dojo.
* A sessão durante o Dojo se divide em duas: Coding, onde se executa a programação e Retrospective no qual se discute o que foi aprendido na retrospectiva.
* Piloto e copiloto, no caso de um Dojo Randori, são escolhidos entre a plateia e só existem caso seja essa a categoria do dojo. 
* Viewer é um espectador que acompanhará a stream no dia do dojo e espectador estará presencialmente.

#### Diagrama de sequência

![sequencia](https://cloud.githubusercontent.com/assets/14116020/25926938/d08cd090-35c8-11e7-8132-e3be7fe9c9bd.png)

# Framework i*: 

O framework de modelagem i* (i-estrela), originalmente proposto por Yu, trata da modelagem de contextos organizacionais tomando como base os relacionamentos de dependência entre os atores participantes.

O principal objetivo no i* é representar, através de modelos, os atores participantes e as dependências entre os mesmos, para que suas metas próprias sejam alcançadas, recursos sejam fornecidos, tarefas sejam realizadas e metas flexíveis sejam “razoavelmente satisfeitas”.

Podemos ler suas depêndencias da seguinte forma: Ator1 depende do ator2 para atingir uma meta, ou fornecer um recurso ou realizar uma tarefa, e etc...

De acordo com a legenda os atores são dividos em 3 que são os agentes, posições e papeis, no caso um agente ocupa uma posição e realiza um papel, tendo como relação de dependência as metas, tarefas, recursos e softgoals

#### Modelo SD (modelo de dependências estratégicas)

![i*](https://cloud.githubusercontent.com/assets/14116020/25597893/e105906a-2ea7-11e7-86f7-53e8d6b45b4a.png)

# Framework NFR

O NFR Framework é uma abordagem orientada a processos, onde os requisitos não-funcionais são explicitamente representados como metas a serem obtidas e como serão obtidas

![nfr](https://cloud.githubusercontent.com/assets/14116020/25785494/34d23efa-3358-11e7-813e-7975d9849d56.png)

# Referências

Istar Wiki. Disponível em:  <http://istar.rwth-aachen.de/tiki-view_articles.php> Acesso em 17 de abril de 2017.
