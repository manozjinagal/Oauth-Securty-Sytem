# OAuth 2.0 Security System

A **Spring Boot** project that acts as both an **OAuth 2.0 authorization server** and a **resource server**. It shows how to protect a REST API with access tokens and fine-grained, permission-based access control.

Built as *Minor Project 2* at NIT Kurukshetra. The code is in the [`Minor Project 2`](Minor%20Project%202) folder.

## What it does

- Issues OAuth 2.0 access tokens and refresh tokens
- Supports the `password`, `authorization_code`, `refresh_token` and `implicit` grant types
- Stores OAuth clients, tokens and users in the database (JDBC token store)
- Protects service methods with `@PreAuthorize`, based on each user's authorities (for example `COMPANY_READ` or `COMPANY_CREATE`)
- Hashes passwords and client secrets with BCrypt
- Manages the database schema with Flyway migrations

## Tech stack

- Java 8
- Spring Boot 1.5.9, Spring Security OAuth2
- Spring Data JPA and Hibernate
- H2 (default), PostgreSQL driver also included
- Flyway
- Maven

## Getting started

```bash
cd "Minor Project 2"
mvn spring-boot:run
```

The H2 database console is at `http://localhost:8080/h2`.

### Get an access token

```bash
curl -X POST http://localhost:8080/oauth/access_token \
  -u spring-security-oauth2-read-write-client:spring-security-oauth2-read-write-client-password1234 \
  -d grant_type=password -d username=admin -d password=admin1234
```

## Demo data

The Flyway migrations load these sample accounts. They are for local testing only.

| Username | Password | Access |
|----------|----------|--------|
| `admin` | `admin1234` | All authorities |
| `reader` | `reader1234` | Read only |
| `modifier` | `modifier1234` | Update only |
| `reader2` | `reader1234` | Limited |

| OAuth client | Scope |
|--------------|-------|
| `spring-security-oauth2-read-client` | `read` |
| `spring-security-oauth2-read-write-client` | `read`, `write` |

Tokens last 3 hours, and refresh tokens last 30 days.

## Project structure

```
Minor Project 2/src/main/java/com/NITKKR/oauth2/project/
├── config/server/      authorization server, resource server and security setup
├── config/encryption/  password encoders
├── model/              JPA entities (Address, User, Authority)
├── repository/         data access
└── service/            business logic protected by @PreAuthorize
```
