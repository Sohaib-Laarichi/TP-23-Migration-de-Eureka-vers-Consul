# 🔄 TP-23: Migration de Eureka vers Consul

**Système de Gestion de Voitures et Clients avec Architecture Microservices**

Ce projet démontre la **migration d'un système de découverte de services de Netflix Eureka vers HashiCorp Consul** dans une architecture microservices Spring Boot. Il illustre comment faire évoluer l'infrastructure de service discovery tout en maintenant les fonctionnalités métier.

## 🎯 Objectif du TP

Migrer une architecture microservices utilisant **Eureka** comme service registry vers **Consul** pour la découverte de services, tout en préservant:
- ✅ La communication inter-services
- ✅ Le routage via API Gateway
- ✅ La persistence des données
- ✅ Le monitoring des services

## 📋 Table of Contents

- [Objectif du TP](#objectif-du-tp)
- [Architecture Overview](#architecture-overview)
- [Migration: Eureka → Consul](#migration-eureka--consul)
- [Technologies Used](#technologies-used)
- [Microservices](#microservices)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Service Discovery](#service-discovery)
- [Screenshots](#screenshots)

---

## 🏗️ Architecture Overview

### Architecture Après Migration (Consul)

Ce projet implémente une architecture microservices avec les composants suivants:

```
┌─────────────────┐
│   Consul UI     │  (Service Registry - Port 8500)
│  (Discovery)    │
└────────┬────────┘
         │
    ┌────┴────┬─────────────┬──────────┐
    │         │             │          │
┌───▼───┐ ┌──▼──────┐ ┌────▼─────┐ ┌──▼────────┐
│ Eureka│ │ Gateway │ │  Client  │ │    Car    │
│Server │ │ (8888)  │ │  Service │ │  Service  │
│(8761) │ │         │ │  (8081)  │ │  (8082)   │
└───────┘ └─────────┘ └──────────┘ └───────────┘
                           │             │
                      ┌────▼─────┐  ┌───▼────┐
                      │  MySQL   │  │ MySQL  │
                      │ ClientDB │  │ CarDB  │
                      └──────────┘  └────────┘
```

### Architecture Highlights

- **Service Discovery**: Consul pour l'enregistrement et la découverte de services
- **API Gateway**: Spring Cloud Gateway pour le routage et l'équilibrage de charge
- **Service Registry**: Eureka Server (conservé pour démonstration de la migration)
- **Database**: Bases de données MySQL (séparées par microservice)
- **Communication Inter-services**: RestTemplate pour communication synchrone via Gateway
- **Monitoring**: Spring Boot Actuator pour les health checks

---

## 🔄 Migration: Eureka → Consul

### Pourquoi migrer vers Consul?

| Critère | Eureka | Consul | Avantage Consul |
|---------|--------|--------|----------------|
| **Type** | Service Registry uniquement | Service Mesh complet | ✅ Plus de fonctionnalités |
| **Health Checks** | Basiques | Avancés (HTTP, TCP, Scripts) | ✅ Plus flexible |
| **Configuration** | Nécessite Config Server | Intégré (KV Store) | ✅ Solution tout-en-un |
| **Service Mesh** | Non supporté | Supporté nativement | ✅ Features modernes |
| **Multi-Datacenter** | Complexe | Natif | ✅ Plus simple |
| **Maintenance** | Netflix (moins actif) | HashiCorp (très actif) | ✅ Support actif |

### Changements effectués lors de la migration

#### 1️⃣ **Dépendances Maven**

**Avant (Eureka)**:
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

**Après (Consul)**:
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-consul-discovery</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

#### 2️⃣ **Configuration (application.yml)**

**Avant (Eureka)**:
```yaml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    prefer-ip-address: true
```

**Après (Consul)**:
```yaml
spring:
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        service-name: ${spring.application.name}
        
management:
  endpoints:
    web:
      exposure:
        include: health,info
  endpoint:
    health:
      show-details: always
```

#### 3️⃣ **Annotations Spring Boot**

**Aucun changement nécessaire!** 
- Les annotations `@EnableDiscoveryClient` fonctionnent avec les deux
- Spring Boot détecte automatiquement Consul via les dépendances

#### 4️⃣ **Gateway Routing**

**Avant (Eureka)**:
```yaml
spring:
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true
          lower-case-service-id: true
```

**Après (Consul)**: Configuration identique, mais résolution via Consul au lieu d'Eureka

#### 5️⃣ **Inter-Service Communication**

Le code métier reste **identique**! Le RestTemplate utilise toujours le nom du service:
```java
// Fonctionne avec Eureka ET Consul
restTemplate.getForObject("http://SERVICE-CLIENT/api/client/1", Client.class);
```

### Résultat de la migration

✅ **Services migrés vers Consul**:
- Gateway Service (SERVICE-GATEWAY)
- Client Service (SERVICE-CLIENT)
- Car Service (SERVICE-CAR)

⚠️ **Conservé pour référence**:
- Eureka Server (port 8761) - Peut être supprimé si souhaité

---

## 🛠️ Technologies Used

| Technology | Version | Purpose |
|------------|---------|---------|
| **Java** | 17 | Programming Language |
| **Spring Boot** | 3.2.0 | Application Framework |
| **Spring Cloud** | 2023.0.0 | Microservices Framework |
| **Spring Cloud Gateway** | - | API Gateway |
| **Consul** | - | Service Discovery |
| **Netflix Eureka** | - | Service Registry |
| **Spring Data JPA** | - | Data Persistence |
| **MySQL** | 8.x | Relational Database |
| **Lombok** | - | Boilerplate Code Reduction |
| **Maven** | - | Build Tool |
| **Spring Boot Actuator** | - | Monitoring & Health Checks |

---

## 🎯 Microservices

### 1. 🗂️ Eureka Server (`server_eureka`) - ⚠️ LEGACY

**Port**: `8761`

Serveur d'enregistrement de services utilisant Netflix Eureka - **conservé uniquement pour démonstration de la migration**.

> **Note**: Dans ce TP, Eureka Server n'est **plus utilisé** par les services applicatifs. Tous les services (Gateway, Client, Car) sont maintenant enregistrés dans **Consul**. Eureka est conservé pour montrer l'ancienne architecture.

**Fonctionnalités**:
- ✅ Service registration and discovery (méthode legacy)
- ✅ Dashboard UI disponible à `http://localhost:8761`
- ⚠️ Mode standalone (pas d'enregistrement avec d'autres instances Eureka)
- ❌ **Non utilisé par les microservices** (migrés vers Consul)

**Configuration**:
```yaml
server.port: 8761
eureka.client.register-with-eureka: false
eureka.client.fetch-registry: false
```

**Statut**: 
- 🔴 **Deprecated** dans ce projet
- ✅ Peut être démarré pour comparaison
- 💡 Peut être complètement supprimé si migration terminée

---

### 2. 🌐 Gateway Service (`gateway`) - ✅ MIGRÉ VERS CONSUL

**Port**: `8888`

API Gateway utilisant Spring Cloud Gateway pour router les requêtes vers les microservices. **Utilise maintenant Consul pour la découverte de services.**

**Fonctionnalités**:
- ✅ Load balancing avec découverte Consul
- ✅ Gestion des routes pour les services Client et Car
- ✅ Monitoring via Actuator
- ✅ Routage dynamique des services

**Routes**:
- `/client/**` → `SERVICE-CLIENT` (Port 8081)
- `/car/**` → `SERVICE-CAR` (Port 8082)

**Configuration**:
```yaml
spring.cloud.consul.host: localhost
spring.cloud.consul.port: 8500
spring.cloud.gateway.discovery.locator.enabled: true
```

**Endpoints**:
- Gateway: `http://localhost:8888`
- Health: `http://localhost:8888/actuator/health`

---

### 3. 👥 Client Service (`client`) - ✅ MIGRÉ VERS CONSUL

**Port**: `8081`  
**Service Name**: `SERVICE-CLIENT`

Gère les informations des clients avec opérations CRUD. **Enregistré dans Consul.**

**Fonctionnalités**:
- ✅ Gestion des clients (Create, Read, Update, Delete)
- ✅ Persistence dans base de données MySQL
- ✅ **Enregistrement Consul** (anciennement Eureka)
- ✅ Endpoints REST API
- ✅ Health monitoring avec Actuator

**Base de données**: `Micro_ClientDB` (MySQL)

**Modèle Entité**:
```java
Client {
  Long id;
  String nom;
  Float age;
}
```

**Technologies**:
- Spring Data JPA
- Spring Data REST
- MySQL Connector
- Lombok
- Spring Boot Actuator
- **Spring Cloud Consul Discovery**

---

### 4. 🚙 Car Service (`car`) - ✅ MIGRÉ VERS CONSUL

**Port**: `8082`  
**Service Name**: `SERVICE-CAR`

Gère les informations des voitures avec relation client. **Enregistré dans Consul.**

**Fonctionnalités**:
- ✅ Gestion des voitures (Create, Read, Update, Delete)
- ✅ Récupération des informations client via RestTemplate
- ✅ Persistence dans base de données MySQL
- ✅ **Enregistrement Consul** (anciennement Eureka)
- ✅ Modèle de réponse combiné Car + Client

**Database**: `carservicedb` (MySQL)

**Entity Model**:
```java
Car {
  Long id;
  String brand;
  String model;
  String matricule;
  Long client_id;
}
```

**Response Model**:
```java
CarResponse {
  Long id;
  String brand;
  String model;
  String matricule;
  Client client;  // Fetched from Client Service
}
```

**Technologies**:
- Spring Data JPA
- Spring Data REST
- MySQL Connector
- Lombok
- RestTemplate for inter-service communication
- Spring Boot Actuator

---

## 📋 Prerequisites

Before running the application, ensure you have:

- ✅ **Java 17** or higher installed
- ✅ **Maven 3.6+** installed
- ✅ **MySQL 8.0+** running on `localhost:3306`
- ✅ **Consul** running on `localhost:8500`
- ✅ MySQL root user access (or update credentials in configuration files)

---

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
cd c:\Users\Dark\Desktop\5iir\TP-23
```

### 2. Configure MySQL Databases

Create the required databases:

```sql
CREATE DATABASE IF NOT EXISTS Micro_ClientDB;
CREATE DATABASE IF NOT EXISTS carservicedb;
```

**Note**: The databases will be auto-created if `createDatabaseIfNotExist=true` is set in the connection URL.

### 3. Update Database Credentials (if needed)

Edit the `application.yml` files in each service if your MySQL credentials differ:

- `client/src/main/resources/application.yml`
- `car/src/main/resources/application.yml`

```yaml
spring:
  datasource:
    username: root      # Update if needed
    password:           # Add password if needed
```

### 4. Install Consul

**Windows**:
```bash
# Download Consul from https://www.consul.io/downloads
# Extract and run
consul agent -dev
```

Consul UI will be available at: `http://localhost:8500`

### 5. Build All Services

```bash
# Build all services
cd server_eureka
mvn clean install

cd ../gateway
mvn clean install

cd ../client
mvn clean install

cd ../car
mvn clean install
```

---

## 🚀 Running the Application

Start the services in the following order:

### 1. Start Consul (if not already running)

```bash
consul agent -dev
```

### 2. Start Eureka Server

```bash
cd server_eureka
mvn spring-boot:run
```

Wait for Eureka to fully start, then access: `http://localhost:8761`

### 3. Start Client Service

```bash
cd client
mvn spring-boot:run
```

### 4. Start Car Service

```bash
cd car
mvn spring-boot:run
```

### 5. Start Gateway Service

```bash
cd gateway
mvn spring-boot:run
```

### ✅ Verify Services

Check Consul UI at `http://localhost:8500` to verify all services are registered:
- ✅ SERVICE-CLIENT
- ✅ SERVICE-CAR
- ✅ SERVICE-GATEWAY

---

## 📡 API Endpoints

### Client Service APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `http://localhost:8888/client/api/client` | Get all clients |
| GET | `http://localhost:8888/client/api/client/{id}` | Get client by ID |
| POST | `http://localhost:8888/client/api/client` | Create new client |
| PUT | `http://localhost:8888/client/api/client/{id}` | Update client |
| DELETE | `http://localhost:8888/client/api/client/{id}` | Delete client |

**Direct Access** (bypassing Gateway):
- `http://localhost:8081/api/client`

### Car Service APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `http://localhost:8888/car/api/car` | Get all cars with client info |
| GET | `http://localhost:8888/car/api/car/{id}` | Get car by ID with client info |
| POST | `http://localhost:8888/car/api/car` | Create new car |
| PUT | `http://localhost:8888/car/api/car/{id}` | Update car |
| DELETE | `http://localhost:8888/car/api/car/{id}` | Delete car |

**Direct Access** (bypassing Gateway):
- `http://localhost:8082/api/car`

### Health Check Endpoints

| Service | Endpoint |
|---------|----------|
| Gateway | `http://localhost:8888/actuator/health` |
| Client | `http://localhost:8081/actuator/health` |
| Car | `http://localhost:8082/actuator/health` |
| Eureka | `http://localhost:8761/actuator/health` |

---

## 🔍 Service Discovery

### Consul UI

Access Consul Dashboard: **http://localhost:8500/**

You can verify:
- ✅ Number of service instances
- ✅ Health status (passing/warning/critical)
- ✅ Service addresses and ports
- ✅ Service tags and metadata

### Eureka Server

Access Eureka Dashboard: **http://localhost:8761**

Monitor registered applications and their instances.

---

## 📸 Screenshots

### Eureka Server Dashboard
![Eureka Server](https://github.com/user-attachments/assets/0253d65e-1ff3-422a-ae29-abb431d9301f)

### Consul UI - Service Registry
![Consul UI](https://github.com/user-attachments/assets/88e92249-c02c-4b8d-b6f0-7499751b00ac)

### SERVICE-GATEWAY Registration
![Gateway Service](https://github.com/user-attachments/assets/6612a5f4-85c4-473f-8862-dfbbf1305c26)

### SERVICE-CLIENT Registration
![Client Service](https://github.com/user-attachments/assets/6c24c99a-bae5-41ec-856e-1a68752d1696)

### SERVICE-CAR Registration
![Car Service](https://github.com/user-attachments/assets/c249b276-df23-4c68-9553-b92337578c25)

---

## 🔄 Inter-Service Communication

The **Car Service** communicates with the **Client Service** to fetch client information:

```java
// In CarService.java
private final String URL = "http://localhost:8888/SERVICE-CLIENT";

// Fetch client data via Gateway
Client client = restTemplate.getForObject(
    this.URL + "/api/client/" + car.getClient_id(), 
    Client.class
);
```

**Communication Flow**:
```
Car Service → Gateway (8888) → Client Service (8081) → Response
```

---

## 📁 Project Structure

```
TP-23/
├── server_eureka/          # Eureka Service Registry
│   ├── src/
│   └── pom.xml
├── gateway/                # API Gateway
│   ├── src/
│   └── pom.xml
├── client/                 # Client Microservice
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       └── resources/
│   │           └── application.yml
│   └── pom.xml
├── car/                    # Car Microservice
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       └── resources/
│   │           └── application.yml
│   └── pom.xml
└── README.md
```

---

## 🐛 Troubleshooting

### Services Not Registering with Consul

1. Ensure Consul is running: `consul agent -dev`
2. Check Consul UI at `http://localhost:8500`
3. Verify `spring.cloud.consul.host` and `port` in `application.yml`

### Database Connection Errors

1. Verify MySQL is running
2. Check database credentials in `application.yml`
3. Ensure databases exist or auto-create is enabled

### Gateway Not Routing Requests

1. Verify services are registered in Consul
2. Check service names match in Gateway routes configuration
3. Ensure Gateway started after other services

### Port Already in Use

Change the port in the respective `application.yml`:
```yaml
server:
  port: <new-port>
```

---

## 🎓 Learning Objectives

This project demonstrates:

- ✅ Microservices architecture design
- ✅ Service discovery with Consul
- ✅ API Gateway pattern implementation
- ✅ Inter-service communication
- ✅ Spring Cloud ecosystem
- ✅ Database per service pattern
- ✅ Health monitoring and actuator endpoints
- ✅ RESTful API design

---

## 📝 License

This is an educational project for learning microservices architecture.

---

## 👨‍💻 Author

**TP-23** - Microservices Architecture Project

---

## 🔗 Useful Links

- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [Consul Documentation](https://www.consul.io/docs)
- [Netflix Eureka](https://github.com/Netflix/eureka)
- [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)
