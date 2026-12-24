# Saga Sharded Wallet

A Spring Boot wallet backend that records transfers as a sequence of saga steps and routes data across two MySQL shards using Apache ShardingSphere JDBC.

## What is included

- User and wallet creation
- Wallet balance lookup, debit, and credit
- Transfer initiation with a persisted transaction and saga instance
- Source debit, destination credit, and transaction status steps
- Saga step tracking and compensation logic
- Sharding rules for users, wallets, transactions, and saga records

## Transfer flow

```mermaid
flowchart LR
    Client --> API[Transaction API]
    API --> Saga[Saga orchestrator]
    Saga --> Debit[Debit source wallet]
    Debit --> Credit[Credit destination wallet]
    Credit --> Status[Update transaction status]
    Saga -->|Failure| Compensate[Compensate completed steps]
    Saga --> Sharding[ShardingSphere JDBC]
    Sharding --> DB1[(shardwallet1)]
    Sharding --> DB2[(shardwallet2)]
```

The transfer service executes the configured steps in order. If a step fails, the orchestrator attempts compensation. Review the step implementations and persisted statuses when investigating a failed transfer.

## Getting started

### Requirements

- JDK 17
- MySQL with two databases, `shardwallet1` and `shardwallet2`
- The included Gradle wrapper

### Run locally

1. Start MySQL and create the databases.

```sql
CREATE DATABASE IF NOT EXISTS shardwallet1;
CREATE DATABASE IF NOT EXISTS shardwallet2;
```

2. Review `src/main/resources/sharding.yml`. Configure the two JDBC URLs and database credentials for your environment. Keep local credentials out of commits.
3. Run the application.

```bash
./gradlew bootRun
```

The HTTP server uses Spring Boot's default port [8080](http://localhost:8080) unless overridden. The datasource uses the ShardingSphere classpath configuration and Hibernate schema update is enabled.

## API reference

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/users` | Create a user |
| GET | `/users/{id}` | Find a user |
| GET | `/users/name?name={name}` | Find users by name |
| POST | `/wallets` | Create a wallet for a user |
| GET | `/wallets/{id}` | Get a wallet |
| GET | `/wallets/{id}/balance` | Get a wallet balance |
| POST | `/wallets/{userId}/debit` | Debit a user's wallet |
| POST | `/wallets/{userId}/credit` | Credit a user's wallet |
| POST | `/transactions` | Initiate a transfer saga |

### Example transfer

Create users and wallets first. Replace the IDs with IDs returned by your local instance and fund the source wallet before transferring.

```bash
curl -X POST http://localhost:8080/transactions \
  -H 'Content-Type: application/json' \
  -d '{"fromWalletId":1,"toWalletId":2,"amount":25.00,"description":"Demo transfer"}'
```

The response contains a `sagaInstanceId`. The transfer steps look up wallet IDs but update balances by user ID. Check the wallet and user IDs in your local data before testing transfers.

## Sharding configuration

The rules in `src/main/resources/sharding.yml` map logical tables to two data sources. Wallets use `user_id` for routing. Other configured tables use `id`. Review the inline expressions before changing shard count or routing keys.

## Project layout

```text
src/main/java/com/example/shardedSagaWallet/
  controller/       HTTP endpoints
  entities/         Wallet, transaction and saga records
  service/          Wallet and transfer operations
  service/saga/     Orchestrator contracts and transfer steps
  repository/       Persistence interfaces
src/main/resources/sharding.yml  Shard routing
```

## Build

```bash
./gradlew compileJava
./gradlew test
./gradlew build
```

Tests that start the application may require both MySQL databases to be available.
