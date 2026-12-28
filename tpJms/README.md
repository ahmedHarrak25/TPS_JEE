# Chapitre 3 - TP N°2 JMS (Spring + ActiveMQ externe)

Implémentation du TP : communication asynchrone avec **JMS**, **Spring Boot** et **ActiveMQ (Classic/Artemis, broker externe)**.

## Prérequis
- JDK 17+
- Maven
- Docker (pour lancer ActiveMQ)

## 1) Lancer ActiveMQ (Docker)

```powershell
docker run -d --name activemq -p 61616:61616 -p 8161:8161 apache/activemq-classic:latest
```

- JMS broker : `tcp://localhost:61616`
- Console web : `http://localhost:8161/admin` (login `admin` / `admin`)

## 2) Lancer l'application

```powershell
mvn spring-boot:run
```

Application : `http://localhost:8081`

## 3) Tests (PowerShell)

### Queue (commande valide)
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8081/api/commandes `
  -ContentType "application/json" `
  -Body '{"id":"CMD-001","client":"Alice","montant":99.90}'
```

### Queue (commande en erreur -> relivraisons / DLQ)
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8081/api/commandes `
  -ContentType "application/json" `
  -Body '{"id":"CMD-ERR","client":"Bob","montant":-5}'
```

Le message en erreur est relivré plusieurs fois puis part en **Dead Letter Queue** (`ActiveMQ.DLQ`) visible dans la console.

### Topic (notification -> 2 abonnés)
```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:8081/api/notifications?message=Promo%20du%20jour"
```

Les deux listeners topic (`Email` et `SMS`) reçoivent chacun la notification.

## Notes
- Les versions/packages suivent le TP (Spring Boot `4.1.2`, Java `17`, package `ma.formation.msa.tpjms`).
- Le TP montre deux listeners sur la même queue (`Commande` et `Message` brut) : ils se comportent en *competing consumers* (un seul des deux traite chaque message). C'est conservé comme dans l'énoncé.
- Le convertisseur JSON utilise `JacksonJsonMessageConverter` (style Boot 4) avec la propriété `_type`.