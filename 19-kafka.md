# 19. Kafka

> Kafka — стандарт для асинхронного межсервисного взаимодействия и event streaming. На собеседовании обязательно: устройство (топики, партиции, consumer groups), гарантии доставки, offset, что такое idempotent producer и exactly-once. Если упомянули Kafka в резюме — будут пытать.

---

## Что такое Kafka

**Kafka** — распределённая **append-only log** платформа: producer-ы пишут события в **топики**, consumer-ы их читают по **offset**.

**Не очередь** (в смысле "прочитал — удалил"). Сообщения хранятся фиксированное время (retention), читать можно много раз, разным consumer-ам.

**Key features**:
- Высокий throughput (миллионы msg/sec).
- Persistent log (можно перечитать).
- Horizontally scalable (партиции).
- Replication для надёжности.

---

## Архитектура

```
┌──────────┐         ┌─────────────────────────────┐         ┌──────────┐
│ Producer │ ──────▶│   Topic: orders              │ ──────▶│ Consumer │
└──────────┘         │                              │         │ Group A  │
                    │  Partition 0:  m1 m2 m5 ...  │ ──────▶ ├──────────┤
                    │  Partition 1:  m3 m6 m8 ...  │         │ Consumer │
                    │  Partition 2:  m4 m7 m9 ...  │         │ Group B  │
                    └─────────────────────────────┘         └──────────┘
```

- **Topic** — логический «лог»: например, `orders`, `payments`.
- **Partition** — физический шард топика. Записи в партиции упорядочены, между партициями — нет.
- **Offset** — позиция сообщения в партиции (0, 1, 2, ...).
- **Producer** — пишет.
- **Consumer Group** — группа consumer-ов, делят партиции между собой.
- **Broker** — нода Kafka-кластера, хранит партиции.

---

## Разбор вопросов

### 134-137. Топик, партиция, ключ

**Топик** — категория сообщений (`orders`, `payments`, `user-events`).

**Партиция** даёт:
- **Параллелизм** — несколько consumer-ов читают параллельно.
- **Порядок** — гарантирован только **внутри одной партиции**, не между.

**Распределение по партициям**:
- Если есть **ключ** → `hash(key) % partitions`. Все сообщения с одним ключом — в одной партиции, в порядке.
- Если нет ключа → round-robin (с 2.4 — sticky partitioner: накапливает в батч одной партиции).

**Зачем ключ**: гарантия порядка для сущности. Например, `user_id` как ключ — все события одного юзера в порядке.

### 138-139. Consumer Group

**Consumer Group** — несколько consumer-ов, которые **делят партиции** топика. Каждая партиция назначена **одному** consumer-у в группе.

```
Topic: orders (3 partitions)
Group: order-processor
  consumer1 → partition 0
  consumer2 → partition 1
  consumer3 → partition 2
```

Несколько групп читают **независимо** свои копии (каждая группа имеет свои offset-ы).

### 140-141. Больше consumer-ов чем партиций

Если consumer-ов > партиций, лишние **простаивают** (нет партиции). Чтобы масштабировать — увеличить число партиций (но не на лету эффективно).

При добавлении нового consumer-а в группу → **rebalance**: партиции перераспределяются.

### 142-144. Гарантии доставки

| Гарантия | Что значит |
|----------|------------|
| **At-most-once** | каждое сообщение доставлено 0 или 1 раз (могут пропасть) |
| **At-least-once** | каждое доставлено 1+ раз (могут дублироваться) |
| **Exactly-once** | каждое доставлено ровно 1 раз |

**By default** — at-least-once (с правильной настройкой commit).

**Exactly-once** — достигается через:
- **Idempotent producer** + **transactional producer** + **read_committed isolation** у consumer.
- Работает в рамках Kafka. Между Kafka и внешней БД (вашим приложением) — нужна идемпотентность бизнес-обработчика.

### 145-147. Offset, commit

**Offset** — позиция consumer-а в партиции. Kafka хранит его в специальном топике `__consumer_offsets`.

**Auto commit** (`enable.auto.commit=true`) — фоновый thread коммитит каждые `auto.commit.interval.ms` (по умолчанию 5 сек).
- Удобно, но: если consumer упал между обработкой и commit → дубли при перезапуске.

**Manual commit** — явно `consumer.commitSync()` / `commitAsync()`. Контролируемо: коммитим **после** успешной обработки.

### 148. Rebalancing

Перераспределение партиций при изменении состава consumer group:
- Новый consumer пришёл.
- Старый упал / не отвечает (heartbeat).
- Изменилось количество партиций.

**Во время rebalance** — все consumer-ы останавливаются. Долгий rebalance = простой.

**Cooperative rebalancing** (Kafka 2.4+) — инкрементальный, не stop-the-world.

### 149-150. Репликация

