# Order Fulfillment Platform

Event-driven e-commerce backend that simulates the lifecycle of an order — from creation, through stock reservation and payment authorization, to customer notification — using asynchronous communication between microservices.

Personal project built to practice microservices architecture, event-driven communication and reliable messaging patterns.

## Architecture

```mermaid
flowchart LR
    Client([Client]) --> GW[API Gateway<br/>JWT validation]
    GW -->|/auth| USR[User Service]
    GW -->|/api/v1/orders| ORD[Order Service]
    GW -->|/api/v1/products| INV[Inventory Service]
    GW -->|/api/v1/payments| PAY[Payment Service]

    ORD -- order.created --> K{{Apache Kafka}}
    K -- order.created --> INV
    INV -- stock.reserved / stock.rejected --> K
    K -- stock.reserved --> PAY
    PAY -- payment.authorized / payment.failed --> K
    K --> NOT[Notification Service]
```

### Order flow

1. **Order Service** saves the order and emits `ORDER_CREATED`
2. **Inventory Service** checks availability and emits `STOCK_RESERVED` or `STOCK_REJECTED`
3. **Payment Service** authorizes the payment (mock) and emits `PAYMENT_AUTHORIZED` or `PAYMENT_FAILED`
4. **Notification Service** reacts to the final outcome and notifies the customer (mock)

## Key patterns

- **Transactional Outbox** — events are written to an outbox table in the same transaction as the business data, then published to Kafka by a scheduled poller: no event is lost if Kafka is temporarily unavailable
- **Event-driven choreography** — services react to each other's events, with no direct synchronous calls between them
- **Idempotent consumer** — Payment Service skips already processed orders to prevent double charges
- **Database per service** — each service owns its own PostgreSQL schema, versioned with Flyway
- **API Gateway + JWT** — single entry point; tokens issued by User Service and validated at the gateway

## Services

| Repository | Responsibility |
|---|---|
| [api-gateway](https://github.com/order-fulfillment-platform/api-gateway) | Single entry point, routing and JWT validation |
| [user-service](https://github.com/order-fulfillment-platform/user-service) | User registration and login, JWT issuing |
| [order-service](https://github.com/order-fulfillment-platform/order-service) | Order creation and lifecycle |
| [inventory-service](https://github.com/order-fulfillment-platform/inventory-service) | Product catalog and stock reservation |
| [payment-service](https://github.com/order-fulfillment-platform/payment-service) | Payment authorization (mock) |
| [notification-service](https://github.com/order-fulfillment-platform/notification-service) | Customer notifications (mock) |
| [infrastructure](https://github.com/order-fulfillment-platform/infrastructure) | Docker Compose and Kubernetes manifests, Prometheus and Grafana |

## Tech stack

| Area | Technologies |
|---|---|
| Language & framework | Java 21, Spring Boot 3, Spring Cloud Gateway, Spring Security, Spring Data JPA |
| Messaging | Apache Kafka |
| Database | PostgreSQL, Flyway |
| Testing | JUnit 5, Testcontainers, Spring Kafka Test, Awaitility |
| DevOps | Docker, Docker Compose, Kubernetes (Minikube), GitHub Actions |
| Observability | Spring Boot Actuator, Micrometer, Prometheus, Grafana |

## Getting started

Setup instructions for Docker Compose and Kubernetes are in the [infrastructure](https://github.com/order-fulfillment-platform/infrastructure) repository.

## Roadmap

- Order status update (`CONFIRMED` / `CANCELLED`) based on the saga outcome
- Compensating actions: release reserved stock when payment fails
- Dead letter topic for events that fail processing

---

**Author:** Eros Burelli — [LinkedIn](https://www.linkedin.com/in/eros-burelli-a458b1145/)
