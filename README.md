# Banking services with Spring Cloud

A Java 17 exercise in service discovery and failure handling. An account stores a customer reference. The account API uses OpenFeign to fetch customer details from a separate service.

```mermaid
flowchart LR
  Client --> Gateway
  Gateway --> Accounts
  Gateway --> Customers
  Accounts -->|Feign| Customers
  Gateway -. discovery .-> Eureka
```

## Run locally

Use JDK 17 and a separate terminal for each module. From each directory run `./mvnw spring-boot:run` (Windows `.\mvnw.cmd spring-boot:run`). Use `mvn spring-boot:run` with a local Maven installation if needed.

| Start order | Module | Default port |
| --- | --- | --- |
| 1 | [Config](config-service/) | 8888 |
| 2 | [Discovery](discovery-service/) | 8761 |
| 3 | [Customers](customer-service/) | 8084 |
| 4 | [Accounts](account-service/) | 8083 |
| 5 | [Gateway](gateway-service/) | 9999 |

The config server reads an [external repository](https://github.com/jeouit/mas-bank-config). Check its availability and settings before starting. Override `SPRING_CLOUD_CONFIG_SERVER_GIT_URI` to use your own configuration. Gateway routing depends on the active configuration.

## Check the services directly

```sh
curl http://localhost:8084/customers
curl http://localhost:8083/api/accounts
```

Open [Eureka](http://localhost:8761) to check registration. Read `CustomerRestClient` in the account service to inspect the circuit breaker. Its fallback returns a placeholder customer for an individual lookup and an empty list for a collection. Consumers should distinguish these cases from genuine customer records.
