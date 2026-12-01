# API REST - Baozi Store

Projeto desenvolvido para a disciplina de **Desenvolvimento Web Back-End** do Centro Universitário Internacional **UNINTER**.

- **Aluno:** Khauan Gabriel da Silva
- **RU:** 5453471
- **Curso:** Análise e Desenvolvimento de Sistemas (ADS)

## Tecnologias Utilizadas
- Java 17
- Spring Boot 3
- Spring Data JPA
- Banco de Dados Relacional (H2 em memória / suporte a MySQL)
- Maven

## Arquitetura do Projeto
```text
src/main/java/com/uninter/baozistore/
├── BaoziStoreApplication.java
├── model/
│   ├── Cliente.java
│   ├── Produto.java
│   └── Pedido.java
├── repository/
│   ├── ClienteRepository.java
│   ├── ProdutoRepository.java
│   └── PedidoRepository.java
└── controller/
    ├── ClienteController.java
    ├── ProdutoController.java
    └── PedidoController.java
```

## Endpoints Disponíveis
- **Clientes:** `POST /clientes`, `GET /clientes`, `GET /clientes/{id}`, `PUT /clientes/{id}`, `DELETE /clientes/{id}`
- **Produtos:** `POST /produtos`, `GET /produtos`, `GET /produtos/{id}`, `PUT /produtos/{id}`, `DELETE /produtos/{id}`
- **Pedidos:** `POST /pedidos`, `GET /pedidos`, `GET /pedidos/{id}`, `PUT /pedidos/{id}`, `DELETE /pedidos/{id}`
