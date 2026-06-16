# 18. Микросервисы

> Большинство вакансий middle уже про микросервисы. От вас не ждут архитектора, но ждут понимания: Saga, Circuit Breaker, идемпотентность, distributed tracing, что такое Outbox и почему 2PC не используют.

---

## Что такое микросервисы

**Микросервис** — небольшой сервис, отвечающий за один бизнес-домен, с собственной БД, развёртываемый независимо.

**Преимущества**:
- Независимая разработка/деплой.
- Свой стек технологий.
- Изолированные отказы.
- Горизонтальное масштабирование.

**Цена**:
- **Распределённые транзакции** — нет ACID между сервисами.
- **Eventual consistency** — данные синхронизируются не мгновенно.
- **Сеть ненадёжна** — таймауты, retry, ошибки.
- **Сложнее debugging** — трейсы через несколько сервисов.
- **Operational overhead** — мониторинг, деплой, конфигурация.

**Когда НЕ нужно**: маленькая команда, нет нагрузки → монолит. "If you can't build a monolith, what makes you think microservices are the answer?" — Simon Brown.

---

## Разбор вопросов

### 78-81. Saga и распределённые транзакции

**Проблема**: транзакция касается нескольких сервисов с разными БД. Один ACID — невозможен (2PC дорог и хрупок).

**Saga** — последовательность локальных транзакций, каждая со своей БД, и **компенсирующая транзакция** для отката.

```
Order Service:    create order (PENDING)
Payment Service:  charge card
Inventory:        reserve items
Order Service:    set status PAID

Если на шаге 3 (inventory) ошибка:
Payment Service:  REFUND  ← компенсация
Order Service:    cancel order  ← компенсация
```

**Компенсирующая транзакция** ≠ обратная операция. Это **новая транзакция** для семантического отката (REFUND ≠ UNDO charge).

### 79. Хореография vs Оркестрация

**Хореография** — сервисы общаются **через события** без центрального координатора:
```
OrderService: -> OrderCreated event
PaymentService: <- OrderCreated -> ChargeSuccess event
OrderService: <- ChargeSuccess -> set PAID
```

Плюсы: слабая связанность.
Минусы: трудно отследить flow, легко получить event spaghetti.

**Оркестрация** — центральный координатор управляет шагами:
```
Orchestrator:
  call PaymentService.charge()
  call InventoryService.reserve()
  call OrderService.complete()
```

Плюсы: явный flow, легко мониторить.
Минусы: координатор — единая точка сложности.

Инструменты: **Temporal**, **Camunda**, **Cadence**, **Conductor**.

### 80. Распределённые транзакции

Подходы:
1. **2PC (Two-Phase Commit)** — XA. Координатор спрашивает «готовы коммитить?», ждёт всех, шлёт «коммит». **Минусы**: блокирующий, медленный, проблемы при падении координатора, плохо масштабируется. Почти не используется в современных микросервисах.
2. **Saga** (см. выше).
3. **TCC (Try-Confirm-Cancel)** — резервирование ресурсов на try, потом confirm или cancel.

### 81. Компенсирующие транзакции
См. Saga выше.

### 82-83. Circuit Breaker

**Проблема**: один медленный/упавший downstream-сервис → ваши потоки висят на нём → ваш сервис тоже падает (cascade failure).

**Circuit Breaker** — обёртка над вызовом, отслеживает ошибки:

**Состояния**:
- **CLOSED** — нормальная работа, вызовы проходят. Если % ошибок > порога → OPEN.
- **OPEN** — вызовы **сразу** возвращают ошибку, не идут в downstream. По таймеру → HALF_OPEN.
- **HALF_OPEN** — пропускает несколько пробных вызовов. Успех → CLOSED, ошибки → OPEN.

```java
// Resilience4j
CircuitBreaker cb = CircuitBreaker.ofDefaults("paymentService");
Supplier<Result> protected = CircuitBreaker.decorateSupplier(cb, () -> paymentClient.charge());
Result r = protected.get();
```

Часто с **fallback**:
```java
cb.executeSupplier(() -> client.call())  // OR
    .onErrorReturn(error -> defaultValue)
```

