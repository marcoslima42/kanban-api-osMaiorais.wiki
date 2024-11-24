# Bem-vindo à wiki kanban-api!

Este projeto contempla uma pequena gama de requisitos de um quadro Kanban, para fins de estudo. Assim, pode-se ter uma ideia de trabalho em equipe e 

Seguirão como dispositivos de referência os diagramas abaixo.

## Orientação à Objetos

Para que os projetos que atuaremos no Mercado sejam maleáveis ao passo que mantém-se robustos, precisamos utilizar um paradigma, de programação diferente da Imperativa, que aprendemos com a linguagem C. Para isso, vamos utilizar a Programação Orientada à Objetos, que vai nos possibilitar agregar as informações relevantes juntas, ao passo que nos permite extender as mesmas, tudo isso de forma independente da linguagem adotada.

Dessa maneira, vamos precisar entender, de forma rápida, o que é Classe, Objeto, Herança, Interface e Composição;

- **Classe**: é o molde de um objeto, agregando as variáveis necessárias, chamadas de membros, com as funções de manipulação de dados, chamadas de métodos;
    
- **Objeto**: é a instância de uma classe, podendo ser manipulado livremente ou por auxílio de funções, atuando independentes de outras instâncias;
    
- **Herança**: é a técnica de extender uma classe pronta, adquirindo suas funcionalidades e podendo sobrescrevê-las, fazendo com que se reduza os códigos comuns;
    
- **Interface**: é como um contrato que obriga a implementação de métodos. Assim, cada classe que implementar a interface nos dá a garantia de ter os referidos métodos;
    
- **Composição**: temos por composição a técnica de agrupar classes dentro de classes, ou usar objetos dentro de objetos;
    

Além disso, precisamos ter a habilidade de ler esse tipo de tecnologia, pois, como supracitado, ela é independente de implementação em linguagem de programação. Para isso, utilizamos Diagramas de Classe, representando as classes e os relacionamento de uma aplicação.

### Diagrama de Classe
```mermaid
classDiagram
    class Cliente {
     - UUID id
     - String login
     - String senha
     - List~Tarefa~ tarefas
     
     + getId() UUID
     + getLogin() String
     + getSenha() String
     + getTarefas() List~Tarefa~
     + setLogin(String login) void
     + setSenha(String senha) void
     + setTarefas(List~Tarefa~ tarefas) void
    }
    
    class Tarefa {
     - UUID id
     - Date prazo
     - String descricao
     - EstadoPrioridade prioridade
     - EstadoTarefa estado
     
     + getId() UUID
     + getPrazo() Date
     + getDescricao() String
     + getPrioridade() EstadoPrioridade
     + getEstado() EstadoTarefa
     + setPrazo(Date prazo) void
     + setDescricao(String descricao) void
     + setPrioridade(EstadoPrioridade prioridade) void
     + setEstadoTarefa(EstadoTarefa estado) void
    }
    
    Cliente *-- Tarefa : composição
```

### Arquiteturas em Camadas

Para termos um projeto escalável enquanto mantém-se limpo, necessitamos de manter os interesses separados logicamente. Dessa forma, manteremos uma arquitetura de camadas onde cada camada terá uma certa responsabilidade:

- **Configs**: camada de configuração para inicialização correta de outras Classes;
- **Constants**: camada de constantes utilizadas globalmente no projeto;
- **Controllers**: camada de roteamento (onde envia cada requisição para a regra de negócio certa dentro do service);
- **Repositories**: camada de acesso e persistência de dados;
- **Dtos**: camada de dados transitórios;
- **Entities**: camada de dados persistentes dentro da repository;
- **Enums**: camada de estados dos dados;
- **Mappers**: camada de mapeamento de dados (de entidade para DTO e **vice-versa);**
- **Services**: camada de regras de negócio;
- **Utils**: camada de utilitarios para resolver problemas comuns encontrado em todo o projeto;

## Arquitetura Por Camadas

```mermaid
---
title: Arquitetura Completa Bug-Kanban
---
flowchart TD
    cliente{{Cliente}}
    config([Config])
    constant([Constant])
    controller[[Controller]]
    service[[Service]]
    repository[[Repository]]
    entity(Entity)
    enum(Enum)
    dto(DTO)
    mapper([Mapper])
    util([Util])
    database[(Database)]
    data_api{{API Dados}}

    cliente -- request --> controller
    controller -- response --> cliente
 
    controller -- RequestDto --> service
    service -- ResponseDto --> controller
    
    service -- Entity --> repository
    repository -- Entity --> service
    
    service -- Entity / RequestDto --> mapper
    mapper -- Entity / ResponseDto --> service
    
    repository -- Query --> database
    database -- ResultSet --> repository
    
    repository -- RequestDto --> data_api
    data_api -- ResponseDto --> repository

```

