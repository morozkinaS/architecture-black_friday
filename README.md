# pymongo-api

## Как запустить

Запускаем mongodb и приложение

```shell
docker compose up -d
```

Заполняем mongodb данными

```shell
./scripts/mongo-init.sh
```

## Как проверить

### Если вы запускаете проект на локальной машине

Откройте в браузере http://localhost:8080

### Если вы запускаете проект на предоставленной виртуальной машине

Узнать белый ip виртуальной машины

```shell
curl --silent http://ifconfig.me
```

Откройте в браузере http://<ip виртуальной машины>:8080

## Доступные эндпоинты

Список доступных эндпоинтов, swagger http://<ip виртуальной машины>:8080/docs

## Финальная конфигурация (шардирование + репликация + кеш)

**Описание:** sharding-repl-cache разворачивает шардированный кластер MongoDB с 3-узловыми replica sets и Redis-кешем.

### Состав кластера

| Компонент                    | Назначение                               | Порт       |
|------------------------------|------------------------------------------|------------|
| configSrv-1/2/3              | Серверы конфигурации (CSRS)              | 27019      |
| shard1-1/shard1-2/shard1-3  | Первый шард, 3-узловая replica set shard1 | 27018      |
| shard2-1/shard2-2/shard2-3  | Второй шард, 3-узловая replica set shard2 | 27018      |
| mongos                       | Маршрутизатор MongoDB                    | 27017      |
| pymongo_api                  | FastAPI-приложение (kazhem/pymongo_api:1.0.0) | 8080  |
| redis                        | Кеш Redis (7-alpine)                     | 6379       |

### Шаги запуска

1. Перейдите в директорию конфигурации:

   ```bash
   cd sharding-repl-cache
   ```

2. Запустите все 12 контейнеров:

   ```bash
   docker compose up -d
   ```

   Подождите 30-60 секунд, пока все сервисы полностью запустятся.

3. Инициализируйте config server replica set:

   ```bash
   docker compose exec -T configSrv-1 mongosh --port 27019 --quiet <<EOF
   rs.initiate({_id: "configSrv", configsvr: true, version: 1, members: [
     { _id: 0, host: "configSrv-1:27019" },
     { _id: 1, host: "configSrv-2:27019" },
     { _id: 2, host: "configSrv-3:27019" }
   ]})
   EOF
   ```

4. Инициализируйте шарды с репликами:

   ```bash
   docker compose exec -T shard1-1 mongosh --port 27018 --quiet <<EOF
   rs.initiate({_id: "shard1", version: 1, members: [
     { _id: 0, host: "shard1-1:27018" },
     { _id: 1, host: "shard1-2:27018" },
     { _id: 2, host: "shard1-3:27018" }
   ]})
   EOF

   docker compose exec -T shard2-1 mongosh --port 27018 --quiet <<EOF
   rs.initiate({_id: "shard2", version: 1, members: [
     { _id: 0, host: "shard2-1:27018" },
     { _id: 1, host: "shard2-2:27018" },
     { _id: 2, host: "shard2-3:27018" }
   ]})
   EOF
   ```

5. Добавьте шарды через mongos и включите шардирование:

   ```bash
   docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
   sh.addShard("shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018")
   sh.addShard("shard2/shard2-1:27018,shard2-2:27018,shard2-3:27018")
   sh.enableSharding("somedb")
   sh.shardCollection("somedb.helloDoc", { _id: "hashed" })
   EOF
   ```

6. Наполните базу данными (1000 документов):

   ```bash
   docker compose exec -T mongos mongosh --port 27017 --quiet <<EOF
   use somedb
   for(var i=0; i<1000; i++) db.helloDoc.insertOne({age:i, name:"ly"+i})
   EOF
   ```

7. Проверьте работу API:

   ```bash
   curl http://localhost:8080/
   ```

   В ответе ожидается `"cache_enabled": true`.

### Проверка кеширования

Первый запрос (без кеша, ~1с):

```bash
time curl -s http://localhost:8080/helloDoc/users
```

Второй запрос (с кешем, <100мс):

```bash
time curl -s http://localhost:8080/helloDoc/users
```

> Кеш инвалидируется каждые 60 секунд. Если между запросами прошло больше минуты, первый снова будет медленным.

### Архитектурная схема

`moscow-black-friday-final.drawio` — полная схема архитектуры со всеми компонентами.