Каждая партиция реплицируется на N брокеров (`replication.factor`):
- **Leader** — обрабатывает чтения и записи.
- **Followers** — копируют данные с leader, могут стать leader при падении.

```
Partition 0:
  leader on broker1
  follower on broker2
  follower on broker3
```

### 151. ISR (In-Sync Replicas)

Реплики, которые **не отстают** от leader сильнее, чем `replica.lag.time.max.ms`.

`min.insync.replicas` — минимум ISR для подтверждения записи producer-ом. Защита от потери данных.

### 152. Отказоустойчивость

При падении leader — controller выбирает новый leader из ISR. Если ни одна реплика не in-sync — данные потеряны (или брокер ждёт восстановления, в зависимости от настроек `unclean.leader.election.enable`).

### 153. Producer acks

| acks | Что значит | Скорость | Надёжность |
|------|------------|----------|------------|
| **0** | Не ждать ничего | очень быстро | можем потерять |
| **1** | Ждать leader-а | быстро | потеря при падении leader до репликации |
| **all** (-1) | Ждать всех ISR | медленнее | максимальная надёжность |

С `acks=all` + `min.insync.replicas=2` + `replication.factor=3` — стандарт production.

### 154-156. Batch, компрессия, idempotent producer

**Batch**: producer накапливает сообщения в batch (`batch.size`), отправляет одним запросом. Снижает overhead, повышает throughput. Параметр `linger.ms` — сколько ждать наполнения batch (default 0 — отправлять сразу).

**Компрессия** — `compression.type`: gzip, snappy, lz4, zstd. Снижает сеть и диск. **zstd** — обычно лучший баланс.

**Idempotent producer** — `enable.idempotence=true`:
- Producer получает producer_id (PID).
- Каждое сообщение имеет sequence_number.
- Broker отбрасывает дубли (если producer ретраит из-за timeout).
- Гарантирует **exactly-once** в рамках одной партиции одного producer-а.

### 157-158. Обработка ошибок, DLQ

**Что делать с сообщением, которое не получается обработать?**
- **Игнорировать** — потеря данных.
- **Retry в том же топике** — может зациклиться.
- **Retry topic** — сообщение перекладывается в `retry-topic` с задержкой.
- **Dead Letter Queue (DLQ)** — после N ретраев, в `dlq` для ручного разбора.

Spring Kafka: `DefaultErrorHandler` + `DeadLetterPublishingRecoverer`.

### 159. Lag

**Lag** = `latest offset in partition` - `consumer offset`. Сколько сообщений не прочитано.

Метрика для алертов: если lag растёт → consumer не справляется.

Мониторинг: Kafka exporter для Prometheus, Burrow, Kafka UI.

### 160-161. Retention

**Retention policy** — как долго хранить сообщения:
- `retention.ms` (default 7 дней).
- `retention.bytes` — по размеру партиции.

После expiration сегмент удаляется. **Это не очередь**, consumer-у не «уходят».

**Log compaction** — альтернатива: для каждого ключа сохраняется только последнее значение. Используется для топика с «текущим состоянием» (например, user-state).

### 162. Чтение из определённой партиции

Обычно автоматически. Но можно:
```java
consumer.assign(List.of(new TopicPartition("orders", 0)));
consumer.seek(partition, offset);
```

Полезно для replay-а, отладки.

### 163. Фильтрация на consumer

Kafka не умеет server-side фильтр. Consumer читает всё, фильтрует сам.

Если объём большой — лучше делить на топики или Kafka Streams для трансформации.

---

## Spring Kafka — пример

**Producer**:
```java
@Service
public class OrderProducer {
    @Autowired KafkaTemplate<String, OrderEvent> kafka;

    public void publish(Order order) {
        kafka.send("orders", order.getId().toString(), toEvent(order));
    }
}
```

**Consumer**:
```java
@Component
public class OrderConsumer {
    @KafkaListener(topics = "orders", groupId = "order-processor")
    public void handle(ConsumerRecord<String, OrderEvent> rec) {
        process(rec.value());
        // если auto-commit отключён — manual ack
    }
}
```

Конфиг в `application.yml`:
```yaml
spring.kafka:
  bootstrap-servers: kafka:9092
  consumer:
    group-id: order-processor
    auto-offset-reset: earliest        # с начала, если offset нет
    enable-auto-commit: false
    isolation-level: read_committed     # для exactly-once
  producer:
    acks: all
    enable-idempotence: true
    retries: 3
  listener:
    ack-mode: MANUAL_IMMEDIATE
```

---

## Подводные камни

### 1. Гарантия порядка — только внутри партиции

Если порядок важен для сущности — ключом партиционирования делайте id этой сущности.

### 2. Изменение числа партиций ломает hash-based партиционирование

`hash(key) % 3` ≠ `hash(key) % 6`. После увеличения партиций ключи могут попасть в другую партицию → порядок сломан.

В проде число партиций часто **завышают** на старте, чтобы не растягивать.

