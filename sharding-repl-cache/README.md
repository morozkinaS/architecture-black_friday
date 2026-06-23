# Sharded MongoDB Cluster + Redis Cache

Проект `sharding-repl-cache` разворачивает шардированный кластер MongoDB с кешированием через Redis с помощью Docker Compose. Каждый шард представляет собой 3-узловую реплику.

## Состав кластера

| Компонент                    | Назначение                               | Порт       |
|------------------------------|------------------------------------------|------------|
| configSrv-1/2/3              | Серверы конфигурации (CSRS)              | 27019      |
| shard1-1/shard1-2/shard1-3  | Первый шард, 3-узловая replica set shard1 | 27018      |
| shard2-1/shard2-2/shard2-3  | Второй шард, 3-узловая replica set shard2 | 27018      |
| mongos                       | Маршрутизатор MongoDB                    | 27017      |
| pymongo_api                  | FastAPI-приложение для работы с БД        | 8080       |
| redis                        | Кеш Redis (7-alpine)                     | 6379       |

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

### Шаг 3. Инициализация шардов как 3-узловых replica sets

Инициализируйте **shard1** (выполните на shard1-1):

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet <<EOF
rs.initiate({_id: "shard1", version: 1, members: [
  { _id: 0, host: "shard1-1:27018" },
  { _id: 1, host: "shard1-2:27018" },
  { _id: 2, host: "shard1-3:27018" }
]})
EOF
```

Инициализируйте **shard2** (выполните на shard2-1):

```bash
docker compose exec -T shard2-1 mongosh --port 27018 --quiet <<EOF
rs.initiate({_id: "shard2", version: 1, members: [
  { _id: 0, host: "shard2-1:27018" },
  { _id: 1, host: "shard2-2:27018" },
  { _id: 2, host: "shard2-3:27018" }
]})
EOF
```

### Шаг 4. Подключение шардов через mongos и включение шардирования

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
sh.addShard("shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018")
sh.addShard("shard2/shard2-1:27018,shard2-2:27018,shard2-3:27018")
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

**Статус replica set shard1 (на primary-узле):**

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.status().members.forEach(function(m) { printjson({_id: m._id, name: m.name, stateStr: m.stateStr, health: m.health}); })"
```

**Статус replica set shard2 (на primary-узле):**

```bash
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "rs.status().members.forEach(function(m) { printjson({_id: m._id, name: m.name, stateStr: m.stateStr, health: m.health}); })"
```

Ожидается, что каждый шард покажет 3 узла: один PRIMARY и два SECONDARY со статусом health: 1.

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
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

Документы должны распределиться между шардами (не обязательно поровну, так как используется hashed-шардирование).

**Проверка API:**

```bash
curl http://localhost:8080/
```

В ответе должно быть `"cache_enabled": true`, так как Redis подключён.

### Шаг 7. Проверка кеширования

При включённом Redis эндпоинт `/helloDoc/users` кеширует ответ на 60 секунд (благодаря `@cache(expire=60)` в app.py). Функция `list_users` содержит `time.sleep(1)`, поэтому первый запрос выполняется ~1 секунду, а повторные — значительно быстрее.

**Первый запрос (без кеша, ~1с из-за time.sleep(1)):**

```bash
time curl -s http://localhost:8080/helloDoc/users
```

**Второй запрос (с кешем, <100мс):**

```bash
time curl -s http://localhost:8080/helloDoc/users
```

> **Важно:** Кеш инвалидируется каждые 60 секунд. Если между запросами прошло больше минуты, первый снова будет медленным.

**Проверка эндпоинта root (отображает статус кеша):**

```bash
curl -s http://localhost:8080/ | python3 -m json.tool
```

В ответе ожидается `"cache_enabled": true`.

## Полезные команды

**Просмотр логов конкретного сервиса:**

```bash
docker compose logs -f <service_name>
```

**Проверка, что Redis работает:**

```bash
docker compose exec -T redis redis-cli ping
```

Ожидаемый ответ: `PONG`.

**Остановка и удаление всех контейнеров:**

```bash
docker compose down -v
```

Флаг `-v` удаляет volumes вместе с данными.
