# TP-29 : RabbitMQ Management avec Docker

## 📋 Description

Ce projet démontre l'installation et l'utilisation de **RabbitMQ** avec son interface de management via Docker.

## 🚀 Démarrage avec Docker

```bash
docker run -d --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=admin \
  rabbitmq:3-management
```

## 🌐 Points d'Accès

| Service | URL | Credentials |
|---------|-----|-------------|
| Management UI | http://localhost:15672 | admin/admin |
| AMQP | localhost:5672 | admin/admin |

## 📊 Interface de Management

### Onglets Principaux

| Onglet | Description |
|--------|-------------|
| Overview | Vue d'ensemble du broker |
| Connections | Connexions actives |
| Channels | Canaux de communication |
| Exchanges | Points d'entrée des messages |
| Queues | Files d'attente |

### Types d'Exchange

| Type | Description |
|------|-------------|
| Direct | Routage exact par routing key |
| Topic | Routage par pattern |
| Fanout | Broadcast à toutes les queues |
| Headers | Routage par headers |

## 🔧 Configuration Spring Boot

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: admin
    password: admin
```

## 📡 Commandes CLI Utiles

```bash
# Lister les queues
docker exec rabbitmq rabbitmqctl list_queues

# Lister les exchanges
docker exec rabbitmq rabbitmqctl list_exchanges
```

## 👨‍💻 Auteur

**Ilyas MICHICH**

---
*Travail Pratique - RabbitMQ avec Docker*

