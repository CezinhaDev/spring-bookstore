# Spring Bookstore

API REST de livraria desenvolvida com Java e Spring Boot para praticar persistência com Spring Data JPA/Hibernate e relacionamentos entre entidades (livro, autor, editora e avaliação).

## Tecnologias

- Java 21
- Spring Boot 3.5.6
- Spring Web
- Spring Data JPA / Hibernate
- PostgreSQL (driver JDBC)
- Maven (com Maven Wrapper)

## Pré-requisitos

- JDK 21
- PostgreSQL em execução, com um banco criado para a aplicação (o `application.properties` atual aponta para `bookstore-jpa` em `localhost:5432`)

## Configuração

Ajuste `src/main/resources/application.properties` com as suas credenciais locais (não versione senhas reais):

```properties
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/bookstore-jpa}
spring.datasource.username=${DB_USERNAME:postgres}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

## Como rodar

```bash
git clone https://github.com/CezinhaDev/spring-bookstore.git
cd spring-bookstore
./mvnw spring-boot:run
```

A API sobe, por padrão, em `http://localhost:8080`.

## Modelagem

- **BookModel** (`TB_BOOK`): `id` (UUID), `title` (único e obrigatório), editora (`@ManyToOne`), autores (`@ManyToMany`, tabela `tb_book_author`) e avaliação (`@OneToOne`).
- **AuthorModel**, **PublisherModel** e **ReviewModel**: entidades relacionadas ao livro, cada uma com seu repositório Spring Data JPA.

> Observação: só existe controller para livros. Autores e editoras precisam já existir no banco para serem referenciados ao criar um livro; não há endpoints de CRUD para autores, editoras ou avaliações.

## Endpoints

| Método | Endpoint | Descrição |
| --- | --- | --- |
| GET | `/bookstore/books` | Lista todos os livros |
| POST | `/bookstore/books` | Cria um livro (retorna `201 Created`) |
| DELETE | `/bookstore/books/{id}` | Remove o livro pelo UUID |

Exemplo de criação:

```bash
curl -X POST http://localhost:8080/bookstore/books \
  -H "Content-Type: application/json" \
  -d '{
        "title": "Java Spring Essentials",
        "publisherId": "<uuid-da-editora>",
        "authorIds": ["<uuid-do-autor>"],
        "reviewComment": "Ótimo livro"
      }'
```
