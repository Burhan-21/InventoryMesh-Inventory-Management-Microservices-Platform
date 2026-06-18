# InventoryMesh-Inventory-Management-Microservices-Platform



---

## Description

InventoryMesh is a distributed inventory management platform built using **Microservices Architecture**.

The system separates inventory, order, and product operations into independent services to improve scalability, maintainability, and service isolation.

The platform demonstrates modern backend development practices using **Spring Cloud**, **API Gateway**, and **Service Discovery** while managing inventory workflows across multiple services.

This project combines learning concepts with practical implementation of real-world microservices patterns.

---

## Services

### Inventory Service

Manages inventory records and product stock availability.

Features:

* Track inventory capacity
* Manage stock updates
* Validate product availability

---

### Order Service

Handles order processing and inventory coordination.

Features:

* Create orders
* Process inventory requests
* Manage order lifecycle

---

### Product Service

Manages product catalog operations.

Features:

* Add products
* Update product details
* Retrieve product information

---

## Microservices Components

### Discovery Server

Handles dynamic service registration and discovery using **Eureka**.

### API Gateway

Acts as a centralized gateway for routing requests across services.

---

## Tech Stack

### Backend

* Java
* Spring Boot
* Spring Security
* Spring Cloud
* Spring Data JPA

### Infrastructure

* Eureka Discovery Server
* API Gateway

### Databases

* MongoDB
* PostgreSQL

---

## Architecture

```plaintext id="4p9vbg"
Client
   ↓
API Gateway
   ↓
Discovery Server (Eureka)
   ↓
├── Product Service
├── Inventory Service
└── Order Service
```

---

## Preview

(Add screenshots here)

---

# How to Run the Project Locally

## 1. Clone Repository

```bash id="7aqzw6"
git clone https://github.com/your-username/inventorymesh.git
cd inventorymesh
```

---

## 2. Open Project in IDE

Open using:

* IntelliJ IDEA
* Eclipse

Then allow Maven to download dependencies.

---

## 3. Configure Databases

Update `application.properties` for each service.

### PostgreSQL

```properties id="8ayt1n"
spring.datasource.url=
spring.datasource.username=
spring.datasource.password=
```

### MongoDB

```properties id="t0tnl0"
spring.data.mongodb.uri=
```

---

## 4. Run Services

Start services in the following order:

```plaintext id="5ddwzt"
1. Discovery Server
2. API Gateway
3. Product Service
4. Inventory Service
5. Order Service
```

---

## 5. Access Application

```plaintext id="9ef2nq"
http://localhost:<gateway-port>
```

---

# Features

* Microservices Architecture
* Service Discovery
* API Gateway Routing
* Distributed Data Management
* Independent Service Deployment
* Scalable Backend Design

---

# Project Notes

This project is inspired by microservices concepts and extended with practical implementation patterns.

Future improvements:

* Docker & Docker Compose
* Centralized Configuration
* Monitoring & Logging
* CI/CD Pipeline
* Kubernetes Deployment
* Inter-service Communication Enhancements

---

# Disclaimer

This project is developed for educational, experimentation, and portfolio purposes.

Production deployment and infrastructure enhancements are planned in future versions.
