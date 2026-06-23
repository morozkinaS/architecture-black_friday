# MongoDB Sharded Cluster

Проект `mongo-sharding` разворачивает шардированный кластер MongoDB с помощью Docker Compose.

## Состав кластера

| Компонент         | Назначение                        | Порт       |
|-------------------|-----------------------------------|------------|
| configSrv-1/2/3   | Серверы конфигурации (CSRS)       | 27019      |
| shard1            | Первый шард (single-node)         | 27018      |
| shard2            | Второй шард (single-node)         | 27018      |
| mongos            | Маршрутизатор MongoDB             | 27017      |
| pymongo_api       | FastAPI-приложение для работы с БД | 8080       |

## Пошаговая инструкция

### Шаг 1. Запуск всех сервисов

```bash
docker compose up -d
```

Подождите 30–60 секунд, пока все контейнеры полностью запустятся.

### Шаг 2. Инициализация Config Server Replica Set

Выполните `rs.initiate()` на configSrv-1:

```bash
docker compose exec -T configSrv-1 mongosh --port 27019 --quiet <<EOF
rs.initiate({_id: "configSrv", configsvr: true, version: 1, members: [
  { _id: 0, host: "configSrv-1:27019" },
  { _id: 1, host: "configSrv-2:27019" },
  { _id: 2, host: "configSrv-3:27019" }
]})
EOF
```

Ожидаемый вывод: `{ ok: 1 }`.

### Шаг 3. Инициализация шардов как single-node replica sets

Инициализируйте **shard1**:

```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet <<EOF
rs.initiate({_id: "shard1", version: 1, members: [{ _id: 0, host: "shard1:27018" }]})
EOF
```

Инициализируйте **shard2**:

```bash
docker compose exec -T shard2 mongosh --port 27018 --quiet <<EOF
rs.initiate({_id: "shard2", version: 1, members: [{ _id: 0, host: "shard2:27018" }]})
EOF
```

### Шаг 4. Подключение шардов через mongos и включение шардирования

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.addShard("shard1/shard1:27018")
sh.addShard("shard2/shard2:27018")
sh.enableSharding("somedb")
sh.shardCollection("somedb.helloDoc", { _id: "hashed" })
EOF
```

### Шаг 5. Вставка 1000 тестовых документов

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
use somedb
for(var i=0; i<1000; i++) db.helloDoc.insertOne({age:i, name:"ly"+i})
EOF
```

### Шаг 6. Проверка результатов

**Статус шардирования:**

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.status()"
```

**Количество документов в коллекции:**

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

**Количество документов на каждом шарде:**

```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
docker compose exec -T shard2 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

Документы должны распределиться между шардами (не обязательно поровну, так как используется hashed-шардирование).

**Проверка API:**

```bash
curl http://localhost:8080/
```

## Полезные команды

**Просмотр логов конкретного сервиса:**

```bash
docker compose logs -f <service_name>
```

**Остановка и удаление всех контейнеров:**

```bash
docker compose down -v
```

Флаг `-v` удаляет volumes вместе с данными.
