# MER - Modelo Entidade Relacionamento

## Histório de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|20/12/2016|0.1.0|Entidade music, curriculum e relacionamentos|[Victor Arnaud](https://github.com/VictorArnaud)|
|21/12/2016|0.2.0|DER|[Victor Arnaud](https://github.com/VictorArnaud)|
|27/12/2016|0.3.0|Atualizando as tabelas|[Victor Arnaud](https://github.com/VictorArnaud)|
|27/12/2016|1.0.0|Atualizando DER|[Victor Arnaud](https://github.com/VictorArnaud)|

***

## Sumário

1. <a href="#mer">MER - Modelo entidade relacionamento.</a>
1. <a href="#der">DER - Diagrama entidade relacionamento.</a>

***

<a name="mer" />
# MER - Modelo Entidade Relacionamento

Criar um site para que haja uma divulgação do trabalho dos usuários, garantindo a visualização de informações como informações de perfil, habilidades, projetos, experiencias, certificados e informações de contato.

O site deve conter um blog para que o usuário possa criar resumos, artigos e livros de maneira organizada, o blog vai ser dividio em 3 níveis, o nível de categoria mais abrangente, por exemplo, front-end, mobile, infraestrutura, e etc, o nível de temas que na parte de front-end temos HTML, CSS, GULP, etc, e cada tema vai ter artigos e resumos, por exemplo, HTML, Introdução, variaveis, como fazer upload de arquivos, e etc...

1. <a href="#curriculum">Entidades curriculum.</a>
1. <a href="#document">Entidades document</a>
1. <a href="#profile">Entidades profile</a>
1. <a href="#blog">Entidades blog</a>
1. <a href="#relation">Relacionamentos</a>

Todos os atributos tem como argumento o **help_text** para dar dicas do que é o atributo

<a name="curriculum" />
## 1. ENTIDADES CURRICULUM

### 1.1 LANGUAGE

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**title**|String|Obrigatorio, tamanho:100|Nome do idioma a mais que o usuário fala|
|**read**|Integer|Obrigatorio, intervalo(1-5)|Nível de leitura do idioma, contabilizado com 5 estrelas|
|**write**|Integer|Obrigatori, intervalo(1-5)|Nível de escrita do idioma, contabilizado com 5 estrelas|
|**listen**|Integer|Obrigatorio, intervalo(1-5)|Nível de compreensão do idioma, contabilizado com 5 estrelas|
|**speak**|Integer|Obrigatorio, intervalo(1-5)|Nível de conversação do idioma, contabilizado com 5 estrelas|

### 1.2 SKILL

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**title**|String|Obrigatorio, tamanho:100| Título da competência ou habilidade do usuário|
|**description**|Text|Obrigatorio, tamanho:500|Descrição da habilidade|

### 1.3 CERTIFICATE

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**Title**|String|Obrigatorio, tamanho:100|Título do certificado|
|**Issuing_institution**|String|Obrigatorio, tamanho:100|Orgão emissor do certificado|
|**license_number**|String|Opcional, tamanho:100|Número de licença do certificado|
|**certificate_url**|String|Opcional, tamanho:300|URL onde está armazenado o certificado|
|**certificate_files**|IMAGE_FILE|Obrigatorio|Documentos do tipo .pdf, .doc e etc|
|**issue_date**|Date|Opcional|mês e ano que foi emitido o certificado|
|**is_expired**|Boolean|Obrigatorio, default:False|Se o certificado tem data de expiração|
|**expired_date**|Date|Opcional|Data de expiração do certificado se ele tiver|

### 1.4 PROJECT

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**title**|String|Obrigatorio, tamanho:100|Título do projeto|
|**position**|String|Obrigatorio, tamanho:100|Cargo ocupado no projeto|
|**institution**|String|Obrigatorio, tamanho:100|Instituição que realizou ou contratou o projeto|
|**start_date**|Date|Obrigatorio|Date de inicio do projeto|
|**end_date**|Date|Opcional|Date de fim do projeto|
|**project_url**|String|Opcional, tamanho:300|URL do projeto|
|**project_files**|DOCUMENT_FILE|Obrigatorio|Documentos do tipo .pdf, .doc e etc|
|**description**|Text|Obrigatorio, tamanho:500|Descrição do projeto|
|**is_voluntary**|Boolean|Obrigatorio, default:False| Se o projeto é voluntario ou não|
|**situation**|String|Obrigatorio|Situação do projeto: concluido, desativado ou em andamento|

### 1.5 EXPERIENCE

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**title**|String|Obrigatorio, tamanho:100|Título da experiência ou trabalho|
|**location**|String|Obrigatorio, tamanho:200|Local que foi adquirido a experiencia ou trabalho|
|**start_date**|Date|DateField|Obrigatorio|Data de inicio do trabalho ou data do evento|
|**end_date**|Date|DateField|Opcional|Data de finalização do trabalho ou do evento|
|**description**|Text|Opcional, tamanho:500|Descrição do trabalho ou evento|
|**is_current_job**|Boolean|Obrigatorio, default:False|Se o trabalho é o emprego atual do usuário|
|**event_url**|String|Opcional, tamanho:300|URL do certificado do evento ou do evento em si|
|**experience_files**|DOCUMENT_FILE|Obrigatorio|Documentos dos eventos ou trabalho, como ppt ou pdf|

### 1.6 LINK

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**title**|String|Obrigatorio, tamanho:100|Título do link|
|**link**|String|Obrigatorio, tamanho:300|URL do link|
|**description**|Text|Opcional, tamanho:500|Descrição do link|

### 1.7 ADDRESS

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**country**|String|Obrigatorio, tamanho:100|País do usuário|
|**state**|String|Obrigatorio, tamanho:100|Estado do usuário|
|**city**|String|Obrigatorio, tamanho:100|Cidade do usuário|
|**complement**|Text|Opcional, tamanho:500|Bairro do usuário e complemento|

### 1.8 COLLEGE

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**title**|String|Obrigatorio, tamanho:100|Faculdade na qual o usuário está cursando ou já concluiu|
|**course**|String|Obrigatorio, tamanho:100|Curso da faculdade na qual o usuário esta ou se formou|
|**address**|ADDRESS|Obrigatorio|Endereço da faculdade|

### 1.9 EMAIL

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**email**|String|Obrigatorio, tamanho:100|Email de contato|

### 1.10 PHONE

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**phone**|String|Obrigatorio, tamanho:100|Telefone de contato|

### 1.11 CONTACT_INFO

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**address**|ADDRESS|Obrigatorio|Endereço do usuário|
|**emails**|EMAIL|Obrigatorio|Emails do usuário|
|**phones**|PHONE|Opcional|Telefones do usuário|
|**contact_name**|String|Obrigatorio, tamanho:100|Nome da pessoa que quer entrar em contato com o usuário|
|**contact_email**|String|Obrigatorio, tamanho:100|email da pessoa que quer entrar em contato com o usuário|
|**contact_message**|Text|Obrigatorio, tamanho:500|Mensagem da pessoa que quer entrar em contato com o usuário|

<a name="document" />
## 2. ENTIDADES DOCUMENT

### 2.1 DOCUMENT

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**title**|String|Obrigatorio, tamanho:100|Título do documento|
|**description**|Text|Opcional, tamanho:500|Descrição sobre o documento|

### 2.2 IMAGE_FILE

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**image_file**|File|Obrigatorio, upload_to='pictures/'|Documentos do tipo .png, .jpg, .gif e etc|

### 2.3 DOCUMENT_FILE

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**document_file**|File|Obrigatorio, upload_to='documents/'|Documentos do tipo .pdf, .doc e etc|

<a name="profile" />
## 3. ENTIDADES PROFILE

### 3.1 PROFILE

|**Atributo**|**Tipo de dado**|**Argumentos**|**Descrição**|
|:----------:|:--------------:|:------------:|:------------|
|**first_name**|String|Obrigatorio, tamanho:100|Nome e sobrenome|
|**last_name**|String|Opcional, tamanho:100|Resto do nome|
|**profile_photo**|IMAGE_FILE|Optativo|Foto de perfil do usuário|
|**background_gallery**|IMAGE_FILE|Optativo|Imagens de fundo do perfil|
|**resume**|Text|Opcional, tamanho:500|Resumo sobre quem é o usuário|
|**gender**|String|Obrigatorio, default:Masculino|Gênero da pessoa, sendo como opções masculino e feminino|
|**date_of_birth**|Date|Obrigatorio|Data de nascimento da pessoa|
|**current_job**|String|Opcional, tamanho:100|Emprego atual na qual o usuário se encontra|
|**high_school**|String|Opcional, tamanho:100|Escola de ensino médio do usuário|
|**native_language**|String|Obrigatorio, tamanho:100|Idioma nativo do usuário|
|**username**|String|Obrigatorio, tamanho:100|Nome de usuário|
|**password**|String|Obrigatorio, tamanho:100|Senha criptografada|
|**languages**|LANGUAGE|Optativo|Novos idiomas do usuário|
|**skills**|SKILL|Optativo|Habilidades ou competếncias do usuário|
|**certificates**|CERTIFICATE|Optativo|Certificados que o usuário conquistou|
|**projects**|PROJECT|Optativo|Projetos que o usuário trabalha ou trabalhou|
|**experiences**|EXPERIENCE|Optativo|Exceriências que o usuário adquiriu, competições, trabalhos e etc..|
|**sites**|LINK|Optativo|Site pessoais, blogs ou qualquer outro site útil do usuário|
|**following**|PROFILE|Optativo|Perfis que o usuário segue|
|**followers**|PROFILE|Optativo|Seguidores do seu perfil|
|**colleges**|COLLEGE|Optativo|Faculdades na qual o usuário está cursando ou já concluiu|
|**contact_info**|CONTACT_INFO|Optativo|Informações de contato do usuário|

<a name="blog" />
## 4. ENTIDADES BLOG

<a name="relation" />
## 5 RELACIONAMENTO

### 5.1 PROFILE contém LANGUAGE

* Um perfil pode conter vários idiomas, mas um idioma só pode em um único perfil
* **Cardinalidade**: 1xn

### 5.2 PROFILE contém SKILL

* Um perfil pode conter várias habilidades, e uma habilidade pode está em vários perfis
* **Cardinalidade**: nxm

### 5.3 PROFILE contém CERTIFICATE

* Um perfil pode conter vários certificados, mas um certificado só pode está em um perfil
* **Cardinalidade**: 1xn

### 5.4 PROFILE contém PROJECT

* Um perfil pode conter vários projetos, mas um projeto só pode está em um único perfil
* **Cardinalidade**: 1xn

### 5.5 PROFILE contém EXPERIENCE

* Um perfil pode conter várias experiências, e uma experiência pode está em vários perfis
* **Cardinalidade**: nxm

### 5.6 PROFILE contém LINK

* Um perfil pode conter vários links, mas um link só pode está em um único perfil
* **Cardinalidade**: 1xn

### 5.7 PROFILE contém PROFILE

* Um perfil pode conter vários seguidores, e um seguidor pode estar em vários perfis
* **Cardinalidade**: nxm

### 5.8 PROFILE contém COLLEGE

* Um perfil pode conter várias faculdades, e uma faculdade pode está em vários perfis
* **Cardinalidade**: nxm

### 5.9 COLLEGE contém ADDRESS

* Uma faculdade contem um único endereço, e um endereço pertence a uma faculdade
* **Cardinalidade**: 1x1

### 5.10 PROFILE contém CONTACT_INFO

* Um perfil tem uma única informações de contato, e uma informação de contato só pode está em um único perfil
* **Cardinalidade**: 1x1

### 5.11 CONTACT_INFO contém EMAIL

* Uma informação de contato pode ter vários emails, mas um email só pode estar em uma informação de contato
* **Cardinalidade**: 1xn

### 5.12 CONTACT_INFO contém PHONE

* Uma informação de contato pode ter vários telefones, mas um telefone só pode estar em uma informação de contato
* **Cardinalidade**: 1xn

### 5.13 CONTACT_INFO contém ADDRESS

* Uma informação de contato contem um único endereço, e um endereço pertence a uma informação de contato
* **Cardinalidade**: 1x1

### 5.14 PROFILE apresenta IMAGE_FILE

* Um perfil pode apresentar várias imagens de fundo, porém uma imagem de fundo é de um único perfil.
* **Cardinalidade**: 1:n

### 5.15 PROFILE apresenta IMAGE_FILE

* Um perfil só pode apresentar uma única foto de perfil, e uma foto de perfil é de um único perfil.
* **Cardinalidade**: 1:1

### 5.16 PROJECT apresenta DOCUMENT_FILE

* Um projeto pode apresentar vários documentos, porém um documento é de um único projeto.
* **Cardinalidade**: 1:n

### 5.17 CERTIFICATE tem IMAGE_FILE

* Um certificado só pode ter uma única imagem e uma imagem é de um único certificado
* **Cardinalidade**: 1:1

### 5.18 EXPERIENCE contém DOCUMENT_FILE

* Uma experiência pode conter vários documentos, mas um documento está contido em uma única experiência.
* **Cardinalidade**: 1:n

<a name="der" />
# DER - Diagrama Entidade Relacionamento

![DER](https://cloud.githubusercontent.com/assets/14116020/21509492/960bc87a-cc70-11e6-826e-0104ff4e959b.png)