# Workshop Spring Boot & MongoDB

API RESTful desenvolvida em **Java** com **Spring Boot** e **Spring Data MongoDB** durante os estudos do curso *Java Completo — Programação Orientada a Objetos + Projetos* (prof. Nélio Alves), com foco em modelagem orientada a documentos (**NoSQL**), DTOs, consultas customizadas e arquitetura em camadas.

---

## 🎯 Sobre o Projeto

A aplicação modela um domínio de **usuários, posts e comentários**, aplicando conceitos essenciais de persistência em bancos orientados a documentos com MongoDB — incluindo documentos embutidos (`AuthorDTO`, `CommentDTO`), referências (`@DBRef`), consultas por texto e filtros por intervalo de datas.

---

## 🛠️ Tecnologias Utilizadas

- **Java 25**
- **Spring Boot 4.2.0**
- **Spring Web MVC** (`spring-boot-starter-webmvc`)
- **Spring Data MongoDB** (`spring-boot-starter-data-mongodb`)
- **MongoDB**
- **Maven** (com Maven Wrapper incluído)

---

## 📁 Arquitetura do Projeto

```text
src/main/java/org/josneto/workoshopmongo/
├── config/
│   └── Instantiation.java          # Carga inicial automática de usuários, posts e comentários
├── domain/
│   ├── User.java                   # Documento de usuário
│   └── Post.java                   # Documento de post (com autor e comentários embutidos)
├── dto/
│   ├── UserDTO.java                # Projeção segura de dados do usuário
│   ├── AuthorDTO.java              # Representação enxuta do autor embutida nos posts
│   └── CommentDTO.java             # Comentários embutidos nos posts
├── repository/
│   ├── UserRepository.java         # Operações MongoRepository para usuários
│   └── PostRepository.java         # Consultas derivadas e customizadas (@Query) para posts
├── resource/
│   ├── UserResource.java           # Endpoints REST de /users
│   ├── PostResource.java           # Endpoints REST de /posts
│   ├── exception/                  # Tratamento centralizado de exceções HTTP
│   └── util/                       # Decodificação de parâmetros de URL e conversão de datas
└── services/
    ├── UserService.java            # Regras de negócio de usuários
    ├── PostService.java            # Regras de negócio e busca de posts
    └── exception/                  # Exceções de domínio (ex.: ObjectNotFoundException)
```

---

## 🔌 Endpoints da API

### Usuários (`/users`)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/users` | Lista todos os usuários (`UserDTO`) |
| `GET` | `/users/{id}` | Busca um usuário por ID |
| `POST` | `/users` | Cadastra um novo usuário (`201 Created` com header `Location`) |
| `PUT` | `/users/{id}` | Atualiza os dados de um usuário |
| `DELETE` | `/users/{id}` | Remove um usuário por ID |
| `GET` | `/users/{id}/posts` | Lista os posts publicados pelo usuário |

### Posts (`/posts`)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/posts/{id}` | Busca um post por ID (incluindo autor e comentários) |
| `GET` | `/posts/titlesearch?text=...` | Busca posts que contenham o texto informado no título |
| `GET` | `/posts/fullsearch?text=...&minDate=...&maxDate=...` | Busca completa por texto (título, corpo e comentários) dentro de um intervalo de datas (`yyyy-MM-dd`) |

---

## 🚀 Como Executar Localmente

### Pré-requisitos
- **Java 25** ou superior
- **MongoDB** rodando localmente na porta padrão `27017` (ou via Docker: `docker run -d -p 27017:27017 --name mongodb mongo:latest`)

### 1. Clonar o repositório
```bash
git clone https://github.com/Jlsnet0/workshop-mongo.git
cd workshop-mongo
```

### 2. Verificar a conexão em `src/main/resources/application.properties`
A configuração padrão conecta ao banco local `workshop_mongo` em `localhost:27017`.

### 3. Executar a aplicação
Linux / macOS:
```bash
./mvnw spring-boot:run
```

Windows:
```bash
mvnw.cmd spring-boot:run
```

Na inicialização, a classe `Instantiation` limpa e popula automaticamente as coleções com usuários de exemplo (`Maria`, `Alex` e `Bob`), posts e comentários para teste imediato via Postman ou `curl`.

---

## 📚 Conceitos Praticados
- Modelagem NoSQL com documentos embutidos vs. referenciados (`@DBRef`)
- Padrão DTO para desacoplar o modelo de domínio da camada de transporte
- Consultas com Spring Data MongoDB (Query Methods e `@Query` com regex/datas)
- Tratamento padronizado de exceções REST e códigos HTTP semânticos
