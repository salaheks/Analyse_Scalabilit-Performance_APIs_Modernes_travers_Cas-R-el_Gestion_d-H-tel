# Analyse de la Scalabilité et de la Performance des APIs Modernes

Ce projet propose une étude comparative approfondie des architectures d'API modernes (**REST, SOAP, GraphQL, gRPC**) à travers un cas d'utilisation réel de gestion hôtelière. L'objectif est d'analyser les compromis en termes de performance, de complexité d'implémentation et de scalabilité.

## � Vue d'ensemble

Le système implémente un noyau fonctionnel identique (gestion des chambres, clients, réservations) exposé via quatre interfaces différentes :

1.  **REST API** : Architecture standard et mature.
2.  **SOAP API** : Protocole robuste basé sur XML.
3.  **GraphQL API** : Requêtage de données flexible et efficace.
4.  **gRPC API** : Communication haute performance inter-services.

Le projet inclut également une stack complète d'observabilité (Monitoring & Tracing) et des scripts de tests de charge.

## 🛠 Technologies

*   **Langages** : Java 21, JavaScript (Node.js)
*   **Frameworks** : Spring Boot 3.3 (REST, SOAP, gRPC), Apollo Server (GraphQL)
*   **Base de Données** : PostgreSQL
*   **Conteneurisation** : Docker, Docker Compose
*   **Monitoring** : Prometheus, Grafana, Jaeger
*   **Tests de Charge** : k6, Locust

## 📦 Structure du Projet

*   `common/` : Modèles de données et logiques partagés (Java).
*   `rest-api/` : Implémentation de l'API REST (Spring Boot).
*   `soap-api/` : Implémentation du service SOAP (Spring Web Services).
*   `graphql-api/` : Implémentation de l'API GraphQL (Node.js).
*   `grpc-api/` : Implémentation du service gRPC (Spring Boot + Protobuf).
*   `monitoring/` : Configuration de l'infrastructure de surveillance.
*   `scripts/` : Scripts pour les tests de performance (Load Testing).

## 📋 Prérequis

*   **Docker** et **Docker Compose** (Recommandé pour lancer tout l'environnement)
*   *Optionnel pour le développement local :*
    *   Java JDK 21
    *   Maven 3.x
    *   Node.js 18+

## ⚡ Installation et Démarrage

### 1. Démarrer les APIs et la Base de Données
La méthode la plus simple est d'utiliser Docker Compose pour orchestrer tous les services.

```bash
docker-compose up --build -d
```
*Cela démarrera PostgreSQL, ainsi que les 4 services API.*

### 2. Démarrer la Stack de Monitoring (Optionnel)
Pour visualiser les métriques et les traces distribuées :

```bash
docker-compose -f docker-compose-monitoring.yml up -d
```

## 🔌 Accès aux Services

Une fois les conteneurs démarrés, vous pouvez accéder aux différentes interfaces :

| Service | Protocole | Port | URL d'accès / Documentation |
|---------|-----------|------|-----------------------------|
| **REST API** | HTTP/JSON | `8080` | [Swagger UI](http://localhost:8080/swagger-ui.html) |
| **SOAP API** | XML/HTTP | `8081` | [WSDL](http://localhost:8081/ws/hotels.wsdl) |
| **GraphQL API**| GraphQL | `4000` | [Apollo Playground](http://localhost:4000) |
| **gRPC API** | HTTP/2 | `9090` | Accessible via client gRPC (ex: Postman ou BloomRPC) |
| **Grafana** | Dashboard | `3000` | [http://localhost:3000](http://localhost:3000) (Login: `admin` / `admin`) |
| **Prometheus**| Metrics | `9091` | [http://localhost:9091](http://localhost:9091) |
| **Jaeger** | Tracing | `16686`| [http://localhost:16686](http://localhost:16686) |

## 🧪 Tests de Performance

Le dossier `scripts/` contient des scénarios de test pour **k6** et **Locust**.

Exemple pour lancer un test de charge sur l'API REST avec k6 :

```bash
# Assurez-vous d'avoir k6 installé
k6 run scripts/k6-rest-test.js
```

---
*Projet conçu pour l'analyse de scalabilité et de performance.*
