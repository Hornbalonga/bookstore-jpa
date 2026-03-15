# 📚 Bookstore API

Uma API REST desenvolvida com **Spring Boot** e **JPA/Hibernate** para gerenciar uma livraria completa. O projeto demonstra conceitos avançados de mapeamento relacional (ORM) incluindo relacionamentos ManyToMany, OneToMany e OneToOne.

---

## 🎯 Funcionalidades

- ✅ Gerenciar livros (criar, buscar, atualizar)
- ✅ Gerenciar autores
- ✅ Gerenciar editoras
- ✅ Adicionar avaliações em livros
- ✅ Relacionamentos complexos entre entidades
- ✅ Persistência de dados com PostgreSQL

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Descrição |
|-----------|--------|----------|
| **Java** | 21 | Linguagem de programação |
| **Spring Boot** | 4.0.3 | Framework web |
| **Spring Data JPA** | 4.0.3 | ORM e persistência |
| **Hibernate** | - | Provider JPA |
| **PostgreSQL** | - | Banco de dados relacional |
| **Maven** | - | Gerenciador de dependências |

---

## 📦 Requisitos

- **Java 21+** instalado
- **Maven 3.6+** instalado
- **PostgreSQL 12+** em execução
- **Insomnia** ou **Postman** (opcional, para testar a API)

---

## 🚀 Como Instalar e Rodar

### 1️⃣ Clone o repositório

```bash
git clone https://github.com/seu-usuario/bookstore-jpa.git
cd bookstore-jpa
```

### 2️⃣ Configure o banco de dados

Crie um banco de dados PostgreSQL:

```sql
CREATE DATABASE "bookstore-jpa";
```

### 3️⃣ Configure as credenciais (application.properties)

Abra `src/main/resources/application.properties` e atualize se necessário:

```properties
spring.datasource.url = jdbc:postgresql://localhost:5432/bookstore-jpa
spring.datasource.username=postgres
spring.datasource.password=seu_senha
```

### 4️⃣ Instale as dependências

```bash
mvn clean install
```

### 5️⃣ Execute a aplicação

```bash
mvn spring-boot:run
```

A API estará disponível em: **http://localhost:8080**

---

## 📋 Endpoints da API

### 📖 Books (Livros)

#### Criar um novo livro

```http
POST /bookstore/book
Content-Type: application/json

{
  "title": "Harry Potter",
  "publisherId": "550e8400-e29b-41d4-a716-446655440000",
  "authorIds": ["550e8400-e29b-41d4-a716-446655440001"],
  "reviewComment": "Excelente livro!"
}
```

**Resposta (201 Created):**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "title": "Harry Potter",
  "publisher": { ... },
  "authors": [ ... ],
  "review": { ... }
}
```

---

## 🗂️ Estrutura do Projeto

```
src/main/java/com/bookstore/jpa/
├── controller/
│   └── BookController.java          # Controlador REST para livros
├── models/
│   ├── BookModel.java               # Entidade Book
│   ├── AuthorModel.java             # Entidade Author
│   ├── PublisherModel.java          # Entidade Publisher
│   └── ReviewModel.java             # Entidade Review
├── services/
│   └── BookService.java             # Lógica de negócio
├── repositories/
│   ├── BookRepository.java          # Acesso a dados (Books)
│   ├── AuthorRepository.java        # Acesso a dados (Authors)
│   ├── PublisherRepository.java     # Acesso a dados (Publishers)
│   └── ReviewRepository.java        # Acesso a dados (Reviews)
├── dtos/
│   └── BookRecordDto.java           # DTO para requisições
└── JpaApplication.java              # Classe principal
```

---

## 🔗 Relacionamentos

### Book ↔ Author (ManyToMany)
Um livro pode ter vários autores e um autor pode ter escrito vários livros.

```java
@ManyToMany
@JoinTable(name = "tb_book_author",
    joinColumns = @JoinColumn(name = "book_id"),
    inverseJoinColumns = @JoinColumn(name = "author_id"))
private Set<AuthorModel> authors;
```

### Publisher → Book (OneToMany)
Uma editora pode publicar vários livros.

```java
@ManyToOne
@JoinColumn(name = "publisher_id")
private PublisherModel publisher;
```

### Book ↔ Review (OneToOne)
Um livro tem exatamente uma avaliação.

```java
@OneToOne(mappedBy = "book", cascade = CascadeType.ALL)
private ReviewModel review;
```

---

## 💾 Modelo de Dados

### Tabelas Principais

- **TB_BOOK** - Informações dos livros
- **TB_AUTHOR** - Informações dos autores
- **TB_PUBLISHER** - Informações das editoras
- **TB_REVIEW** - Avaliações dos livros
- **TB_BOOK_AUTHOR** - Tabela de junção (ManyToMany)

---

## 🧪 Testando com Insomnia

1. Abra o **Insomnia**
2. Crie uma nova requisição: **POST**
3. URL: `http://localhost:8080/bookstore/book`
4. Vá em **Body** → **JSON**
5. Cole o JSON exemplo acima
6. Clique em **Send**

---

## 📝 Notas Importantes

- As tabelas são criadas automaticamente graças ao `spring.jpa.hibernate.ddl-auto=update`
- Use `UUID` para IDs em vez de números inteiros (melhor para escalabilidade)
- Os relacionamentos usam `mappedBy` para evitar tabelas de junção desnecessárias no lado inverso
- `@JsonProperty(access = WRITE_ONLY)` é usado para não expor certos campos na resposta JSON

---

## 🤝 Contribuindo

Sinta-se livre para fazer fork, clonar e melhorar este projeto!

---

## 📄 Licença

Este projeto é de código aberto e pode ser usado livremente para fins educacionais.

---

## 👨‍💻 Autor

**Seu Nome**  
📧 seu-email@example.com  
🔗 [GitHub](https://github.com/seu-usuario)

---

## 📞 Suporte

Dúvidas? Abra uma **Issue** no repositório!

---

**Desenvolvido com ❤️ usando Spring Boot e JPA**