## Consultas ao Banco de Dados

Os dados persistentes serão gravados em programas externos e, para termos acesso à eles, necessitaremos uma forma de comunicar com esses sistemas. Assim, precisamos entender como criamos, modificamos e consultamos estes dados. Dado isso, teremos como exemplo de banco de dados relacional, que usa código de linguagem *SQL* criando, modificando e consultando informações sobre **Clientes**.

O *Structured Query Language* (SQL) é amplamente utilizado forma de operação em vários sistemas de banco de dados no mercado, sendo o mais proeminente o *PostgreSQL*. Ele nos traz a noção de dados estruturados em tabelas, com indexação e identificadores únicos para escalabilidade no processo de busca e alteração dos dados nas tabelas, resultando em consulta mais eficiente do que em arquivos *TXT*, por exemplo.

Precisamos entender como os dados são armazenados como uma tabela, para isso, representaremos a tabela **Cliente**

| id  | login | password |
| --- | --- | --- |
| 05181f30-4eef-4658-83ac-6d243ed5abe7 | severino@mail.com | 418b8b91170eb5fb6d89 |
| 648020fe-e12b-47f6-906d-9130849d62f1 | kratos@mail.com | 4bc2af85e99713eea88f |

```sql
-- DDL - Linguagem de Definição de Dados
-- Criação de uma nova tabela chamada Cliente, com os campos id, login e "password"
CREATE TABLE Cliente (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  login varchar NOT NULL,
  "password" varchar NOT NULL
);

-- DML - Linguagem de Manipulação de Dados
-- Criação registros novos na tabela "Cliente"
INSERT INTO Cliente (login, "password")
VALUES ('severino@mail.com', '418b8b91170eb5fb6d89'), ('cleito@mail.com', '4bc2af85e99713eea88f');

-- Alteração de certo(s) dado(s) de um registro na tabela "Cliente"
UPDATE Cliente
SET
  login = 'kratos@mail.com'
WHERE id LIKE '648020fe-e12b-47f6-906d-9130849d62f1';

-- Deleta um ou mais registro na tabela "Cliente"
DELETE FROM Cliente
WHERE id LIKE '648020fe-e12b-47f6-906d-9130849d62f1';

-- DQL - Linguagem de Consulta de Dados
-- Consulta de todos os dados da tabela Cliente
SELECT
    cl.id,
    cl.login,
    cl."password" AS Senha
FROM Cliente cl;

-- Consulta de quantos registros há na tabela Cliente
SELECT COUNT(1)
FROM Cliente cl;

```


## Git Conventional Commits

Utilizando o formato proposto de commits do projeto [angular](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md), podemos atribuir substancial valor às mensagens de commit, facilitando a leitura e entendimento do mesmo. Dessa forma, a mensagem de commit deverá seguir o seguinte formato: `<tipo>(escopo): <assunto>`.

Para isso, podemos observar que o campo `tipo` considera:
- **build**: Mudança que afeta o processo de build do sistema;
- **ci**: Mudança na configuração de Continuous Integration;
- **docs**: Mudançaa na documentação;
- **feat**: Desenvolvimento de nova funcionalidade;
- **fix**: Correção de Bug
- **perf**: Aprimoramento na performance do código já existente;
- **refactor**: Aprimoramento na estrutura do código já existente;
- **style**: Alteração de formatação de código;
- **test**: Desenvolvimento e Alteração de testes;

Além disso, o campo `escopo`, nesse projeto, pode referir-se ao nome da demanda desenvolvida. Já para o campo `assunto`, utiliza-se para a descrição breve das alterações feitas, com informação essencial atribuida ao commit.

Exemplo: `docs(BE-04): Ajustado e sumarizado as Tags das rotas de Customer`

## Git Flow

Para o propósito de usar o versionamento de código de forma eficaz para realizar uma entrega em grupo, vamos adotar a técnica do *git flow*, que modela um fluxo de *branch* de forma a facilitar a identificação de conflitos e resolução dos mesmos antes de entrar no ambiente de homologação e, posteriormente, ambiente de produção. Assim, temos que:

1.  Cada *feature* catalogada no *sprint backlog* é tratada como uma branch nova de desenvolvimento, identificando a *sprint* e a *feature* na qual se trata;
2.  Quando uma *feature* é finalizada, precisará fazer *merge* na *branch* de desenvolvimento padrão, arrumar os conflitos que houver;
3.  Assim que a *feature* finalizada tiver concluído os conflitos, deve-se fazer um **Merge Request** (**Pull Request**) para a *branch* de desenvolvimento padrão;
4.  Quando a *branch* de desenvolvimento padrão estiver concluída com a *sprint*, é feito o merge na *branch* de *release* atual;
5.  Assim que tudo estiver devidamente testado e validado na *branch* de *release* atual, é então feito o *merge* para a branch de produção;

