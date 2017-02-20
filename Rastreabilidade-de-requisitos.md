# Rastreabilidade de requisitos

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|27/12/2016|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|27/12/2016|1.0.0|Finalizando documento|[Victor Arnaud](https://github.com/VictorArnaud)|

***

## Sumário

1. <a href="#introducao">Introdução.</a>
1. <a href="#portifolio">Nível de portifolio.</a>
1. <a href="#programa">Nível de programa.</a>
1. <a href="#time">Nível de time</a>

***

<a name="introducao" />
## 1. Introdução

Neste documento serão apresentados os requisitos elicitados, desde os épicos, localizados no mais alto nível do SAFe até as histórias de usuário no nível Team, o nível mais abaixo no SAFe.

[[Processo]]

<a name="portifolio" />
## 2. Nível de Portifolio

O Portfolio é o mais alto nível nível no SAFe, nesta etapa do trabalho o nível de portfólio é evidenciado pelas seguintes atividades:

* Aprender o contexto da empresa
* Identificar o problema
* Definir tema de investimento
* Definir épicos
* Validar épicos
* Priorizar épicos
* Gerenciar épicos

### 2.1 Técnicas de elicitação

Para realizar as atividades de aprendizado do contexto da empresa, definição dos temas estratégicos, épicos e enablers, decidimos utilizar a técnica Entrevista, devido ao fato dela não ser muito complexa de se realizar e ser muito boa para dar início as primeiras conversas com o cliente. A entrevista foi realizada com ambos os stakeholder, que são os Product Owner do projeto.

**2.1.1 Entrevista**

Entrevista foi realizada tanto através de perguntas pré-elaboradas para as reuniões quanto perguntas espontâneas que apareceram durante as reuniões. As perguntas que elaboramos previamente foram: 

* Quais os problemas que vocês enfrentaram? 
* Qual desses problemas vocês querem que nós resolvamos através de um software 
* Em qual área? Quais as funções que vocês queiram que tenham no software?
* Quais as restrições que vocês conseguem enxergar para que o software de vocês tenham?.

### 2.2 Requisitos elicitados

Dado que um dos principais problemas dos stakeholdes é a falta de uma plataforma de fácil acesso e aprendizado para divulgação de seu trabalho, isso se tornou um tema de investimento.

**2.2.1 Tema de investimento**: Plataforma de fácil acesso, aprendizado e agradavel para divulgação de projetos, trabalhos e competências.

**2.2.2 Épicos**:

|ID|Épico|
|:---:|:--------|
|EP01|Aplicação de autenticação|
|EP02|Aplicação Curriculum|
|EP03|Aplicação de upload de arquivo|
|EP04|Aplicação de Blog|

<a name="programa" />
## 3. Nível de Programa

O Program é o nível intermediário no SAFe, nesta etapa do trabalho o nível de programa é evidenciado pelas seguintes atividades:

* Definir features e enables
* Validar features e enables
* Definir visão
* Priorizar features e enables
* Definir roadmap
* Planejar incremento do produto
* Gerenciar features

### 3.1 Técnicas de elicitação

Na atividade de definir features e enablers, utilizamos a técnica de elicitação conhecida como brainstorm. É uma técnica que quando bem executada, consegue produzir bastante ideias criativas.

**3.1.1 Brainstorm**

A sessão que durou cerca de 20 minutos teve como participação de toda a equipe. Todas as features que definimos foram resultado dessa sessão.

### 3.2 Requisitos elicitados

|Prioridades|Descrição|
|:---------:|:--------|
|Alta|Características indispensáveis para o funcionamento do sistema|
|Intermediária|Características importantes para o sistema, mas caso não sejam implementados não resultará em um mal funcionamento do sistema|
|Útil|Características que não são usados com tanta frequência e não são tão significativos na satisfação que o usuário tem sobre o sistema|

|Épico|Feature|Requisito|Prioridade|
|:---:|:-----:|:--------|:---------|
|EP01|FE01|O sistema deve permitir que usuário efetue cadastro, login e logout.|Alta|
|EP01|FE02|O sistema deve permitir que usuário crie, edite e exclua suas informações pessoais|Alta|
|EP02|FE03|O sistema deve permitir que usuário crie, edite e exclua seus idiomas|Alta|
|EP02|FE04|O sistema deve permitir que usuário crie, edite e exclua suas habilidade e competências|Alta|
|EP02|FE05|O sistema deve permitir que usuário crie, edite e exclua seus projetos|Alta|
|EP02|FE06|O sistema deve permitir que usuário crie, edite e exclua suas experiências|Alta|
|EP02|FE07|O sistema deve permitir que usuário crie, edite e exclua seus certificados|Alta|
|EP02|FE08|O sistema deve permitir que usuário crie, edite e exclua seus sites/links|Alta|
|EP02|FE09|O sistema deve permitir que usuário crie, edite e exclua suas informações de contatos|Alta|
|EP03|FE10|O sistema deve permitir que usuário anexe arquivos para projetos, experiências e certificados|Alta|
|EP02|FE11|O sistema deve permitir que usuário gere um curriculo em pdf com todas as suas informações|Intermediária|
|EP02|RF12|O sistema deve permitir que usuário possa entrar em contato com o dono do perfil visitado|Intermediária|
|EP02|RF13|O sistema deve permitir que usuário possam ver as informações do perfil sem ta logado|Alta|

### 3.3 Enables

* **Arquitetura**: O sistema deve seguir a arquitetura MVC - Model-View-Controller.

* **Sistema**: O sistema poderá ser acessado em computadores pessoais - notebook, desktop – utilizando-se de um serviço de internet. Sendo uma aplicação Web compatível com os principais sistemas operacionais (Linux, Mac, Windows), acessada através do browser ou então através do navegador de um dispositivo móvel, sua ferramenta de desenvolvimento será o Python (versão 3.4.3) e o framework Django (versão 1.10).

* **Usabilidade**: O sistema deve ser responsivo, adaptando-se à plataforma que o usuário estiver utilizando e o design deve ser fácil de usar e aprender e seguir todos as heurísticas de usabilidade.

* **Desempenho**:  Por ser um sistema web o software necessita de uma conexão estável com a internet para seu funcionamento. A velocidade da internet tem impacto direto no desempenho da aplicação, sendo necessário uma velocidade suficiente para processar as informações e executar as funcionalidades do sistema.

* **Suportabilidade**: O sistema será disponibilizado em formato de site, de modo que será melhor acessado através dos navegadores Google Chrome e/ou Firefox. Devido as características flexíveis apresentadas pela aplicação, o sistema será acessível também via browser no celular.

* **Confiabilidade**: O sistema deve se comprometer em apresentar informações confiáveis para o usuário do sistema, entretanto dependerá diretamente dos demais usuários, uma vez que o conteúdo apresentado será de autoria destes além de que para garantir a qualidade e que o sistema foi suficientemente testado, o sistema deve ter uma cobertura de testes, mínimo de 90%.

<a name="time" />
## 4. Nível de Time

O Team é o último nível do SAFe, nesta etapa do trabalho o nível de time é evidenciado pelas seguintes atividades:

* Definir histórias de usuários ou US
* Validar US
* Planejar sprint
* Executar sprint
* Gerenciar sprint
* Gerenciar US

### 4.1 Técnica de elecitação

Na atividade para validar as histórias levantadas, utilizamos da técnica prototipação, com o intuito de verificar se o que o Time estava imaginando, era realmente o que a empresa queria.

**4.1.1 Prototipação**

[[Prototipo de alta fidelidade]]

### 4.2 Requisitos elicitados

As histórias de usuário possuem três tipos de prioridades, são elas:

* **Essencial**: São aqueles que são indispensáveis para o sistema.

* **Importante**: São recursos necessários para o cliente mas o sistema pode funcionar sem eles.

* **Desejável**: Sem estes recursos o sistema já atende as necessidades do cliente, podem ser adicionados posteriormente.

As dificuldades segue o planningpoker, temos níveis de dificuldade entre 1, 2, 3, 5, 8, 13, 21 na qual podemos definir que nível 1 a 5 equivale a um dia de trabalho, nível 8 equivale a 3 dias de trabalho, nível 13 uma semana e nível 21 é desconhecido.


|ID |Feature|História de usuário|Prioridade|Dificuldade|
|:-:|:-----:|:------------------|:--------:|:---------:|
|US01|FE01|Eu como usuário, desejo criar minha conta para que eu possa acessar todas as funcionalidades do sistema|Essencial|5|
|US02|FE01|Eu como usuário, desejo me logar no sistema|Essencial|8|
|US03|FE01|Eu como usuário, desejo me deslogar do sistema|Essencial|8|
|US04|FE02|Eu como usuário, desejo visualizar minhas informações pessoais|Essencial|8|
|US05|FE02|Eu como usuário, desejo editar minhas informações pessoais|Essencial|3|
|US06|FE02|Eu como usuário, desejo deletar minhas informações pessoais|Essencial|3|
|US07|FE03|Eu como usuário, desejo criar novos idiomas|Essencial|5|
|US08|FE03|Eu como usuário, desejo Visualizar meus idiomas|Essencial|8|
|US09|FE03|Eu como usuário, desejo editar meus novos idiomas|Essencial|3|
|US10|FE03|Eu como usuário, desejo deletar meus novos idiomas|Essencial|3|
|US11|FE04|Eu como usuário, desejo criar minhas competências e habilidade|Essencial|5|
|US12|FE04|Eu como usuário, desejo visualizar minhas competências e habilidade|Essencial|8|
|US13|FE04|Eu como usuário, desejo editar minhas competências e habilidade|Essencial|3|
|US14|FE04|Eu como usuário, desejo deletar minhas competências e habilidade|Essencial|3|
|US15|FE05|Eu como usuário, desejo criar meus projetos|Essencial|5|
|US16|FE05|Eu como usuário, desejo visualizar meus projetos|Essencial|8|
|US17|FE05|Eu como usuário, desejo editar meus projetos|Essencial|3|
|US18|FE05|Eu como usuário, desejo deletar meus projetos|Essencial|3|
|US19|FE06|Eu como usuário, desejo criar minhas experiências|Essencial|5|
|US20|FE06|Eu como usuário, desejo visualizar minhas experiências|Essencial|8|
|US21|FE06|Eu como usuário, desejo editar minhas experiências|Essencial|3|
|US22|FE06|Eu como usuário, desejo deletar minhas experiências|Essencial|3|
|US23|FE07|Eu como usuário, desejo criar meus certificados|Essencial|5|
|US24|FE07|Eu como usuário, desejo visualizar meus certificados|Essencial|8|
|US25|FE07|Eu como usuário, desejo editar meus certificados|Essencial|3|
|US26|FE07|Eu como usuário, desejo deletar meus certificados|Essencial|3|
|US27|FE08|Eu como usuário, desejo criar meus links para sites|Essencial|5|
|US28|FE08|Eu como usuário, desejo visualizar meus links para sites|Essencial|8|
|US29|FE08|Eu como usuário, desejo editar meus links para sites |Essencial|3|
|US30|FE08|Eu como usuário, desejo deletar meus links para sites|Essencial|3|
|US31|FE09|Eu como usuário, desejo criar minhas informações de contatos|Essencial|5|
|US32|FE09|Eu como usuário, desejo visualizar minhas informações de contatos|Essencial|8|
|US33|FE09|Eu como usuário, desejo editar minhas informações de contatos|Essencial|3|
|US34|FE09|Eu como usuário, desejo deletar minhas informações de contatos|Essencial|3|
|US35|FE09|Eu como usuário, desejo criar meus emails para as informações de contatos|Essencial|3|
|US36|FE09|Eu como usuário, desejo visualizar minha lista de emails nas informações de contatos|Essencial|5|
|US37|FE09|Eu como usuário, desejo deletar meus emails das informações de contatos|Essencial|3|
|US38|FE09|Eu como usuário, desejo criar meus telefone para as informações de contatos|Essencial|3|
|US39|FE09|Eu como usuário, desejo visualizar minha lista de telefone nas informações de contatos|Essencial|5|
|US40|FE09|Eu como usuário, desejo deletar meus telefones das informações de contatos|Essencial|3|
|US41|FE02|Eu como usuário, desejo inserir novas faculdades no perfil|Essencial|5|
|US42|FE02|Eu como usuário, desejo visualizar a lista de faculdades no perfil|Essencial|5|
|US43|FE02|Eu como usuário, desejo editar uma faculdade do perfil|Essencial|3|
|US44|FE02|Eu como usuário, desejo deletar uma faculdade do perfil|Essencial|3|
|US45|FE02|Eu como usuário, desejo inserir foto de perfil no profile|Essencial|5|
|US46|FE02|Eu como usuário, desejo visualizar foto de perfil no profile|Essencial|5|
|US47|FE02|Eu como usuário, desejo editar foto de perfil no profile|Essencial|5|
|US48|FE02|Eu como usuário, desejo deletar foto de perfil no profile|Essencial|5|
|US49|FE02|Eu como usuário, desejo inserir galeria de imagens de fundo no profile|Essencial|8|
|US50|FE02|Eu como usuário, desejo visualizar galeria de imagens de fundo no profile|Essencial|8|
|US51|FE02|Eu como usuário, desejo editar galeria de imagens de fundo no profile|Essencial|8|
|US52|FE02|Eu como usuário, desejo deletar galeria de imagens de fundo no profile|Essencial|8|
|US53|FE05 e FE06|Eu como usuário, desejo inserir documentos nos projetos, e experiencias|Essencial|8|
|US54|FE05 e FE06|Eu como usuário, desejo visualizar lista de documentos nos projetos e experiencias|Essencial|8|
|US55|FE05 e FE06|Eu como usuário, desejo editar documentos nos projetos e experiencias|Essencial|8|
|US56|FE05 e FE06|Eu como usuário, desejo deletar documentos nos projetos e experiencias|Essencial|8|
|US57|FE07|Eu como usuário, desejo inserir imagem do certificado|Essencial|8|
|US58|FE07|Eu como usuário, desejo visualizar imagem do certificado|Essencial|8|
|US59|FE07|Eu como usuário, desejo editar imagem do certificado|Essencial|8|
|US60|FE07|Eu como usuário, desejo deletar imagem do certificado|Essencial|8|
|US60|FE02|Eu como usuário, criar uma página principal com um layout perfeito|Essencial|13|