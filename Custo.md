## Plano de Gerenciamento de Custo
***

## Histórico de versão

Data|Versão|Responsável|Descrição
----|------|----------|---------
03/04 | 1.0 | Leonardo e Alexandre | Criação da estrutura inicial do documento, métricas e indices de desempenho
06/04 | 2.0 | Henrique | Melhorias e estimativas inicias completas 
08/04 | 2.1 | Henrique | Correções e revisão
10/04 | 2.2 | Leonardo e Miguel | Ajustes gerais, acompanhamento dos custos e valor agregado


## Sumário


1. [Introdução](#1-introdução)

2. [Definições de Custos](#2-definições-de-custos)

3. [Sprints](#3-sprints)

4. [Métricas](#4-metricas)

     4.1 [Valor Planejado (PV)](#41-valor-planejado)

     4.2 [Custo Real (AC)](#42-custo-real)

     4.3 [Valor Agregado (EV)](#43-custo-agregado)

     4.4 [Variação de Custo (CV)](#44-variacao-custo)

     4.5 [Variação do Prazo (SV)](#45-variacao-prazo)

5. [Índices de Desempenho](#5-desempenho)

     5.1 [Índice de Desempenho de Custo (CPI)](#51-variacao-custo)

     5.2 [Índice de Desempenho de Prazo (SPI)](#52-variacao-prazo)

6. [Custos](#6-custos)

     6.1 [Estimativa Inicial de Custos](#61-estimativa-inicial-custos)

     6.2 [Acompanhamento dos Custos](#62-acompanhamento-custos)

***

### 1. Introdução



### 2. Definições de Custos

Os custos no projeto englobam apenas os gastos com a equipe de desenvolvimento e _Scrum Master_, tendo em vista que locações, acesso a Internet e similares, são fornecidos pela Universidade.

Conforme o relatório de gestão da UnB [1], de 2016, o custo médio, por hora, de um aluno de Engenharia de Software é de R$26,04.

O tempo estimado de trabalho para cada componente da equipe de desenvolvimento é de 7 horas semanais, sendo uma hora por dia da semana e duas aos sábados. E para o _Scrum Master_ a estimativa é de 5 horas semanais, sendo elas distribuídas ao longo da semana.

### 3. Sprints

Levando em conta o custo de cada componente da equipe de desenvolvimento, foi definido que cada _sprint_ possuirá valor fixo, tendo o seu custo definido pelo custo da equipe (contendo 8 integrantes) e do _Scrum Master_. 

Assim, o custo está sendo definido como: 

	Equipe de desenvolvimento: 7 (horas) * 26,04 (custo por hora) * 8 (Equipe de Desenvolvimento)

	Scrum Master: 5 (horas) * 26,04 (custo por hora) * 1 (Scrum Master)

Totalizando R$1588,44 por cada _sprint_ semanal.

### 4. Métricas

#### 4.1 Valor Planejado (PV)

O valor planejado é uma estimativa de quanto será gasto em determinado intervalo de tempo do projeto. O valor Planejado relacionado aos gastos com Recursos Humanos, por exemplo, está associado diretamente ao tempo planejado para a execução de cada uma das tarefas multiplicado pelo custo do trabalho-hora dos integrantes do grupo.

#### 4.2 Custo Real (AC)

O Custo Real (Actual Cost ou AC) está relacionado aos gastos envolvidos efetivamente no projeto. No caso da análise de custos relacionados aos recursos humanos, ele é igual ao tempo gasto pelos integrantes multiplicado pelo preço da hora de cada um.


#### 4.3 Valor Agregado (EV)

O valor agregado (Earned Value ou EV), representa o valor do trabalho desenvolvido, ou seja, o quanto o que foi feito agrega de valor para a entrega. Ao analisar os custos de recursos humanos, podemos calcular esse custo como uma multiplicação das horas planejadas pela porcentagem (representada de 0 a 1) de conclusão de cada atividade.

#### 4.4 Variação de Custo (CV)

A Variação do Custo (Cost Variance ou CV) representa a variação entre o valor agregado e o custo real. Dessa forma, é definido como a diferença entre o Valor Agregado (EV) e o Custo Real (AC).

	CV = EV - AC


#### 4.5 Variação do Prazo (SV)

A Variação do Prazo representa a variação entre o valor agregado e o valor planejado, ou seja, entre o que foi planejado e o que foi realmente executado. Dessa forma, é definido como a diferença entre o Valor Agregado (EV) e o Valor Planejado (PV).

	SV = EV - PV

### 5. Índices de Desempenho
#### 5.1 Índice de Desempenho de Custo (CPI)
O Índice de Desempenho de Custo representa o quanto de retorno estamos atingindo para cada unidade de dinheiro investida no projeto. Um valor maior que 1 é favorável.
O Índice de Desempenho de Custo (Cost Performance Index ou CPI) é calculado pela razão entre o Valor Agregado (EV) e o Custo Real (AC).

	CPI = EV / AC

#### 5.2 Índice de Desempenho de Prazo (SPI)
O Índice de Desempenho de Prazo representa quantos porcento (%) progredimos com relação ao planejado. Um valor maior que 1 é favorável.
O Índice de Desempenho de Prazo (Schedule Performance Index ou SPI) é calculado pela razão entre o Valor Agregado (EV) e o Custo Planejado (AC).

	CPI = EV / PV

### 6. Custos

#### 6.1 Estimativa Inicial de Custos

- A data de início do projeto foi definido como sendo no dia 20 de Março de 2017, e a data final no dia 19 de Junho de 2017, completando 13 semanas de projeto
- Como citado na [seção 3.0](#3-sprints), o custo por hora de um membro de engenharia de software é de 26,04
- O custo médio de um equipamento necessário para uma boa realização do trabalho foi estimado como sendo R$ 1.800,00
- Para calcular o Plano Internet de Banda Larga, foi levado em consideração um levantamento de algumas opções de 10 MB

| Recursos | Preço Unitário | Quantidade | Preço total |
| ----- | ----- | ------ | ---------- |
| Dev | R$ 182,28 | 7 devs durante 13 semanas | R$ 16.587,48 |
| Scrum Master | R$ 130,2 | 13 semanas | R$ 1.692,60 |
| Equipamentos| R$ 1.800,00 | 8 | R$ 14.400,00 |
| Plano de Internet Banda Larga	| R$ 54,99 | 1 por 3 meses | R$ 164,97 |
| **Custo total estimado** | - | - | R$ 32.782,05 |

#### 6.2 Acompanhamento dos Custos


| Sprint | Sprints Planejadas (PS) | Duração da Sprint (L) em semanas | Pontos Planejados Release (PRP) | Pontos Planejados (PP) | Porcentagem Planejada Concluída (PPC) | Valor Planejado Release (BAC) | Valor Planejado (PV) | Custo Real (AC) |
| ----- | ----- | ------ | ------ | ----- | ----- | ----- | ------ | ------ | 
| 0 | 7 | 2 | 154 | 99 | | R$ 32.782,05 | R$ 3176,88 | R$ 3176,88 | |
| 1 | 7 | 2 | 154 | 55 | | R$ 32.782,05 | R$ 3176,88 | R$ 3176,88 | |
| 2 | 7 | 2 | 154 | | | R$ 32.782,05 | R$ 3176,88 | R$ 3176,88 | |
| 3 | 7 | 2 | 154 | | | R$ 32.782,05 | R$ 3176,88 | R$ 3176,88 | |
| 4 | 7 | 2 | 154 | | | R$ 32.782,05 | R$ 3176,88 | R$ 3176,88 | |
| 5 | 7 | 2 | 154 | | | R$ 32.782,05 | R$ 3176,88 | R$ 3176,88 | |
| 6 | 7 | 1 | 154 | | | R$ 32.782,05 | R$ 1588,44 | R$ 1588,44 | |

#### 6.3 Valor Agregado

| Sprint | Sprints Planejadas (PS) | Duração da Sprint (L) em semanas | Pontos Planejados Release (PRP) | Pontos Planejados (PP) | Porcentagem Planejada Concluída (PPC) | Valor Planejado Release (BAC) | Valor Planejado (PV) | Custo Real (AC) |
| ----- | ----- | ------ | ------ | ----- | ----- | ----- | ------ | ------ | 
| 0 | 7 | | 154 | | | | | | |
| 1 | 7 | | 154 | | | | | | |
| 2 | 7 | | 154 | | | | | | |
| 3 | 7 | | 154 | | | | | | |
| 4 | 7 | | 154 | | | | | | |
| 5 | 7 | | 154 | | | | | | |
| 6 | 7 | | 154 | | | | | | |


Referências

[1] http://www.dpo.unb.br/index.php?option=com_phocadownload&view=category&download=558:relatorio-2016&id=1:relatorio-de-gestao&Itemid=675