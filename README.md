# api-gateway

This microservice serves as the API Gateway for the Quiz Application, routing requests to respective microservices and handling cross-cutting concerns.

## Features

- Centralized routing and proxying
- Authentication, rate limiting (not implemented yet)
- Integrates with service-registry

## Tech Stack

- Java Spring Boot
- Spring Cloud Gateway (or Netflix Zuul)

## Getting Started

1. Build: `mvn clean install`
2. Run: `mvn spring-boot:run`
3. Service runs on default port (e.g., `8080`).

## Usage

- Routes requests to question-service, quiz-service, etc.
- Example: `/api/questions` → question-service

---