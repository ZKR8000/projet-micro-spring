# E-commerce microservices: Spring Cloud and Angular

A small e-commerce back office split into independent Spring Boot microservices. They share service discovery, centralised configuration and a single API gateway, and an Angular front end reads everything through that gateway.

Academic project built at EMSI (JEE / distributed systems module).

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-6DB33F)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2023.0.3-6DB33F)
![Angular](https://img.shields.io/badge/Angular-17-DD0031)

## Architecture

```mermaid
flowchart LR
    UI["ecom-web-app<br/>Angular 17 · :4200"] --> GW["gateway<br/>Spring Cloud Gateway · :8888"]
    GW --> CUS["customer-service · :8081"]
    GW --> INV["inventory-service · :8082"]
    GW --> BIL["billing-service · :8083"]
    BIL -- OpenFeign --> CUS
    BIL -- OpenFeign --> INV
    CUS & INV & BIL & GW -. register .-> DIS["discovery-service<br/>Eureka · :8761"]
    CUS & INV & BIL -. fetch config .-> CFG["config-service<br/>Config Server · :9999"]
    CFG -. reads .-> REPO[("config-repo/")]
```

| Module | Role | Port | Main dependencies |
|---|---|---|---|
| `discovery-service` | Service registry | 8761 | Eureka Server |
| `config-service` | Centralised configuration, served from `config-repo/` | 9999 | Spring Cloud Config Server |
| `gateway` | Single entry point. Routes are created dynamically from the Eureka registry, and CORS is opened for the Angular app | 8888 | Spring Cloud Gateway, Eureka Client |
| `customer-service` | Customers (CRUD exposed with Spring Data REST) | 8081 | JPA, H2, Data REST, Config Client |
| `inventory-service` | Products and stock (CRUD exposed with Spring Data REST) | 8082 | JPA, H2, Data REST, Config Client |
| `billing-service` | Bills and bill lines. It enriches each bill with customer and product data fetched from the other services | 8083 | JPA, H2, OpenFeign, HATEOAS, Config Client |
| `ecom-web-app` | Front end: products, customers, a customer's orders, order details | 4200 | Angular 17, Bootstrap 5 |

## What the project demonstrates

- **Service discovery.** Every service registers in Eureka, and calls go through logical names (`lb://CUSTOMER-SERVICE`) rather than fixed addresses.
- **Dynamic routing.** The gateway builds its routes from the registry with `DiscoveryClientRouteDefinitionLocator`, so each service is reachable at `http://localhost:8888/<SERVICE-NAME>/...`.
- **Centralised configuration.** Properties are kept per service and per profile (`dev`, `prod`) in `config-repo/`. Shared parameters live in `application.properties`, and `@RefreshScope` with `@ConfigurationProperties` lets values be reloaded at runtime through Actuator.
- **Inter-service communication.** `billing-service` uses declarative OpenFeign clients to fetch customers and products, then computes line amounts (price × quantity × (1 − discount)) and bill totals.
- **REST exposure.** Spring Data REST serves repositories directly. A projection (`fullBill`) and a search endpoint (`byCustomerId`) are on `/bills`.

## Main endpoints (through the gateway)

| Method | URL | Description |
|---|---|---|
| GET | `/CUSTOMER-SERVICE/customers` | List customers |
| GET | `/INVENTORY-SERVICE/products` | List products |
| GET | `/BILLING-SERVICE/bill/all` | All bills, with customer and products attached |
| GET | `/BILLING-SERVICE/bill/{id}` | One full bill |
| GET | `/BILLING-SERVICE/bill/byCustomerId/{id}` | Bills of one customer |
| GET | `/BILLING-SERVICE/bills/search/byCustomerId?customerid={id}` | Same search through Spring Data REST |
| GET | `/CUSTOMER-SERVICE/testConfig1` · `/testConfig2` | Show the values received from the config server |

## Running locally

Requirements: JDK 21, Maven (the wrapper `mvnw` is included in each module), Node.js and the Angular CLI 17.

Start the services in this order, each in its own terminal:

```bash
cd discovery-service && ./mvnw spring-boot:run   # 1. http://localhost:8761
cd config-service    && ./mvnw spring-boot:run   # 2.
cd customer-service  && ./mvnw spring-boot:run   # 3.
cd inventory-service && ./mvnw spring-boot:run   # 4.
cd billing-service   && ./mvnw spring-boot:run   # 5. needs 3 and 4 running: it creates a sample bill at startup
cd gateway           && ./mvnw spring-boot:run   # 6. http://localhost:8888
cd ecom-web-app && npm install && ng serve       # 7. http://localhost:4200
```

The databases are in-memory H2 and are filled with sample data at startup: 3 customers, 3 products and 1 bill for customer 1.

## Possible improvements

- Persistent database (PostgreSQL) and one `docker-compose.yml` to start the whole stack
- Resilience on Feign calls (Resilience4j circuit breaker and fallbacks)
- Securing the gateway with OAuth2 / JWT (Keycloak)
- Integration tests per service

## Author

**Zakaria Guendouz**, [github.com/ZKR8000](https://github.com/ZKR8000)

---

### Résumé en français

Back-office e-commerce découpé en microservices Spring Boot :
- clients, produits et facturation, chacun dans son service ;
- découverte de services (Eureka), configuration centralisée (Config Server) et passerelle unique (Spring Cloud Gateway) ;
- communication entre services avec OpenFeign ;
- front-end Angular 17.

Projet académique réalisé à l'EMSI.
