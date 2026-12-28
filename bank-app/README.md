# TP2 - Chapitre 2 Synthèse (MSA avec Spring Cloud)

Implémentation du TP **Développement d'une application respectant l'architecture MSA avec Spring Cloud** (Config, Gateway, Eureka, OpenFeign, Resilience4J).

## Structure

- `config-service` (8888) - Spring Cloud Config Server
- `discovery-service` (8761) - Eureka Server
- `gateway-service` (9999) - Spring Cloud Gateway (WebFlux)
- `customer-service` (8084) - Gestion des clients (JPA/H2)
- `account-service` (8083) - Gestion des comptes bancaires (OpenFeign + Resilience4J)
- `config-repo/` - Copie locale des fichiers de configuration à publier dans votre repo Git

## Prérequis

- JDK 17, 21 ou 25
- Maven 3.9+
- IntelliJ IDEA (ou autre IDE)
- Un dépôt Git distant pour la configuration centralisée (ou un repo Git local)

## Configuration centralisée

Le TP utilise un repo GitHub pour Spring Cloud Config. Par défaut, `config-service` pointe vers :

```properties
spring.cloud.config.server.git.uri=https://github.com/jeouit/mas-bank-config.git
```

Pour utiliser votre propre repo :

1. Créez un repo Git (GitHub/GitLab/local).
2. Copiez-y le contenu du dossier `config-repo/` (`application.properties`, `customer-service.properties`, `account-service.properties`).
3. Mettez à jour `config-service/src/main/resources/application.properties` avec l'URL de votre repo.

Pour un test rapide en local, vous pouvez aussi utiliser un repo Git local et l'URI `file:///...`.

## Démarrage (ordre recommandé)

1. `discovery-service`
2. `config-service`
3. `gateway-service`
4. `customer-service`
5. `account-service`

Exemple (dans chaque module) :

```bash
mvn spring-boot:run
```

## Tests (comme dans le TP)

- Eureka : http://localhost:8761
- Config (account-service/default) : http://localhost:8888/account-service/default
- Customers direct : http://localhost:8084/customers
- Accounts direct : http://localhost:8083/api/accounts
- Customers via Gateway : http://localhost:9999/CUSTOMER-SERVICE/customers
- Account via Gateway : http://localhost:9999/ACCOUNT-SERVICE/api/accounts/{id}
- Config test customer : http://localhost:8084/configTest ou http://localhost:9999/CUSTOMER-SERVICE/configTest
- Refresh config (POST) : http://localhost:8084/actuator/refresh

## Notes d'implémentation

- Les versions du TP sont conservées : Spring Boot `4.1.2`, Spring Cloud `2025.1.4`, Java `21`.
- `account-service` : ajout de `spring-boot-starter-webmvc` (manquant dans l'extrait du TP) pour exposer les contrôleurs REST.
- `gateway-service` : ajout du bean `DiscoveryClientRouteDefinitionLocator` (imports présents dans le TP) pour le routage dynamique.
- Normalisation des packages Java en `ma.formations.msa.*` pour cohérence de compilation (le TP présente quelques incohérences `formation`/`formations`).
