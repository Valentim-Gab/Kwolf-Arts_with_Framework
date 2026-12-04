<div align="center">

# Kwolf Arts with Framework

Português | [English](README.en.md)

Marketplace de artes digitais reescrito com **Spring Boot e Spring MVC**, mantendo JSP nas views, com novas páginas como busca, perfil de artista e artistas populares.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![JSP](https://img.shields.io/badge/JSP_%2B_JSTL-007396?style=for-the-badge&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)

</div>

## Sobre o projeto

Projeto acadêmico do curso de Sistemas para Internet da UFSM. É a segunda versão do [Kwolf Arts](https://github.com/Valentim-Gab/Kwolf-Arts): a mesma regra de negócio (artistas publicam artes, compradores as compram), agora sobre Spring MVC, com rotas mais legíveis, Tomcat embutido e mais telas.

Comparar as duas versões mostra o que o framework assume: o roteamento manual por parâmetro virou `@GetMapping`/`@PostMapping`, o resolvedor de views substituiu os `forward` e a aplicação passou a subir sozinha, sem deploy manual de `.war`.

## Funcionalidades

- Cadastro e login de artistas e compradores com sessão, edição e exclusão da conta.
- Máscaras de CPF e telefone com jQuery Mask.
- Artista: registrar, editar e excluir artes (imagem convertida para Base64 no navegador).
- Comprador: ver detalhes, comprar com etapa de confirmação e consultar "minhas compras".
- Busca de artes pelo nome, sem diferenciar maiúsculas e minúsculas.
- Perfil público do artista, página de artistas populares e página "sobre".
- Páginas de erro personalizadas para 4xx e 5xx.

## Arquitetura

```mermaid
flowchart LR
    Browser["Navegador<br/>JSP + Bootstrap + jQuery"] --> MVC["Spring MVC<br/>@Controller"]
    MVC --> Service["Service"] --> DAO["DAO (JDBC)"] --> DB[("PostgreSQL")]
    MVC -- "view resolver<br/>/WEB-INF/sections/*.jsp" --> JSP["JSPs"]
```

Algumas rotas: `/home`, `/login`, `/minha-conta`, `/registre-sua-arte`, `/comprar-arte`, `/confirmar-compra`, `/minhas-compras`, `/arte-pesquisa` e `/sobre`. Tudo fica sob o contexto `/kwolf_arts`.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Java 18 + Spring Boot | Aplicação com Tomcat embutido e `ServletInitializer` para empacotar como `.war` |
| Spring MVC | Controllers anotados, `Model`, `HttpSession` e redirecionamentos |
| JSP + JSTL (tomcat-embed-jasper) | Views configuradas por prefixo e sufixo em `application.properties` |
| JDBC + PreparedStatement | DAOs de usuário, artista e arte, incluindo busca com `LOWER(...) LIKE ?` |
| PostgreSQL | Mesmo modelo da versão anterior (`ARTISTA`, `COMPRADOR`, `ARTE`) |
| Bootstrap 5, jQuery e jQuery Mask | Layout, interações e máscaras de formulário |

## Estrutura do projeto

```
├── Kwolf_Arts.sql
└── src/main/
    ├── java/ufsm/csi/kwolf_arts2/
    │   ├── controller/             # Index, Conta, Arte
    │   ├── service/
    │   ├── dao/                    # Usuario, Artista, Arte, conexão
    │   └── model/
    ├── resources/
    │   ├── application.properties
    │   └── static/                 # css, js, páginas de erro
    └── webapp/WEB-INF/sections/    # JSPs
```

## Como executar

1. Crie o banco PostgreSQL com `Kwolf_Arts.sql` e ajuste a conexão em `dao/ConectaDBPostgres.java`.
2. Suba a aplicação:

```bash
./mvnw spring-boot:run
```

Acesse http://localhost:8080/kwolf_arts.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
