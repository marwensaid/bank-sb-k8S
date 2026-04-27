# bank-sb-k8S

# TD Pratique : Construire une Application Bancaire en Microservices avec Spring Boot et Kubernetes

## Objectif pédagogique

L'objectif de ce TD est de construire pas à pas une **application bancaire distribuée en microservices**, puis de la **déployer sur Kubernetes**.

accompagnement détaillé :

* architecture expliquée ;
* code Spring Boot largement fourni ;
* fichiers de configuration commentés ;
* manifests Kubernetes détaillés ;
* explications pédagogiques étape par étape.

Le but est de permettre aux étudiants de comprendre :

1. comment découper une application métier en microservices ;
2. comment faire communiquer les services ;
3. comment externaliser la configuration ;
4. comment conteneuriser les services ;
5. comment déployer l’ensemble sur Kubernetes.

---

# 1. Contexte métier

Nous allons construire une mini plateforme bancaire avec les microservices suivants :

1. **customer-service** : gestion des clients
2. **account-service** : gestion des comptes bancaires
3. **transaction-service** : gestion des opérations bancaires
4. **api-gateway** : point d’entrée unique

Architecture cible :

```text
Client
  |
  v
API Gateway
  |
  +--> customer-service
  |
  +--> account-service
  |
  +--> transaction-service
```

Chaque microservice aura :

* sa propre API REST ;
* sa propre base H2 ;
* son propre Dockerfile ;
* son propre déploiement Kubernetes.

---

# 2. Structure du projet

Organisation recommandée :

```bash
banking-app/
├── customer-service/
├── account-service/
├── transaction-service/
├── api-gateway/
└── k8s/
```

Chaque dossier contient :

```bash
src/
pom.xml
Dockerfile
```

---

# 3. Création du customer-service

Le service client gère les clients bancaires.

---

## 3.1 Dépendances Maven

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### Explication

* `starter-web` : expose des endpoints REST
* `starter-data-jpa` : accès aux données
* `h2` : base embarquée pour simplifier le TD

---

## 3.2 Entité Customer

```java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;

    // getters / setters
}
```

### Explication

Cette entité représente un client bancaire.

---

## 3.3 Repository

```java
public interface CustomerRepository extends JpaRepository<Customer, Long> {
}
```

### Explication

Spring Data génère automatiquement les opérations CRUD.

---

## 3.4 Controller REST

```java
@RestController
@RequestMapping("/customers")
public class CustomerController {

    private final CustomerRepository repository;

    public CustomerController(CustomerRepository repository) {
        this.repository = repository;
    }

    @GetMapping
    public List<Customer> findAll() {
        return repository.findAll();
    }

    @PostMapping
    public Customer save(@RequestBody Customer customer) {
        return repository.save(customer);
    }
}
```

### Endpoints exposés

* `GET /customers`
* `POST /customers`

---

## 3.5 Configuration H2

```yaml
server:
  port: 8081

spring:
  datasource:
    url: jdbc:h2:mem:customersdb
  h2:
    console:
      enabled: true
  jpa:
    hibernate:
      ddl-auto: update
```

### Explication

Le service écoute sur le port `8081`.

---

# 4. Création du account-service

Le service compte gère les comptes bancaires.

---

## 4.1 Entité Account

```java
@Entity
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String iban;
    private Double balance;
    private Long customerId;

    // getters / setters
}
```

### Explication

Chaque compte est rattaché à un client via `customerId`.

---

## 4.2 Controller

```java
@RestController
@RequestMapping("/accounts")
public class AccountController {

    private final AccountRepository repository;

    public AccountController(AccountRepository repository) {
        this.repository = repository;
    }

    @GetMapping
    public List<Account> findAll() {
        return repository.findAll();
    }

    @PostMapping
    public Account save(@RequestBody Account account) {
        return repository.save(account);
    }
}
```

---

## 4.3 Configuration

```yaml
server:
  port: 8082
```

---

# 5. Création du transaction-service

Ce service gère les dépôts et retraits.

---

## 5.1 Entité Transaction