Библиотеки: **Resilience4j** (recommended), **Hystrix** (deprecated).

### 84-85. Service Discovery

**Проблема**: микросервисы переменно масштабируются, IP/port-ы меняются. Hardcode-нить адреса нельзя.

**Service Discovery** — реестр сервисов, куда они регистрируются, и откуда клиенты их находят.

- **Client-side discovery**: клиент сам запрашивает реестр (Eureka + Ribbon в Spring Cloud).
- **Server-side discovery**: клиент идёт на балансировщик, тот спрашивает реестр (Kubernetes Service, AWS ELB).

В Kubernetes — встроенный server-side: каждый Service имеет DNS-имя, под капотом — kube-proxy.

### 86. API Gateway

Единая точка входа для клиентов в систему микросервисов.

Задачи:
- **Маршрутизация** запросов в нужный сервис.
- **Аутентификация** (один раз, передать User-Context во внутренний сервис).
- **Rate limiting**.
- **CORS**, security headers.
- **Caching**.
- **Логирование/мониторинг**.
- **Composition** — собрать ответ из нескольких сервисов (Backend For Frontend).
- **SSL termination**.

Реализации: **Spring Cloud Gateway**, **Kong**, **Traefik**, **NGINX**, **AWS API Gateway**.

### 87-89. Шардирование, партиционирование

**Партиционирование** — разделение **одной таблицы** на части по правилу (по range, list, hash). Обычно в рамках одной БД.

**Шардирование** — данные распределены по **разным БД-серверам**. Каждый shard содержит подмножество данных.

```
Sharding key: user_id

shard1: users 0-1M
shard2: users 1M-2M
shard3: users 2M-3M
```

Сложности шардирования:
- **Реблансировка** при добавлении shard-а.
- **Cross-shard JOIN** — почти невозможны.
- **Уникальные id** — UUID или Twitter Snowflake.
- **Транзакции** — обычно в одном shard.

Альтернатива: **CockroachDB**, **YugabyteDB** — distributed SQL с auto-sharding.

### 90-91. Database per Service

Каждый микросервис имеет **свою БД**, не делится таблицами с другими.

**Преимущества**:
- Независимая эволюция схемы.
- Изоляция отказов.
- Свой выбор СУБД.

**Цена**:
- Невозможны JOIN-ы.
- Распределённые транзакции (Saga).
- Дублирование данных.

**Antipattern**: shared database. Если два сервиса пишут в одну таблицу — они уже не независимы, это распределённый монолит.

### 92-93. Коммуникация

**Синхронная** — REST/gRPC, запрос-ответ:
- Простая ментальная модель.
- Жёсткая связанность (downstream падает → upstream падает).
- Cascade failures.

**Асинхронная** — message broker (Kafka, RabbitMQ):
- Слабая связанность.
- Можно "пережить" падение downstream.
- Eventual consistency.
- Сложнее отслеживать.

Хороший баланс: **синхронно** для query, **асинхронно** для команд/событий.

### 94. Отказоустойчивость

- **Timeout** — не висеть на запросе вечно.
- **Retry** с **exponential backoff**.
- **Circuit Breaker**.
- **Bulkhead** (см. ниже).
- **Fallback** — деградировать функционал, не падать.
- **Idempotency** — на retry повторный запрос не вызовет дубликат.

### 95. Bulkhead

Изоляция ресурсов по сервисам. Если один потребитель забьёт пул потоков — другие не должны страдать.

**Пример**: для запросов к разным downstream-сервисам — разные thread pool / connection pool. Зависание одного не утопит другие.

В Resilience4j: `Bulkhead.of("userService", config)`.

### 96-97. Retry, exponential backoff

**Retry** — повторить упавший запрос.

**Опасности**:
- Дублирует нагрузку на упавший сервис → ещё хуже падает (**retry storm**).
- Без идемпотентности — двойная обработка.

**Exponential backoff** — увеличивающаяся задержка:
```
attempt 1: 100ms
attempt 2: 200ms
attempt 3: 400ms
attempt 4: 800ms
```

С **jitter** (рандомизацией) — чтобы все retry-щики не повторили одновременно.

