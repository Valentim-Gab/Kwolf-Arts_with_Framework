<div align="center">

# Kwolf Arts with Framework

[Português](README.md) | English

A digital art marketplace rewritten with **Spring Boot and Spring MVC**, keeping JSP views, with new pages such as search, artist profile and popular artists.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![JSP](https://img.shields.io/badge/JSP_%2B_JSTL-007396?style=for-the-badge&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)

</div>

## About

An academic project from the Internet Systems program at UFSM. It is the second version of [Kwolf Arts](https://github.com/Valentim-Gab/Kwolf-Arts): the same business rules (artists publish artworks, buyers buy them), now on Spring MVC, with cleaner routes, embedded Tomcat and more screens.

Comparing both versions shows what the framework takes over: manual routing by a request param became `@GetMapping`/`@PostMapping`, the view resolver replaced the `forward` calls, and the app now starts on its own, with no manual `.war` deployment.

## Features

- Artist and buyer sign-up and login with session, account editing and deletion.
- CPF and phone input masks with jQuery Mask.
- Artist: register, edit and delete artworks (image converted to Base64 in the browser).
- Buyer: view details, buy with a confirmation step and list "my purchases".
- Case-insensitive artwork search by name.
- Public artist profile, popular artists page and an "about" page.
- Custom 4xx and 5xx error pages.

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>JSP + Bootstrap + jQuery"] --> MVC["Spring MVC<br/>@Controller"]
    MVC --> Service["Service"] --> DAO["DAO (JDBC)"] --> DB[("PostgreSQL")]
    MVC -- "view resolver<br/>/WEB-INF/sections/*.jsp" --> JSP["JSPs"]
```

Some routes: `/home`, `/login`, `/minha-conta`, `/registre-sua-arte`, `/comprar-arte`, `/confirmar-compra`, `/minhas-compras`, `/arte-pesquisa` and `/sobre`. Everything lives under the `/kwolf_arts` context path.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Java 18 + Spring Boot | App with embedded Tomcat and a `ServletInitializer` to package as `.war` |
| Spring MVC | Annotated controllers, `Model`, `HttpSession` and redirects |
| JSP + JSTL (tomcat-embed-jasper) | Views configured by prefix and suffix in `application.properties` |
| JDBC + PreparedStatement | User, artist and artwork DAOs, including search with `LOWER(...) LIKE ?` |
| PostgreSQL | Same model as the previous version (`ARTISTA`, `COMPRADOR`, `ARTE`) |
| Bootstrap 5, jQuery and jQuery Mask | Layout, interactions and form masks |

## Project structure

```
├── Kwolf_Arts.sql
└── src/main/
    ├── java/ufsm/csi/kwolf_arts2/
    │   ├── controller/             # Index, Conta, Arte
    │   ├── service/
    │   ├── dao/                    # Usuario, Artista, Arte, connection
    │   └── model/
    ├── resources/
    │   ├── application.properties
    │   └── static/                 # css, js, error pages
    └── webapp/WEB-INF/sections/    # JSPs
```

## Getting started

1. Create the PostgreSQL database with `Kwolf_Arts.sql` and adjust the connection in `dao/ConectaDBPostgres.java`.
2. Start the app:

```bash
./mvnw spring-boot:run
```

Open http://localhost:8080/kwolf_arts.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
