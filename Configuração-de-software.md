# Plano de gerenciamento de configuração de software

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|28/03/2017|0.1.0|Iniciando documento|Victor Arnaud|
|28/03/2017|1.0.0|Finalizando documento|Victor Arnaud|

***

## Sumário

1. <a href="#objetivos">Objetivos.</a>
1. <a href="#pratica">Práticas de Gerência de Configuração Adotadas.</a>
1. <a href="#ferramentas">Ferramentas Utilizadas.</a>
1. <a href="#branchs">Política de branchs.</a>

***

<a name="objetivos"></a>
## 1. Objetivos

Neste documento serão abordados os tópicos relacionados à gerência e configuração da aplicação a ser implementada. Além da política de branches a ser utilizada, serão explanados abaixo informações sobre as ferramentas a serem utilizadas tanto para o versionamento do código quanto para a integração contínua do projeto.

<a name="pratica"></a>
## 2. Práticas de Gerência de Configuração Adotadas

A principal prática de gerenciamento e configuração de software que será utilizada no decorrer do projeto será a integração contínua. A integração contínua é uma prática que tem como objetivo integrar versões implementadas do software de maneira frequente. Este processo de integração consiste de uma verificação automatizada das funcionalidades implementadas (utilizando os testes realizados para fazer esta verificação).

Ocorrendo essa integração frequente, é possível visualizar problemas na integração das funcionalidades do software de forma mais rápida, sendo possível consertar esses erros o mais cedo possível.

<a name="ferramentas"></a>
## 3. Ferramentas Utilizadas

|Ferramenta|Descrição|
|:--------:|:--------|
|Git|Ferramenta utilizada para o controle e versionamento do código|
|GitHub|Plataforma onde será hospedado o repositório do código da aplicação|
|Travis CI|Ferramenta responsável por realizar a integração contínua das funcionalidades realizadas|

<a name="branchs"></a>
## 4. Política de branchs

![Política de branchs](https://cloud.githubusercontent.com/assets/14116020/21487025/bcc38f2c-cba6-11e6-9447-f392a31a2b2d.png)

A política de branches que será utilizada no decorrer do projeto seguirá o modelo descrito na imagem acima: para cada funcionalidade a ser implementada será criada uma branch a partir da branch devel, que estará em constante atualização com a branch master.

Assim que cada funcionalidade for completada, será aberto um pull request (feito pela equipe de desenvolvimento) da branch correspondente à funcionalidade para a branch devel, para que esta seja aprovada.

O servidor de integração contínua estará funcionando em cima da branch master e devel. Ao fim de cada release, será realizado um merge da branch devel para a branch master e então será realizado o processo de integração contínua do projeto. Tanto a branch master como a devel estarão em constante atualização, para que as próximas funcionalidades a serem implementadas tenham sempre o projeto mais atualizado possível.

### 4.1 Estilo
As branchs deverão ser nomeadas de acordo com a issue e sua descrição, seguindo o formato: `issue_<numero-da-issue>_nome_descritivo`. Exemplo: `issue_02_notificação`.

### 4.2 Estilo dos commits
Os commits deverão ser feitos em inglês, referenciando a issue de trabalho e o par da dupla responsável.  
Exemplo: 
```
Crating a simple user CRUD.

Issue #03
    
Signed-off-by: Luan Guimarães <livreluan@gmail.com>
Signed-off-by: João José <joaojose@gmail.com>
```