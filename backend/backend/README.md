# Gift Radar API

![badge0](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![badge1](https://img.shields.io/badge/Spring_Boot-3-6db33f?logo=springboot&logoColor=white)
![badge2](https://img.shields.io/badge/Maven-3.9-c71a36?logo=apachemaven&logoColor=white)

## Overview
RESTful API for managing gift ideas.

## Tech Stack
- Java 21
- Spring Boot 3.4
- Maven

## Getting Started
1. Ensure JDK 21 is installed.
2. Run `./mvnw spring-boot:run`.
3. API available at `http://localhost:8080/api/gifts`.

## API Reference
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | /api/gifts | List all gifts |
| GET | /api/gifts/{id} | Get gift by ID |
| POST | /api/gifts | Create new gift |
| DELETE | /api/gifts/{id} | Remove gift |
| GET | /api/gifts/analytics | Get summary stats |

## Author
Built by [@Edx0n](https://github.com/Edx0n)