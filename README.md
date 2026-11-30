# TicketFlow — Plateforme Microservices Distribuée

Projet complet d'architecture microservices d'entreprise avec Spring Boot, Spring Cloud, Netflix Eureka, OpenFeign, Resilience4j et Apache Kafka (KRaft).

---

## 🏛️ Architecture Globale du Projet

```mermaid
flowchart TD
    Client["Client / Postman / cURL"] -->|HTTP / :8082| Gateway["API Gateway (Spring Cloud Gateway)"]
    Gateway -->|Routage dynamique lb://| Eureka["Discovery Server (Eureka :8761)"]
    ConfigServer["Config Server (:8888)"] -.->|Configuration centralisée| Gateway
    ConfigServer -.->|Configuration centralisée| CustomerService["customer-service (:8081)"]
    ConfigServer -.->|Configuration centralisée| EventService["event-service (:8084)"]
    ConfigServer -.->|Configuration centralisée| BookingService["booking-service (:8083)"]

    Gateway -->|Routage lb://customer-service| CustomerService
    Gateway -->|Routage lb://event-service| EventService
    Gateway -->|Routage lb://booking-service| BookingService

    CustomerService -->|Enregistrement| Eureka
    EventService -->|Enregistrement| Eureka
    BookingService -->|Enregistrement| Eureka

    BookingService -->|OpenFeign + Resilience4j| EventService

    BookingService -.->|Événements Kafka| KafkaBroker["Kafka Broker KRaft (:9092)"]
    KafkaBroker -.->|Consommation| NotificationService["Notification / Analytics Services"]
```

---

## 📦 Modules du Projet

| Module | Rôle | Port | Technologies Clés |
| :--- | :--- | :--- | :--- |
| `services/config-server` | Serveur de configuration centralisé (Git / local) | `8888` | Spring Cloud Config Server |
| `services/discovery-server`| Registre de découverte de services | `8761` | Netflix Eureka Server |
| `services/api-gateway` | Passerelle applicative et point d'entrée unique | `8082` | Spring Cloud Gateway WebFlux |
| `services/customer-service`| Gestion des clients | `8081` | Spring Data JPA, Actuator, @RefreshScope |
| `services/event-service` | Catalogue des événements et billetterie | `8084` | Spring Data JPA, Eureka Client |
| `services/booking-service`| Gestion des réservations et inventaire des places | `8083` | Spring Data JPA, OpenFeign, Resilience4j |
| `kafka-tp` | Broker Kafka autonome en mode KRaft | `9092` | Apache Kafka 4.0.0, Docker Compose |

---

## 🚀 Guide de Démarrage Rapide

### 1. Prérequis
- Java 17+ (JDK 17 OpenJDK)
- Apache Maven 3.9+ (ou `./mvnw`)
- Docker Desktop opérationnel

### 2. Ordre de démarrage des services
1. **Config Server** (Port 8888) :
   ```bash
   ./mvnw -pl services/config-server spring-boot:run
   ```
2. **Discovery Server (Eureka)** (Port 8761) :
   ```bash
   ./mvnw -pl services/discovery-server spring-boot:run
   ```
3. **Event Service** (Port 8084) :
   ```bash
   ./mvnw -pl services/event-service spring-boot:run
   ```
4. **Customer Service** (Port 8081) :
   ```bash
   ./mvnw -pl services/customer-service spring-boot:run
   ```
5. **Booking Service** (Port 8083) :
   ```bash
   ./mvnw -pl services/booking-service spring-boot:run
   ```
6. **API Gateway** (Port 8082) :
   ```bash
   ./mvnw -pl services/api-gateway spring-boot:run
   ```

### 3. Kafka avec Docker Compose (TP6)
```bash
cd kafka-tp
docker compose up -d
```

---

## 🛠️ Synthèse des Travaux Pratiques

- **TP1 — API Gateway** : Mise en place d'un reverse proxy Spring Cloud Gateway WebFlux avec routage statique, filtres de réponse (`X-Served-By: api-gateway`), et endpoints Actuator.
- **TP2 — Eureka Discovery Server** : Enregistrement automatique des microservices, élimination des adresses en dur via le préfixe `lb://` et équilibrage de charge côté client.
- **TP3 — Config Server & Hot Reload** : Centralisation de la configuration applicative via Git / repo dédié, rechargement à chaud sans redémarrage (`POST /actuator/refresh` avec `@RefreshScope`).
- **TP4 — Communication Inter-Services avec OpenFeign** : Déclaration déclarative d'interfaces HTTP Java (`EventClient`) pour interroger `event-service` via découverte dynamique Eureka sans passer par la Gateway.
- **TP5 — Tolérance aux pannes avec Resilience4j Circuit Breaker** : Protection des appels Feign avec disjoncteur (CLOSED, OPEN, HALF-OPEN), seuils d'échec (50%), élimination des 404 du taux d'échec, fail-fast HTTP 503 immédiat.
- **TP6 — Apache Kafka CLI (KRaft)** : Déploiement Kafka sans ZooKeeper sous Docker, partitionnement par clé (`bookingId`), gestion des groupes de consommateurs, offset commit, lag monitoring, et rétention de données.
