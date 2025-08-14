# ToDoList - Projeto Fullstack

Este projeto é uma aplicação **fullstack** de gerenciamento de tarefas (ToDo List), com o objetivo de permitir que os usuários criem, editem, visualizem e excluam tarefas de forma simples e organizada. O **Frontend**, desenvolvido em **HTML, CSS e JavaScript**, fornece uma interface intuitiva e responsiva, enquanto o **Backend**, construído em **Java com Spring Boot**, gerencia a lógica da aplicação e a persistência de dados no **MySQL** por meio do **Spring Data JPA**. Todo o ambiente pode ser executado de maneira padronizada utilizando **Docker**, garantindo consistência e facilidade de deploy em diferentes máquinas.

## Tecnologias Utilizadas

### Frontend
- **HTML5**
- **CSS3**
- **JavaScript**

### Backend
- **Java 21**
- **Spring Boot**
- **Spring Data JPA**
- **MySQL**
- **Maven** (gerenciamento de dependências)
- **Docker** (para containerização do backend e do banco de dados)

## Passo a Passo para Rodar o Projeto
- **Clonar os repositórios de Frontend e Backend do projeto.**
- **Entrar no terminal e acessar a pasta do projeto, executando o comando: `docker-compose up --build -d`**
- **Iniciar o arquivo `index.html` do Frontend no navegador.**
- **Após o Backend estar funcionando, a aplicação estará operando corretamente.**
- **Para parar os containers, execute no terminal: `docker-compose down`**

## Requisitos
- **Ter o Docker rodando na sua máquina e um navegador para executar o Frontend.**

## Documentação Útil

Para facilitar o aprendizado e a referência rápida durante o desenvolvimento do projeto, seguem alguns links importantes:

- **Spring Boot**: [Documentação oficial](https://spring.io/projects/spring-boot) – Guia completo para criação de APIs e aplicações Java.
- **Spring Data JPA**: [Documentação oficial](https://spring.io/projects/spring-data-jpa) – Para gerenciar a persistência de dados com JPA.
- **Docker**: [Documentação oficial](https://docs.docker.com/) – Para containerizar aplicações e bancos de dados.
- **MySQL**: [Documentação oficial](https://dev.mysql.com/doc/) – Guia completo do banco de dados relacional.
- **HTML, CSS e JavaScript**: [MDN Web Docs](https://developer.mozilla.org/) – Referência completa para desenvolvimento frontend.
