# Chapitre 3 - TP N°3 Kafka (Spring Boot + Kafka)

Implémentation du TP : communication asynchrone avec **Apache Kafka** et **Spring Boot** (producteur/consommateurs, partitions, consumer groups).

## Prérequis
- JDK 21 (comme le TP) / 17+
- Maven
- Docker

## 1) Lancer Zookeeper + Kafka (Docker)

```powershell
docker run -d --name zookeeper -p 2181:2181 -e ZOOKEEPER_CLIENT_PORT=2181 confluentinc/cp-zookeeper:7.5.0

docker run -d --name kafka -p 9092:9092 -e KAFKA_BROKER_ID=1 -e KAFKA_ZOOKEEPER_CONNECT=host.docker.internal:2181 -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 confluentinc/cp-kafka:7.5.0
```

Vérifier / démarrer :
```powershell
docker ps -a
docker start zookeeper
docker start kafka
```

## 2) Lancer l'application

```powershell
mvn spring-boot:run
```

Application : `http://localhost:8081`

## 3) Test (Postman / PowerShell)

### Envoyer une commande
POST `http://localhost:8081/commandes`
```json
{"id":"1","produit":"PC Portable","quantite":10}
```

PowerShell :
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8081/commandes -ContentType "application/json" -Body '{"id":"1","produit":"PC Portable","quantite":10}'
```

Résultat attendu (logs) : la commande est publiée, puis consommée par le groupe `stock-group` (StockConsumer1 ou StockConsumer2) **et** par `mail-group` (MailConsumer).

## 4) Consumer groups (répartition)
- `stock-group` : `StockConsumer` + `StockConsumer2` (même groupe) => une commande traitée par un seul des deux (load balancing sur les partitions).
- `mail-group` : `MailConsumer` (autre groupe) => reçoit toutes les commandes.

## Commandes utiles
```powershell
docker exec kafka kafka-topics --bootstrap-server localhost:9092 --describe --topic commandes
docker exec kafka kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group stock-group
```

## Notes
- Projet conforme au TP : topic `commandes` (3 partitions, 1 replica), sérialisation JSON, port `8081`.
- La classe `KafkaBrokerApplication` est ajoutée (standard Spring Boot, non montrée explicitement dans le document).