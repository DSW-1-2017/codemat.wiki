# Plano de gerenciamento de projeto

## Histórico de versão

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|28/03/2017|0.1.0|Começando plano de projeto|Victor Arnaud|
|28/03/2017|1.0.0|Finalizando plano de projeto|Victor Arnaud|

***

## Sumário

1. <a href="#objetivo">Objetivo.</a>
1. <a href="#ferramentas">Ferramentas.</a>
1. <a href="#controle">Controle de mudanças.</a>

***

<a name="objetivo"></a>
## 1. Objetivo

O Plano de Gerenciamento de Projeto visa integrar as partes do projeto e estabelecer como será garantido essa integração visando o sucesso do projeto.

Para isso, serão especificadas as ferramentas que serão utilizadas para a realização da integração do projeto e quais políticas de controle de mudança serão aplicadas.

<a name="ferramentas"></a>
## 2. Ferramentas

Para uma melhor integração tanto do projeto quanto da equipe e uma comunicação efetiva entre os membros da equipe serão utilizadas as ferramentas descritas abaixo:

|Ferramenta|Propósito|
|:--------:|:--------|
|GitHub|Integrar os pequenos incrementos de software realizados individualmente, por cada integrante da equipe de desenvolvimento e permitir o acompanhamento do progresso de desenvolvimento do produto final.|
|Google Drive|Permitir o acompanhamento da produção dos artefatos em tempo real, possibilitando correções antes do documento ser publicado|
|Zenhub|Permitir o gerenciamento constante das tarefas que serão realizadas durante o projeto.|
|Discord e Telegram|Permite a comunicação entre os membros da equipe|

<a name="controle"></a>
## 3. Controle de Mudanças

O controle de mudanças será feito de forma integrada, permitindo o questionamento e acompanhamento do projeto. Para garantir isso, todas as mudanças devem ser comunicadas e rastreadas através das ferramentas descritas.

### 3.1 Tomada de decisões do projeto

As decisões de projeto devem ser tomadas por toda a equipe.

### 3.2 Histórico de alterações

Todos os artefatos devem possuir controle de versão que permita identificar quais alterações ocorreram no artefato, quem foi o autor da alteração, e qual foi a data da alteração. Também deve ser possível desfazer as alterações caso seja identificado qualquer problema.

Para garantir esse compromisso, todas as ferramentas utilizadas dão suporte ao controle de versão.

### 3.3 Política de versionamento dos artefatos

Todos os artefatos devem informar sua versão atual no seguinte formato: **X.Y.Z**, descrito abaixo:

* **X**: apenas incrementa quando há mudanças estruturais ou conceituais relevantes para o entendimento do documento.

  * **X < 1**: a versão do documento não é publicável. Faltam partes obrigatórias no documento.

  * **X >= 1**: a versão do documento é publicável.

* **Y**: apenas incrementa quando é realizada a alteração ou adição de alguma informação no documento.

* **Z**: apenas incrementa quando são realizadas correções de grafia ou alterações que não alterem semanticamente o documento.