```mermaid
---
title: Git Flow - Bug-Kanban
---

gitGraph
    commit
    branch develop
    checkout develop
    commit
    branch sprint-01/feature-b20
    branch sprint-01/feature-b14
    checkout sprint-01/feature-b20
    commit
    checkout sprint-01/feature-b14
    commit
    checkout sprint-01/feature-b14
    merge develop
    commit
    checkout sprint-01/feature-b20
    commit
    commit
    checkout develop
    merge sprint-01/feature-b14
    checkout sprint-01/feature-b20
    merge develop
    checkout develop
    merge sprint-01/feature-b20
    commit
    branch release-01
    checkout release-01
    commit
    checkout develop
    merge release-01
    commit
    checkout release-01
    merge develop
    commit
    checkout develop
    merge release-01
    checkout main
    merge release-01
```
## Material Extra

Como  forma de auxiliar com o desenvolvimento mais completo das faculdades necessárias para o desenvolvimento *back-end*, disponibilizarei *links* com conteúdo para estudo e um mapa mental sobre assuntos importantes de se aventurar no *roadmap* de um desenvolvedor *back-end*:

- [Single Sign-On](https://www.youtube.com/watch?v=0RMYomgf4a8 "Código Fonte Tv - Keycloak");
- [Message Broker](https://www.youtube.com/watch?v=fa67KkM1OnM "FullCycle - Trabalhe com Mensageria");
- [JWT](https://www.youtube.com/watch?v=Gyq-yeot8qM&pp=ygUDand0 "Código Fonte TV - JWT");
- [Docker](https://www.youtube.com/playlist?list=PLbA-jMwv0cuVRs8qkXKkeOuL80bdiQ96D "Docker por Ayrton Teshima");
- [Test Driven Development](https://www.youtube.com/watch?v=be3T6PXJEfk&pp=ygUDdGRk "Daniele Leão - Implementando TDD com JUnit");
- [Cache](https://aws.amazon.com/pt/elasticache/what-is-redis/ "Amazon - O que é Redis?");
- [Access Control List](https://www.youtube.com/watch?v=AUY2AUAmT44 "RocketSeat - Criando ACL em NodeJs");
- [Object Storage](https://aws.amazon.com/s3/ "Amazon S3");
- [Log](https://www.youtube.com/watch?v=RLtJpFaWcmI "Código Fonte Tv - ElasticSearch");
- [DevOps](https://aws.amazon.com/pt/devops/what-is-devops/?nc1=f_cc "Amazon - O que é DevOps?");
- [Padrões de Projeto](https://www.youtube.com/playlist?list=PLbIBj8vQhvm0VY5YrMrafWaQY2EnJ3j8H);

```mermaid
mindmap
  root (Dev Backend Roadmap)
  ::icon(fas fa-road)
    Linguagem de Programação
    ::icon(fas fa-code)
      [Funcionamento Interno]
      [Padrões de Projeto]
      [KISS]
      [DRY]
      [Clean Code]
      [Framework de Mercado]
    API
    ::icon(fas fa-rocket)
      [RestAPI]
      [SOAP]
      [GraphQL]
      [gRPC]
      [HATEOAS]
      [OpenAPI]
    Segurança
    ::icon(fas fa-user-shield)
      [Autenticação]
      [Autorização]
      [Access Control List]
      [Single Sign-On]
      [Cookie Based Auth]
      [JWT Based Auth]
      [OAuth 2.0]
    Performance
    ::icon(fas fa-chart-line)
      [Cache]
      [Paginação]
      [Log Assíncrono]
      [Pooling]
      [Profiling]
      [Benchmark]
    Arquitetura
    ::icon(fas fa-sitemap)
      [Monolitos]
      [Design Driven Development]
      [Microserviços]
      [Mensageria]
    Banco de Dados
    ::icon(fas fa-database)
      [Funcionamento Interno]
      [Queries Performáticas]
        [Procedures]
      [Agrupamento de Tabelas]
      [Queries Recursivas]
      [Migrations]
      {{Binary Large OBject}}
      ::icon(fas fa-images)
        [Bucket Storage]
      {{In Memory}}
      ::icon(fas fa-memory)
        [Cache Storage]
      {{Text Search Engine}}
      ::icon(fas fa-copy)
        [ELK Stack]
    Testes
    ::icon(fas fa-vial)
      [Unitários]
      [End-2-End]
      [Funcionais]
    Git
    ::icon(fas fa-code-branch)
      [Funcionamento Interno]
      [Comandos Avançados]
      [Métodos de Branching]
    Docker
    ::icon(fab fa-docker)
      [Funcionamento Interno]
      [Estágios de Build]
      [Docker Compose]
      [Kubernets]
```

