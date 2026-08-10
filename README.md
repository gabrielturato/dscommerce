# DSCommerce

![Java](https://img.shields.io/badge/Java-21-red)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![Kafka](https://img.shields.io/badge/Apache-Kafka-black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue)
![Docker](https://img.shields.io/badge/Docker-Compose-blue)
![JWT](https://img.shields.io/badge/Auth-JWT-orange)

A modern e-commerce backend built with Java 21, Spring Boot, Apache Kafka, PostgreSQL, Docker, and JWT Authentication.

The project was designed not only as an e-commerce API but also as a learning platform for modern backend development concepts, including event-driven architecture, authentication, containerization, and cloud-ready applications.

## Table of Contents
- [Features](#secao-features)
- [Architecture](#secao-architecture)
- [Technologies](#secao-technologies)
- [Project Structure](#secao-project-structure)
- [Package Overview](#secao-package-overview)
- [Docker Environment](#secao-docker-environment)
- [Prerequisites](#secao-prerequisites)
- [Running the Project](#secao-running-project)
- [API Documentation](#secao-api-documentation)
- [License](#secao-license)

## <a id="secao-features"> Features </a>
- RESTful API
- JWT Authentication
- Role-Based Authorization
- Product Catalog
- Categories
- Orders
- Payment Integration via Kafka
- OpenAPI / Swagger Documentation
- Dockerized Development Environment

## <a id="secao-architecture"> Architecture  </a>

```mermaid
flowchart TB

    Client["👤 Cliente"]

    subgraph Docker["Infraestrutura Docker"]
        Kafka["Apache Kafka"]
        KafkaUI["Kafka UI"]
        PostgreSQL[("PostgreSQL")]
    end

    subgraph Spring["Spring Boot (Java 21)"]

        Security["Spring Security + JWT"]

        Controller["REST Controllers"]

        Service["Services"]

        Producer["Kafka Producer"]

        Consumer["Kafka Consumer"]

        Repository["Repositories"]

    end

    Client -->|HTTP + JWT| Security

    Security --> Controller

    Controller --> Service

    Service --> Repository

    Repository --> PostgreSQL

    Service --> Producer

    Producer -->|Eventos| Kafka

    Kafka -->|Eventos| Consumer

    Consumer --> Service

    KafkaUI -.->|Gerencia tópicos| Kafka
```

## <a id="secao-technologies"> Technologies </a>

| Category      | Technology                  |
| ------------- | --------------------------- |
| Language      | Java 21                     |
| Framework     | Spring Boot                 |
| Security      | Spring Security + JWT       |
| Database      | PostgreSQL                  |
| ORM           | Spring Data JPA / Hibernate |
| Messaging     | Apache Kafka                |
| Documentation | OpenAPI / Swagger           |
| Containers    | Docker & Docker Compose     |
| Build Tool    | Maven                       |

## <a id="secao-project-structure"> Project Structure </a>

```text
src
├── config
├── controllers
├── dto
├── entities
├── repositories
├── services
├── security
└── exceptions
```

## <a id="secao-package-overview"> Package Overview </a>

| Package      | Responsibility                         |
| ------------ | -------------------------------------- |
| config       | Application and Security configuration |
| controllers  | REST endpoints                         |
| services     | Business logic                         |
| repositories | Database access                        |
| dto          | API request/response objects           |
| entities     | JPA entities                           |
| exceptions   | Global exception handling              |
| security     | JWT and OAuth2 configuration           |

## <a id="secao-docker-environment"> Docker Environment </a>

Services currently available:

- PostgreSQL
- Apache Kafka (KRaft Mode)
- Kafka UI

The Spring Boot application currently runs locally, while infrastructure services are managed through Docker Compose.

## <a id="secao-prerequisites"> Prerequisites </a>

Before running the project, make sure the following tools are installed:

- Java 21
- Maven 3.9+
- Docker
- Docker Compose

## <a id="secao-running-project"> Running the Project </a>

``` bash
git clone ...

cd dscommerce

docker compose up -d

./mvnw spring-boot:run

```

## <a id="secao-api-documentation"> API Documentation </a>

```text
http://localhost:8080/swagger-ui/index.html
```

## <a id="secao-license"> License </a>

This project was developed for educational purposes and backend engineering practice.