Только **транзиентные** ошибки retry (5xx, timeouts, connection reset). **Не retry**:
- 4xx (кроме 429 Rate Limit с Retry-After header).
- Бизнес-ошибки.
- 401, 403.

### 98-100. Мониторинг, distributed tracing

**3 столпа observability**:
1. **Metrics** — числа (Prometheus, Micrometer).
2. **Logs** — структурированные логи (ELK, Loki).
3. **Tracing** — путь запроса через сервисы.

**Distributed tracing**:
- Запрос получает **trace_id**.
- Каждый сервис создаёт **span** — кусок работы.
- Span-ы связаны в дерево.
- Можно увидеть, где запрос тормозит.

Стандарты: **OpenTelemetry** (унифицировал Jaeger + Zipkin + др.).

В Spring Boot 3: **Micrometer Tracing** + OpenTelemetry.

### 101. Аутентификация в микросервисах

Подходы:
- **JWT** — клиент логинится один раз (Auth Service), получает токен. Каждый сервис верифицирует подпись локально, без обращения к Auth Service. Stateless, быстро.
- **Opaque token** — токен бесполезен сам по себе, сервисы обращаются к Auth Service для проверки. Дольше, но можно мгновенно отозвать.
- **mTLS** — взаимный TLS между сервисами.
- **Service mesh** (Istio) — берёт auth на себя.

### 102. Strangler Fig

Паттерн миграции монолита на микросервисы. Постепенно отщипывают функционал и переводят в новые сервисы, **fronting** через API Gateway / Proxy, которое маршрутизирует.

Названо в честь strangler fig — дерева, которое обвивает другое дерево и заменяет его.

### 103. Тестирование микросервисов

Уровни:
- **Unit** — изолированные тесты внутри сервиса.
- **Integration** — сервис + его БД, без сетевых партнёров. TestContainers.
- **Contract testing** — проверка совместимости API (Pact, Spring Cloud Contract). Producer публикует контракт, consumer проверяет, что использует совместимо.
- **End-to-End** — несколько сервисов вместе. Тяжело и хрупко.
- **Chaos engineering** — Netflix Chaos Monkey: убиваем сервисы случайно, проверяем устойчивость.

### 104. Инструменты оркестрации

- **Kubernetes** — де-факто стандарт.
- **Docker Swarm** — проще, но менее популярен.
- **Nomad** (HashiCorp) — альтернатива.
- **AWS ECS** / Google Cloud Run / Azure Container Apps — managed.

---

## Outbox Pattern

**Проблема**: после `INSERT INTO orders` нужно отправить событие в Kafka. Если Kafka недоступна — ой; если БД-коммит прошёл, а Kafka не отправилось — потеряли событие.

**Outbox**: в той же транзакции, что и `INSERT orders`, делаем `INSERT INTO outbox_messages`. Отдельный процесс читает outbox и шлёт в Kafka, потом помечает отправленным.

```sql
BEGIN;
INSERT INTO orders (...);
INSERT INTO outbox (payload, status) VALUES (..., 'PENDING');
COMMIT;
```

Гарантия **at-least-once** доставки. Consumer должен быть идемпотентным.

В Debezium можно стримить outbox прямо в Kafka через CDC.

---

## CAP теорема

**Consistency, Availability, Partition tolerance** — выбирайте 2 из 3.

При **partition** (network split):
- **CP**: жертвуем availability — лучше отказать, чем дать неконсистентный ответ. (MongoDB primary, Postgres synchronous replica.)
- **AP**: жертвуем consistency — отдаём что есть, синхронизируемся позже. (Cassandra, DynamoDB по default.)
- **CA** — без partition tolerance — в реальности невозможно в distributed system (partition случается).

В реальности — спектр: tunable consistency (Cassandra), quorum reads/writes.

**PACELC** — расширение: при отсутствии партиции, выбор между Latency и Consistency.

---

## Eventual Consistency

Данные **в итоге** станут консистентными, но не мгновенно. Между обновлениями могут быть несинхронные snapshots.

Пример: пользователь поменял email в Auth Service → должно прийти в Order Service. Между событиями Order может видеть старый email.