### 3. Long-running обработка → consumer "умирает" для группы

Если обработка одного сообщения дольше, чем `max.poll.interval.ms` (default 5 минут) — Kafka считает consumer мёртвым → rebalance.

Решения:
- Увеличить `max.poll.interval.ms`.
- Уменьшить `max.poll.records`.
- Вынести обработку в отдельный поток (но осторожно с offset).

### 4. Heartbeat и обработка

`session.timeout.ms` — сколько Kafka ждёт heartbeat от consumer-а. Heartbeat шлёт фоновый поток consumer-а независимо. Поэтому "поток обработки висит" ≠ "consumer умер" (если heartbeat шлётся).

### 5. Auto-commit с at-least-once

При `enable.auto.commit=true` коммит идёт по таймеру. Возможно: обработали 100 сообщений, фоновый commit зафиксировал → упали на 99 → при перезапуске пропустили 99 (data loss).

Лучше: `auto.commit=false`, manual commit после успешной обработки.

### 6. Дубликаты при retry

Retry producer-а после timeout → сообщение может попасть дважды (без idempotent).

Consumer тоже может прочесть дважды при rebalance.

**Идемпотентность обработчика обязательна** для at-least-once / exactly-once.

### 7. JSON vs Avro/Protobuf

JSON — удобно, но:
- Schema evolution трудно контролировать.
- Размер больше.

Production-recommended: **Avro** + Schema Registry. Гарантирует совместимость.

### 8. Большие сообщения

По default `max.message.bytes` ~1MB. Если больше — Kafka ругается. Большие данные лучше класть в blob storage (S3) и в Kafka — только ссылку.

### 9. Consumer reads all partitions vs scaling

Если у вас 1 consumer и 10 партиций — он читает все 10. Чтобы масштабировать — добавить consumer-ов **в ту же группу**, не больше партиций.

### 10. Rebalance во время обработки

Если в момент rebalance вы не успели закоммитить offset, после rebalance другой consumer прочитает то же → дубли.

### 11. Offset reset

Если consumer-группа новая (нет коммитов) или offset просрочен → `auto.offset.reset`:
- `earliest` — с начала.
- `latest` — только новые.
- `none` — ошибка.

Внимательно: `earliest` на топике с долгой retention → перечитаете миллион сообщений.

### 12. KRaft vs ZooKeeper

С Kafka 2.8 — KRaft (Kafka Raft) заменяет ZooKeeper. С Kafka 3.5 — production-ready. С Kafka 4.0 — ZooKeeper удалён.

---

## Kafka Streams (поверхностно)

Библиотека для **stream processing**:
- Чтение из топиков, трансформация, запись в другие топики.
- Stateful operations (агрегации, join-ы) с локальным RocksDB.
- Exactly-once семантика.

```java
KStream<String, Order> orders = builder.stream("orders");
orders.filter((k, v) -> v.getAmount() > 1000)
      .to("big-orders");
```

Альтернатива: Apache Flink (мощнее), Kafka Connect (для интеграций без кода).

---

## Что рассказать на собеседовании — заготовка

> «Kafka — distributed append-only log. Топик делится на партиции, порядок гарантирован внутри одной партиции; ключом партиционирования делаем id сущности, для которой нужен порядок. Consumer-ы делят партиции в рамках consumer group; для масштабирования увеличиваем число consumer-ов, но не больше числа партиций. Гарантии — by default at-least-once. Exactly-once в Kafka — через idempotent + transactional producer и read_committed на consumer-е, но между Kafka и моей БД нужна идемпотентность обработчика. Offset коммичу руками после успешной обработки, чтобы избежать data loss при auto-commit. Для надёжности на producer ставлю acks=all + min.insync.replicas=2 + enable.idempotence=true. Долгая обработка → max.poll.interval.ms превышен → rebalance — выношу в worker pool или увеличиваю таймаут. Большие данные не кладу в Kafka, кладу в S3 и шлю ссылку. Outbox pattern + Debezium для надёжной публикации событий из БД.»

---

## Чек-лист

- [ ] Объяснить: топик, партиция, offset, consumer group
- [ ] Понимать, что порядок только внутри партиции
- [ ] Знать, как ключ влияет на партиционирование
- [ ] Различать at-most/at-least/exactly-once
- [ ] Уметь настроить exactly-once в Kafka
- [ ] Знать про acks (0/1/all) и min.insync.replicas
- [ ] Объяснить idempotent producer
- [ ] Понимать rebalance и его триггеры
- [ ] Знать, как DLQ обрабатывать ошибки
- [ ] Объяснить lag и почему его мониторить
- [ ] Различать retention и log compaction
- [ ] Помнить про опасность auto-commit
- [ ] Знать про max.poll.interval.ms и long-running обработку
- [ ] Понимать связь Kafka + Outbox + Debezium
- [ ] Помнить, что Avro/Schema Registry лучше для production
