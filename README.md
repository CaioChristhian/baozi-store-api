# Baozi Store - API REST

Atividade prática de Desenvolvimento Web Back-End.

## Tecnologias
- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database
- Maven

## Executar
No terminal, dentro da pasta do projeto:

```bash
mvn spring-boot:run
```

API: `http://localhost:8080`

## Endpoints
### Clientes
- POST `/clientes`
- GET `/clientes`
- GET `/clientes/{id}`
- DELETE `/clientes/{id}`

### Produtos
- POST `/produtos`
- GET `/produtos`
- GET `/produtos/{id}`
- DELETE `/produtos/{id}`

### Pedidos
- POST `/pedidos`
- GET `/pedidos`
- GET `/pedidos/{id}`
- DELETE `/pedidos/{id}`

## H2 Console
`http://localhost:8080/h2-console`

- JDBC URL: `jdbc:h2:file:./data/baozi-store-db`
- User Name: `sa`
- Password: em branco