**Решения** для UX:
- **Read-your-writes** — после update показывать своё изменение из кэша.
- **Optimistic UI** — отображать как ожидается, скорректировать при ошибке.
- **Долго ждать** (acceptable если редко).

---

## Подводные камни

### 1. Распределённый монолит

Микросервисы, которые **не могут** деплоиться независимо (нужно одновременно обновить 3 сервиса). Это монолит, размазанный по сети — худшее из обоих миров.

Признаки:
- shared database.
- Жёсткие версии API.
- "Сначала задеплой А, потом Б".

### 2. Преждевременная декомпозиция

Разделили на 20 микросервисов на старте → теперь любая фича требует менять 5 сервисов → больно. Часто лучше **modular monolith** → выделить микросервис когда созрело.

### 3. Двойная запись (dual write)

```java
orderRepo.save(order);
kafka.send(event);   // если упадёт — несоответствие
```

Лечится Outbox / CDC.

### 4. Sync chain — длинная цепочка вызовов

`A → B → C → D` синхронно. Если D таймаутит — все таймаутят. SLA умножаются: каждый сервис 99% доступности → цепочка из 4 — 96%.

Альтернативы: parallel (CompletableFuture), async (events).

### 5. Retry без идемпотентности → дубликаты

POST /charge при timeout → клиент retry → возможно два списания. Защита — Idempotency-Key.

### 6. Логи без trace_id

Логи 5 сервисов без trace_id — невозможно сопоставить. MDC + tracing критичны.

### 7. Микросервис только своего сотрудника

Если над сервисом работает один человек, и его уход парализует — это не сервис, а тех-долг.

### 8. Versioning без deprecation strategy

Добавляете `v2`, оставляете `v1` навсегда → накапливается. Деприкейтите явно.

### 9. Без circuit breaker = cascade failures

Один медленный downstream → ваш пул HTTP-клиентов забит → ваш сервис тормозит → его caller-ы падают.

### 10. Гетерогенный стек ради разнообразия

"У нас Java, Python, Go, Rust" — каждый язык требует экспертизы, инфраструктуры (мониторинг, билд, библиотеки). Используйте, если есть **реальная** причина (ML на Python, перформанс на Rust), а не "разнообразие".

---

## Что рассказать на собеседовании — заготовка

> «Микросервисы не дёшевы: они дают независимый деплой и масштабирование, но дороже мониторить, дебажить и поддерживать. Не подходят для маленьких команд. Распределённые транзакции — Saga: цепочка локальных транзакций с компенсациями. Хореография — через события без координатора, оркестрация — через явный Workflow (Temporal). Outbox-паттерн для надёжной публикации событий — пишем event в ту же транзакцию, фоновый процесс шлёт в Kafka. Для устойчивости — Circuit Breaker (Resilience4j), таймауты, retry с exponential backoff и jitter, Bulkhead для изоляции пулов. Все запросы идут через API Gateway — auth, rate limit, маршрутизация. Service discovery в Kubernetes встроен через Service. Distributed tracing — OpenTelemetry, в Spring Boot 3 через Micrometer Tracing. Главные ошибки middle — распределённый монолит (сервисы не могут деплоиться независимо), двойная запись без Outbox, retry без идемпотентности, отсутствие trace_id в логах.»

---

## Чек-лист

- [ ] Объяснить Saga и компенсирующие транзакции
- [ ] Различать хореографию и оркестрацию
- [ ] Знать про 2PC и почему его избегают
- [ ] Описать 3 состояния Circuit Breaker
- [ ] Знать про Bulkhead и его смысл
- [ ] Объяснить exponential backoff и зачем jitter
- [ ] Понимать, когда retry, а когда нет (4xx vs 5xx)
- [ ] Знать Outbox pattern и зачем он
- [ ] Объяснить CAP и eventual consistency
- [ ] Понимать роль API Gateway
- [ ] Знать про distributed tracing и trace_id
- [ ] Различать client-side и server-side discovery
- [ ] Понимать паттерн Strangler Fig для миграции
- [ ] Знать про contract testing
- [ ] Помнить про "distributed monolith" как антипаттерн
