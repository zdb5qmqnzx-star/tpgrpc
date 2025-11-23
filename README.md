# TP gRPC - Serveur

Projet Maven implémentant un serveur gRPC avec les 4 modèles de communication : Unary, Server Streaming, Client Streaming, et Bidirectional Streaming.

## 📋 Prérequis

- JDK 17
- Maven 3.x
- Connexion Internet (pour télécharger les dépendances)

## 🚀 Démarrage

### Compilation du projet

```bash
mvn clean install
```

### Démarrage du serveur

```bash
mvn exec:java -Dexec.mainClass="ma.formations.grpc.server.GrpcServer"
```

Le serveur démarrera sur le port **9999**.

## 📦 Structure du Projet

```
tpgrpcserver/
├── pom.xml
└── src/main/
    ├── java/ma/formations/grpc/
    │   ├── server/
    │   │   └── GrpcServer.java          # Serveur principal
    │   ├── service/
    │   │   └── CalculatorService.java   # Implémentation des services
    │   └── stubs/                        # Généré automatiquement
    └── resources/
        └── calculator.proto              # Définition Protocol Buffer
```

## 🔧 Services Implémentés

### 1. Unary Model - `sum()`
Addition de deux nombres.

### 2. Server Streaming Model - `getOperationStream()`
Envoie 10 réponses en streaming avec différentes opérations mathématiques.

### 3. Client Streaming Model - `performStream()`
Reçoit plusieurs nombres en streaming et retourne leur somme.

### 4. Bidirectional Streaming Model - `fullStream()`
Reçoit des nombres et retourne leur carré en temps réel.

## 🛠️ Technologies Utilisées

- **gRPC** 1.58.0
- **Protocol Buffers** 3.24.4
- **Java** 17
- **Maven** 3.x

## 📝 Dépendances Principales

- `io.grpc:grpc-netty-shaded`
- `io.grpc:grpc-protobuf`
- `io.grpc:grpc-stub`
- `com.google.protobuf:protobuf-java`

## 🧪 Test avec BloomRPC

Vous pouvez tester les services avec BloomRPC :
1. Télécharger BloomRPC
2. Importer le fichier `calculator.proto`
3. Se connecter à `localhost:9999`
4. Tester les différentes méthodes

## 📚 Ressources

- [Documentation gRPC](https://grpc.io/)
- [Protocol Buffers](https://developers.google.com/protocol-buffers)