```java
@Entity
public class BankTransaction {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long accountId;
    private Double amount;
    private String type;

    // getters / setters
}
```

---

## 5.2 Contrôleur

```java
@RestController
@RequestMapping("/transactions")
public class TransactionController {

    private final TransactionRepository repository;

    public TransactionController(TransactionRepository repository) {
        this.repository = repository;
    }

    @PostMapping
    public BankTransaction save(@RequestBody BankTransaction tx) {
        return repository.save(tx);
    }

    @GetMapping
    public List<BankTransaction> findAll() {
        return repository.findAll();
    }
}
```

---

## 5.3 Configuration

```yaml
server:
  port: 8083
```

---

# 6. Mise en place de l’API Gateway

Le gateway centralise l’accès.

---

## 6.1 Dépendance

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```

---

## 6.2 Configuration du routage

```yaml
server:
  port: 8080

spring:
  cloud:
    gateway:
      routes:
        - id: customer-service
          uri: http://localhost:8081
          predicates:
            - Path=/customers/**

        - id: account-service
          uri: http://localhost:8082
          predicates:
            - Path=/accounts/**

        - id: transaction-service
          uri: http://localhost:8083
          predicates:
            - Path=/transactions/**
```

### Explication

Le gateway redirige les requêtes selon l’URL.

---

# 7. Dockerisation des services

Chaque microservice aura le même Dockerfile.

```dockerfile
FROM eclipse-temurin:17-jdk

WORKDIR /app
COPY target/*.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Explication

* image Java 17
* copie du jar
* lancement automatique

Build :

```bash
docker build -t customer-service:1.0 .
```

---

# 8. Déploiement Kubernetes

Les manifests seront placés dans `k8s/`.

---

## 8.1 Déploiement customer-service

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: customer-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: customer-service
  template:
    metadata:
      labels:
        app: customer-service
    spec:
      containers:
        - name: customer-service
          image: customer-service:1.0
          ports:
            - containerPort: 8081
```

---

## 8.2 Service Kubernetes

```yaml
apiVersion: v1
kind: Service
metadata:
  name: customer-service
spec:
  selector:
    app: customer-service
  ports:
    - port: 8081
      targetPort: 8081
```

### Explication

Le `Service` permet l’accès réseau stable au pod.

---

## 8.3 Déploiement gateway

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
        - name: api-gateway
          image: api-gateway:1.0
          ports:
            - containerPort: 8080
```

---

## 8.4 Exposition externe

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-gateway-service
spec:
  type: NodePort
  selector:
    app: api-gateway
  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 30080
```

### Explication

L’application sera accessible via :

```bash
http://localhost:30080
```

---

# 9. Déploiement complet

```bash
kubectl apply -f k8s/
```

Vérification :

```bash
kubectl get pods
kubectl get svc
```

---

# 10. Tests fonctionnels

Créer un client :

```bash
curl -X POST http://localhost:30080/customers \
-H "Content-Type: application/json" \
-d '{"name":"Alice","email":"alice@mail.com"}'
```

Créer un compte :

```bash
curl -X POST http://localhost:30080/accounts \
-H "Content-Type: application/json" \
-d '{"iban":"FR123","balance":1000,"customerId":1}'
```

Créer une transaction :

```bash
curl -X POST http://localhost:30080/transactions \
-H "Content-Type: application/json" \
-d '{"accountId":1,"amount":100,"type":"DEPOSIT"}'
```

---

# 11. Travaux demandés

## Partie 1

Créer les trois microservices.

## Partie 2

Tester les APIs localement.

## Partie 3

Créer les images Docker.

## Partie 4

Déployer sur Kubernetes.

## Partie 5

Tester via l’API Gateway.

---

# 12. Bonus pédagogiques si le temps le permet

## Bonus 1 : passer le nombre de replicas à 2

```yaml
replicas: 2
```

## Bonus 2 : ajouter des variables d’environnement Kubernetes

```yaml
env:
  - name: SPRING_PROFILES_ACTIVE
    value: kubernetes
```

## Bonus 3 : ajouter des probes

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health
    port: 8081
```

---
