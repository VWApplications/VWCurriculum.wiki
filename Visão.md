# Documento de visão

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|20/12/2016|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|23/12/2016|1.0.0|Finalizando documento|[Victor Arnaud](https://github.com/VictorArnaud)|

***

## Sumário

1. <a href="#introducao">Introdução</a>
1. <a href="#posicionamento">Posicionamento</a>
1. <a href="#stakeholdes">Descrição dos Envolvidos e dos Usuários</a>
1. <a href="#produto">Visão Geral do Produto</a>
1. <a href="#restricoes">Restrições</a>
1. <a href="#arquitetura">Arquitetura</a>

***

<a name="introducao"></a>
## 1. Introdução

Este documento tem como objetivo definir o que é a plataforma VWCurriculum, bem como suas aplicações, funcionalidade e sua arquitetura. Para isso, será feito um detalhamento do projeto, citando as inovações que a plataforma oferece.

Dessa maneira, visa-se que o leitor, seja ele usuário do sistema ou um investidor, consiga entender a proposta da plataforma, além das funcionalidades oferecidas.

[[Project Canvas]]

### 1.1 Finalidade

O projeto VWCurriculum serve para que as empresas possam utilizar desse sistema para auxiliar na contratação de novos funcionarios e para os profissionais divulgarem seu trabalho.

### 1.2 Escopo

O objetivo inicial do projeto consiste em estimular cada vez mais a interação entre as pessoas e as empresas por meio de uma plataforma interativa que permite que as empresas possam de maneira rapida e eficiênte obter informações relevantes sobre seus candidatos e as pessoas podem mostrar melhor seu trabalho e suas competências.

O sistema terá um design atrativo e mostrara informações como competências, experiências, projetos, informações pessoais, contato e certificados. O projeto visa também um blog na qual o usuário pode inserir resumos, artigos entre outros documentos para melhor divulgação.

### 1.3 Visão Geral

O documento está organizado de maneira que o leitor consiga extrair o máximo de informações possiveis, de forma coesa. Para isso, primeiramente são mostradas as necessidades e motivações que levaram à criação do software. Após isso, são detalhados os aspectos referentes aos envolvidos no projeto, definindo a equipe de desenvolvimento e a de gestão, além de apresentar como o software afetará os usuários. Concluindo, são apresentados os recursos e as funcionalidades que o software possuirá além de sua arquitetura, assim como os requisitos necessários para a documentação de tal software.

### 1.4 Definições, Acrônimos e Abreviações

* MVC: Model-View-Controller (Modelo-Visão-Controladora, em inglês)

* MTV: Model-Template-View (Modelo-Template-Visão, em inglês)

<a name="posicionamento"></a>
## 2. Posicionamento

### 2.1 Oportunidade de Negócios

As empresas que ainda exige currículos impressos demonstra a falta de interesse em acompanhar a evolução tecnológica que o mundo tem presenciado. Desta forma, o VWCurriculum visa facilitar as empresas em obter informações relevantes das pessoas na qual elas tem interesse em contratar e as pessoas se beneficia em sempre ter um meio para mostrar seu trabalho.

### 2.2 Descrição do problema

![Diagrama de fishbone](https://cloud.githubusercontent.com/assets/14116020/21491975/bf368714-cbe7-11e6-951a-90f4f1d6a706.jpg)

<table>
  <tr>
    <td colspan="2"><b>Descrição do problema</b></td>
  </tr>
  <tr>
    <td>O problema seria:</td>
    <td>forma ineficiente de apresentar um curriculo e mostrar as suas competências</td>
  </tr>
  <tr>
    <td>que afeta</td>
    <td>profissionais que procuram uma maneira de divultar seu trabalho e empresas que procurar profissionais competentes</td>
  </tr>
  <tr>
    <td>cujo impacto é</td>
    <td>difícil busca por profissionais competentes por falta de informação e falta de um espaço para divulgação de seus trabalhos</td>
  </tr>
  <tr>
    <td>e uma boa solução seria</td>
    <td>de forma simples e com um design atrativo criar uma plataforma para que as empresas possa adquirir informações relevantes sobre o profissional que eles desejam de forma rápida</td>
  </tr>
</table>

### 2.3 Declaração da Posição do Produto

<table>
  <tr>
    <td colspan="2"><b>Declaração da Posição do Produto</b></td>
  </tr>
  <tr>
    <td>Para</td>
    <td>profissionais</td>
  </tr>
  <tr>
    <td>que</td>
    <td>desejam divulgar seu trabalho e competências de uma maneira rapida e eficiênte</td>
  </tr>
  <tr>
    <td>O VWCurriculum</td>
    <td>é um sistema web</td>
  </tr>
  <tr>
    <td>Que</td>
    <td>torna possível uma melhoria na interação entre empresa e profissional, disponibilizando dados de forma eficiênte</td>
  </tr>
  <tr>
    <td>Diferente de</td>
    <td>outras ferramentas como Linkedin</td>
  </tr>
  <tr>
    <td>Nosso produto</td>
    <td>Não visa ser uma rede social e sim uma forma de divulgar seu trabalho, um site pessoal com um blog para que as pessoas possa de maneira rapida divulgar suas competências, projetos, experiencias sem perder nenhuma informação e com um design atrativo e organizado e criar artigos, resumos entre outras coisas.</td>
  </tr>
</table>

<a name="stakeholdes"></a>
## 3. Descrição dos Envolvidos e dos Usuários

### 3.1 Resumo dos Envolvidos

|Nome|Descrição|Responsabilidade|Representante|
|:---|:-------|:----------------|:------------|
|Scrum master|Gerenciam o projeto e a equipe|Elaboram os planos de projeto, Monitoram o andamento do projeto, Revisam o projeto, Auxiliam a equipe de desenvolvimento a seguir a métodologia|Victor Arnaud|
|Time|Desenvolvem o sistema|Documentação e código|Victor Arnaud|
|Product owner|Requisitou o sistema|Fornece e valida os requisitos do sistema, avalia o andamento do produto a cada release e tem um acompanhamento constante do projeto.|Victor Arnaud Jean Guilherme e Kaio Cesar|

### 3.2 Resumo dos Usuários

|Nome|Descrição|
|:---|:-------|
|Profissionais|Pessoas que procuram um meio para divulgar seu trabalho|
|Empresas|Pessoas ou instituições que procuram um meio para encontrar informações sobre um determinado profissional de forma fácil e eficiênte|

### 3.3 Ambiente do Usuário

O software poderá ser utilizado por meio de navegadores como:

* Google Chrome;
* Mozila Firefox;

Pode ser usado tanto em dispositivos moveis como em desktops.

### 3.4 Perfis dos Usuários

<table>
  <tr>
    <td colspan="2"><b>Profissionais.</b></td>
  </tr>
  <tr>
    <td>Representantes:</td>
    <td>Profissionais</td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Pessoas que busca divulgar suas competências e trabalhos</td>
  </tr>
  <tr>
    <td>Responsabilidades:</td>
    <td>Divulgar suas informações, experiências, projetos, habilidades entre outras informações relevantes para um currículo</td>
  </tr>
  <tr>
    <td>Critérios de Sucesso:</td>
    <td>Permite que empresas possam acessar essas informações sem precisar de currículo impresso</td>
  </tr>
  <tr>
    <td>Envolvimento:</td>
    <td>Alto</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>Empresas.</b></td>
  </tr>
  <tr>
    <td>Representantes:</td>
    <td>Empresas</td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Pessoas ou instituições que queiram obter informações sobre determinado profissional de forma rápida e fácil</td>
  </tr>
  <tr>
    <td>Responsabilidades:</td>
    <td>Navegar no perfil do profissional em busca de informações</td>
  </tr>
  <tr>
    <td>Critérios de Sucesso:</td>
    <td>Achar todas as informações que ele procura para o cargo disponivel</td>
  </tr>
  <tr>
    <td>Envolvimento:</td>
    <td>Alto</td>
  </tr>
</table>

### 3.5 Principais necessidades dos usuários ou dos envolvidos

|Necessidade|Prioridade|Preocupações|Solução Proposta|Solução Atual|
|:----------|:--------:|:-----------|:---------------|:------------|
|Disponibilizar informação|Alta|Não perder informações, ser de fácil acesso|Design eficiênte e atrativo|Informações de difícil acesso e desorganizada|
|Curriculo online eficiênte|Alta|Ter um meio para que as empresas possam adquirir informação do profissional de maneira fácil e rápida|Design eficiênte e atrativo além de uma boa usabilidade|Curriculo em papel ou rede social de dificil aprendizado|

###  3.6 Alternativas e concorrência

* **Linkedin**: Rede social na qual você consegue disponibilizar vários tipos de informações profissionais, porém além de ser difícil de aprender a usar, o linkdin é bem desorganizado e por ser uma rede social tem excessos de informações que torna o site pouco atrativo, porém é uma excelente plataforma para disponibilizar informações, já que várias empresas já aderiram a essa plataforma, chega a ser um incomodo quando você quer mostrar seu trabalho de forma rápida e ter que ficar entrando em uma rede social para isso, as vezes na entrevista de emprego você só quer dar um clique a assim mostrar seu trabalho algo que o linkdin não disponibiliza.

<a name="produto"></a>
## 4. Visão Geral do Produto

### 4.1 Perspectiva do produto

Este sistema tem como objetivo inovar a forma como as empresas obtem informações relevantes das pessoas e serve também como uma forma rápida de divulgar o trabalho.

### 4.2. Recursos do Produto

|Recurso|Descrição|
|:-----:|:--------|
|Autenticação de usuário|O usuário pode cadastrar, logar e deslogar do sistema a qualquer momento|
|App Curriculum|O usuário pode atualizar suas informações pessoais e profissionais além de anexar documentos|
|App Blog|O usuário terá todas as funcionalidades de um blog para divulgar seu trabalho|

<a name="restricoes"></a>
## 5. Restrições

### 5.1 Restrições de implementação

A proposta do serviço ofertado que é abrangida nesse documento, envolve a utilização de certos recursos que necessitam de um navegador. De modo que tais recursos implicam em certas limitações do produto, estas limitações seriam:

* O usuário deve dispor de um provedor de internet;
* O usuário deve dispor de um navegador;

### 5.2 Restrições de confiabilidade

O sistema deve ter cobertura de testes - mínimo de 90%;

<a name="arquitetura"></a>
## 6. Arquitetura

### 6.1 Objetivos

O objetivo desse tópico é apresentar e detalhar a arquitetura que será utilizada na plataforma VWCurriculum. Dessa maneira, visa-se atingir um entendimento mútuo entre os desenvolvedores do projeto, de forma que seja entendida a estrutura utilizada para desenvolver o software, além das consequências que a escolha de tal arquitetura implica.

Este tópico visa estabelecer de forma clara as especificidades sobre as decisões arquiteturais para que as consequências diminuam os riscos e que qualquer pessoa consiga evoluir e manter o software. O desenvolvedor que ler esse documento obterá uma visão geral de como esse software está estruturado.

### 6.2 Representação Arquitetural

A arquitetura utilizada será a arquitetura do Django que tem como padrão a MVC. A camada de modelo (Model) é responsável pelas classes de domínio, pela leitura e escrita de dados e pela comunicação com o banco de dados. A camada de visão (View) é responsável pela interface com o usuário, ou seja, é ela que faz a apresentação da aplicação. E a camada de controle (Controller) é responsável por trabalhar com as requisições e fazer o controle em si da aplicação.

![MVC](https://cloud.githubusercontent.com/assets/14116020/21491988/cc68cafa-cbe7-11e6-8886-29a9b815d044.png)

O sistema será desenvolvido em Django, que possui como padrão de desenvolvimento o MTV. Este se enquadra na arquitetura MVC, de acordo com o "The Django Book". Porém, a arquitetura implementada no Django possui algumas singularidades. Abaixo está uma imagem das camadas da arquitetura utilizada no django e como elas se relacionam.

![MTV](https://cloud.githubusercontent.com/assets/14116020/21491985/cacf8b52-cbe7-11e6-9fe9-1c182cc26600.png)

Na arquitetura MVC, a camada de controle é responsável por receber e processar requisições, além de controlar que modelos e visões serão utilizadas. A visão interage com o usuário e os modelos são responsável pelas classes de domínio e faz interface com o banco de dados, alem de ler e escrever dados. Na arquitetura MTV utilizada em Django, a camada de modelos não se preocupa com o banco de dados, pois ele é trabalhado no próprio framework, a camada de visão é uma camada lógica, porém as requisições são tratadas também pelo próprio Django e a interface com o usuário é feita pela template. Assim, nota-se que existem adaptações do Django em relação a arquitetura MVC, mas a comunicação entre as camadas e as suas diversas características e funções ainda enquadram o MTV como uma arquitetura MVC.

### 6.3 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

![Pacotes](https://cloud.githubusercontent.com/assets/14116020/21506634/c9854e32-cc58-11e6-9ef1-434dc3283f58.png)

Os pacotes de design signficativos são: models, templates, views, tests, factories, features, static e locale.

* **model**: faz interface com o banco de dados, é responsável por leitura, validação e escrita de dados.
* **view**: contém a camada lógica do sistema.
* **template**: faz interface com o usuário, contém as páginas HTML.
* **tests**: contém os testes unitários feitos no sistema.
* **features**: contém os testes de aceitação feitos no sistema.
* **factories**: contém as fábricas de objetos do sistema.
* **static**: contém os arquivos estáticos do sistema, css, js e img
* **locale**: cotém a tradução do sistema

Nosso sistema foi criado em base de várias aplicações principais: 

* profiles(App de autenticação de usuários)
* curriculum(App de currículos)
* blog(App de blog)
* documents(App de upload de documentação)

### 6.4 Qualidade

A arquitetura utilizada no sistema afeta diretamente sua capacidade de manutenção, facilitando-a, já que sua implementação estará devidamente organizada. Além disso, como o MVC é um padrão de arquitetura amplamente utilizado, há efeitos práticos em sua confiabilidade.

## Referências

[The Django Book](http://djangobook.com/). Acesso em 20/12/2016.