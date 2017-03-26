# Metodologia

## Histórico de versões
|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|20/12/2016|0.1.0|Iniciando o documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|20/12/2016|1.0.0|Finalizando o documento|[Victor Arnaud](https://github.com/VictorArnaud)|

***

## Sumário

1. <a href="#metodologia">Metodologia utilizada.</a>
1. <a href="#duracao">Duração da sprint.</a>
1. <a href="#gerencia">Gerenciamento da sprint.</a>
1. <a href="#eventos">Eventos.</a>
1. <a href="#papeis">Papeis.</a>
1. <a href="#pareamento">Pareamento.</a>
1. <a href="#ciclo">Ciclo de vida ágil.</a>
1. <a href="#monitorando">Monitorando o progresso a caminho do objetivo.</a>
1. <a href="#testes">Cobertura de código.</a>

***

<a name="metodologia"></a>
## 1. Metodologia utilizada

Para constante melhoria do projeto, a execução pro projeto foi feito seguindo o [[processo]] SAFe adaptado para aumentar a produtividade e eficiência do mesmo.

Seguimos o SCRUM e XP para o desenvolvimento e gerenciamento do projeto.

<a name="duracao"></a>
## 2. Duração da sprint

A duração da sprint será de 2 semanas

<a name="gerencia"></a>
## 3. Gerenciamento da sprint

O gerenciamento da sprint será feito por quadros kanban, na qual teremos 4 quadros principais, os kanbans se encontra no link Project (kanban de documentação) e Boards (kanban de desenvolvimento) do github:

* **Product Backlog**: São todas as funcionalidades que serão implementadas no projeto
* **Sprint Backlog**: São as funcionalidades que serão implementadas na sprint
* **Revisão**: Funcionalidades que precisam ser testadas e revisadas
* **Feito**: Funcionalidades concluidas

Observação: O quadro é gerado pela ferramenta Zenhub. Para poder visualizar o quadro é necessário instalar a extensão do Zenhub no navegador (esta extensão está disponível para os navegadores Google Chrome e Mozilla Firefox). Para instalar a extensão, deve-se seguir as seguintes etapas:

* Entre em [zenhub.com](https://zenhub.com/)
* Clique em Add Zenhub to Github
* Após isso, vá à página inicial do repositório e será possível visualizar tanto as abas Boards quanto Burndown, onde será possível ver, respectivamente, o quadro Kanban e o burndown relativo a cada sprint

<a name="eventos"></a>
## 4. Eventos

Os eventos disponibizados pelos SCRUM e XP que foi utilizado no projeto:

* **Planejamento da sprint**: Acontece a cada 2 semanas no inicio de cada sprint
* **Retrospective e Revisão**: Acontece no final de cada sprint

<a name="papeis"></a>
## 5. Papeis

* **Scrum master**: Responsavel por garantir que os valores scrum sejam aderidos e práticados, as práticas e regras.
* **Product Owner**: Unica pessoa responsável pelo gerenciamento do Product Backlog e por garantir o valor do trabalho realizado, é o cliente que faz parte do time.
* **Time**: Transforma o Product Backlog em incrementos de funcionalidades potencialmente entregáveis em cada Sprint

<a name="pareamento"></a>
## 6. Pareamento

Como a equipe é composta por uma única pessoa para o desenvolvimento não houve necessidade de fazer pareamento.

<a name="ciclo"></a>
## 7. Ciclo de vida ágil

* O modo manutenção é presente desde o início da implementação
* Trabalhar de maneira próxima e contínua com os stakeholders para desenvolver requisitos e testes
* O BDD(Behavior Driven Development) faz questionamento sobre o comportamento de uma aplicação antes e
durante o desenvolvimento
* Os requisitos são continuamente aprimorados para assegurar que o software desenvolvido esteja de acordo com a vontade dos interessados
* A vantagens das histórias de usuários e do BDD é criar uma linguagem comum compartilhada entre todos os stakeholders
* História de usuários deve ser testadas, ser pequenas o suficiente para que possam ser implementadas em uma iteração e deve possuir valor de negócio

<a name="monitorando"></a>
## 8. Monitorando o progresso a caminho do objetivo

* **Ponto**: Classificação de cada história de usuário, de acordo com sua complexidade de implementação
* **Velocity**: A média de pontos por iteração que um grupo completa
* **Backlog**: É o nome da coleção de histórias que ainda não foram completadas nessa iteração
* **Burndown**: Mede o progresso da sprint e dá indicativos do processo de trabalho da equipe

<a name="testes"></a>
## 9. Cobertura de código

* Encontrar áreas do código que não tenham sido exercitada pelos testes e realiza-los
* A análise da cobertura do código é uma técninca de teste estrutural
* Teste funcional examina o que o programa realiza, sem se preocupar como funciona internamente.

Para mais informações acesse o plano de gerenciamento de [[qualidade]] e [[configuração de software]]