# 26. Логирование и мониторинг

> Если в проде что-то падает в 3 утра, и нет логов и метрик — middle не справится. На собеседовании спрашивают: уровни логирования, SLF4J vs Logback, MDC, что такое distributed tracing, как настроить Prometheus + Grafana. Это базовый навык observability.

---

## Зачем логирование

- **Debugging** в проде.
- **Audit** — кто что сделал.
- **Алерты** — нашли паттерн ERROR → алертим.
- **Аналитика** — статистика поведения.

**Не для**:
- Метрик (используйте метрики).
- Бизнес-данных (логи могут потеряться/обрезаться).

---

## Стек логирования в Java

### SLF4J + Logback (стандарт)

**SLF4J** — facade (interface). Ваш код пишет на SLF4J. В runtime подключается конкретная реализация.

**Logback** — реализация, наследник Log4j от того же автора. Default в Spring Boot.

**Log4j2** — конкурент, более производительный. Используется в Spring Boot опционально (исключите logback, добавьте log4j2).

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class OrderService {
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);
    // Lombok: @Slf4j class OrderService { ... }   // тогда log доступен автоматически

    public void place(Order o) {
        log.info("Placing order id={}", o.getId());
    }
}
```

### Зачем facade

- Не привязан к конкретной библиотеке.
- Lazy evaluation параметров: `log.debug("x = {}", computeExpensive())` — `computeExpensive()` **вычислится** в любом случае. Чтобы лениво — `log.debug("x = {}", supplier::get)` (с Lambda).
- На самом деле — конкатенация выполняется только если уровень включён:
```java
log.debug("x = " + heavyToString());   // ❌ конкатенация всегда
log.debug("x = {}", heavyToString());  // ❌ heavyToString() всегда
log.debug("x = {}", obj);              // ✓ obj.toString() только если debug включён
```

### Logback конфигурация

`logback-spring.xml` (или `logback.xml`):
```xml
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>app.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>app-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>100MB</maxFileSize>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d %level [%X{traceId}] %logger - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="STDOUT"/>
    </root>

    <logger name="com.example" level="DEBUG"/>
</configuration>
```

В Spring Boot — обычно `application.yml`:
```yaml
logging:
  level:
    root: INFO
    com.example: DEBUG
    org.hibernate.SQL: DEBUG
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%X{traceId}] %logger{36} - %msg%n"
  file:
    name: app.log
```

---

## Уровни логирования

| Уровень | Когда |
|---------|-------|
| **TRACE** | Очень детальный, обычно в проде выключен. Внутри циклов, "вошли в метод". |
| **DEBUG** | Полезно для разработки, в проде выключен или только для отладки. |
| **INFO** | Стандартное событие: "сервер стартовал", "обработан заказ". |
| **WARN** | Что-то пошло не так, но восстановили или продолжаем. "Cache miss и пошли в БД". |
| **ERROR** | Ошибка, требующая внимания. Failed transaction, NPE. |

**Иерархия**: настройка `INFO` пропускает INFO/WARN/ERROR, отбрасывает DEBUG/TRACE.

### Как правильно выбирать

- **DEBUG**: всё, что помогает понять, что произошло, но не должно быть в проде по умолчанию.
- **INFO**: ключевые бизнес-события (запросы / заказы / стартап).
- **WARN**: что-то странное, но не критично. Превышение тайм-аута, retry.
- **ERROR**: исключения, не обработанные, или обработанные с проблемой для бизнеса.

**Антипаттерны**:
- `log.error("user not found")` — это not error, это бизнес-кейс → INFO/WARN.
- Логировать каждый GET-запрос на INFO в high-load API → мусор.

---

## MDC (Mapped Diagnostic Context)

Контейнер для **контекста запроса** в текущем потоке (ThreadLocal под капотом).

```java
MDC.put("traceId", UUID.randomUUID().toString());
MDC.put("userId", String.valueOf(currentUser.getId()));
try {
    log.info("Started processing");   // MDC значения попадут в %X{traceId}
} finally {
    MDC.clear();
}
```

В паттерне Logback: `%X{traceId}` — значение из MDC.

**Spring Boot 3 + Micrometer Tracing** — автоматически кладёт `traceId` в MDC.

**Опасность MDC**: ThreadLocal → в пуле потоков значение **остаётся** после возврата → следующий запрос унаследует. Всегда `MDC.clear()` в finally или используйте Filter, который чистит.

В `@Async` / `CompletableFuture` — MDC **теряется** при смене потока. Решения:
- `DelegatingMdcExecutor` (custom).
- Reactor — `ReactorContextHolder`.

---

## Хорошие практики логирования

### 1. Параметризация

```java
log.info("User {} logged in from {}", user, ip);   // ✓
log.info("User " + user + " logged in from " + ip);   // ❌
```

### 2. Исключения

```java
catch (Exception e) {
    log.error("Failed to process order {}", orderId, e);   // e последним → stack trace
}
```

Не теряйте stack trace:
```java
log.error("Failed: " + e.getMessage());   // ❌ потеряли где
log.error("Failed", e);                    // ✓
```

### 3. Не логировать чувствительное

- Пароли, токены, API-ключи.
- PII (имена, email, телефоны) — в зависимости от GDPR/политики.
- Полные тела HTTP-запросов с auth.

### 4. Логировать на уровне абстракции

```java
log.info("Order {} created with {} items", id, items.size());   // ✓
log.info("UPDATE orders SET status = ? WHERE id = ?");           // ❌ — детали БД
```

### 5. Structured logging (JSON)

```json
{"timestamp":"...","level":"INFO","traceId":"abc","message":"Order created","orderId":123}
```

Лучше для машинной обработки (ELK, Splunk). В Logback — `logstash-logback-encoder`.

```xml
<appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
</appender>
```

В Spring Boot 3.4+:
```yaml
logging.structured.format.console: ecs    # или logstash, gelf
```

### 6. Async appenders

Запись логов в файл/сокет может быть медленной → мешает рабочему потоку. **AsyncAppender** — буферизирует в очередь, отдельный поток пишет.

```xml
<appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>10000</queueSize>
    <appender-ref ref="FILE"/>
</appender>
```

Опасность: если приложение упадёт — буфер потеряется.

---

## Метрики

### 4 типа метрик (Prometheus)

| Тип | Что | Пример |
|-----|-----|--------|
| **Counter** | Только растёт | requests_total, errors_total |
| **Gauge** | Произвольное число | jvm_memory_used, queue_size, temperature |
| **Histogram** | Распределение значений | http_request_duration_seconds |
| **Summary** | Quantiles | latency p99, p95 |

### Micrometer

Facade для метрик в Java (как SLF4J для логов). Поддерживает Prometheus, Datadog, New Relic, etc.

```java
@Service
public class OrderService {
    private final Counter ordersCreated;
    private final Timer placeTimer;

    public OrderService(MeterRegistry registry) {
        this.ordersCreated = Counter.builder("orders.created")
            .tag("region", "eu-west-1")
            .register(registry);
        this.placeTimer = Timer.builder("orders.place")
            .register(registry);
    }

    public void place(Order o) {
        placeTimer.record(() -> {
            doPlace(o);
            ordersCreated.increment();
        });
    }
}
```

В Spring Boot — автоматически собираются JVM, HTTP, DB метрики.

### Spring Boot Actuator

Endpoints для observability:
- `/actuator/health` — health checks (DB, Kafka, Redis).
- `/actuator/info` — версия, build info.
- `/actuator/metrics` — метрики.
- `/actuator/prometheus` — в Prometheus формате.
- `/actuator/loggers` — runtime изменение уровней!
- `/actuator/heapdump` — heap dump.
- `/actuator/threaddump` — thread dump.

В проде ограничьте доступ:
```yaml
management.endpoints.web.exposure.include: health,prometheus,info
management.endpoint.health.show-details: when-authorized
```

### Prometheus

Pull-based: Prometheus сам опрашивает `/actuator/prometheus`.

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'my-app'
    scrape_interval: 15s
    static_configs:
      - targets: ['app:8080']
```

PromQL:
```
rate(http_requests_total[5m])              # запросов в сек за 5 мин
sum by (status) (rate(http_requests_total[5m]))
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```

### Grafana

Визуализация: дашборды по PromQL-запросам, алерты.

### ELK Stack (Elasticsearch + Logstash + Kibana)

Для логов:
- **Elasticsearch** — поиск/хранение.
- **Logstash** — парсинг/трансформация (часто заменяется на **Filebeat** + Elasticsearch ingest).
- **Kibana** — UI.

Современная альтернатива — **Loki + Grafana** (легче, не строит полный индекс).

### Distributed Tracing

Цель: проследить путь запроса через цепочку сервисов.

**Основа**: каждый запрос получает `trace_id`. Каждый "кусок" работы — `span` (parent-child).

Стандарт: **OpenTelemetry** (вытеснил Zipkin и Jaeger как стандарт API/SDK).

Backend-ы: **Jaeger**, **Zipkin**, **Tempo**, **Datadog APM**, **New Relic**.

Spring Boot 3:
```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

Автоматически инструментирует:
- HTTP server (Spring MVC).
- HTTP client (RestTemplate, WebClient).
- JDBC (через Micrometer).
- Kafka.

Trace_id автоматически попадает в MDC → видно в логах.

---

## Correlation ID

Один и тот же `traceId` идёт через все сервисы. Передаётся через HTTP header (стандарт: `traceparent` от W3C Trace Context). В Kafka — через headers.

Зачем: связать логи нескольких сервисов одного запроса.

---

## Алертинг

В Prometheus — Alertmanager:
```yaml
groups:
- name: app
  rules:
  - alert: HighErrorRate
    expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
    for: 10m
    annotations:
      summary: "High error rate"
```

В Grafana — alerts.

Правила:
- Алерты — **actionable** (что-то конкретное делать). "CPU 60%" в 3 ночи — не actionable.
- **Symptom-based** (пользователь страдает: latency, errors), не cause-based (CPU, disk).
- **Runbook** в алерте.

---

## Ротация логов

`Logback` SizeAndTimeBasedRollingPolicy:
- По размеру и по дате.
- `maxHistory` — сколько архивов хранить.
- `totalSizeCap` — общий лимит размера.

В Docker / K8s обычно — stdout, ротацию делает контейнерный runtime.

---

## Разбор вопросов

### 588-590. Зачем логировать, SLF4J, Logback, Log4j2
См. выше.

### 591-592. Уровни и как выбирать
См. выше.

### 593-594. MDC и trace через сервисы
См. выше.

### 595. Плохие практики
- Логировать пароли/токены.
- `e.printStackTrace()` в проде.
- Глотать exception и логировать "error" без stack trace.
- INFO в горячих циклах.

### 596. Structured logging
См. выше.

### 597-599. Micrometer, метрики
См. выше.

### 600-602. Prometheus, Grafana, ELK
См. выше.

### 603-604. Distributed tracing, correlation ID
См. выше.

### 605. Ротация логов
См. выше.

### 606. Алертинг
См. выше.

---

## Подводные камни

### 1. `log.debug` со сложной конкатенацией

```java
if (log.isDebugEnabled()) {
    log.debug("data: " + heavyToString());
}
```

Если есть сложное вычисление — оберните в guard или используйте Supplier:
```java
log.atDebug().setMessage("data: {}").addArgument(() -> heavyToString()).log();   // SLF4J 2.0+
```

### 2. `log.error(e)` без сообщения

`log.error(e)` пытается передать `e.toString()` как message. Получите только класс исключения. Используйте:
```java
log.error("Something failed", e);
```

### 3. MDC в пуле

```java
MDC.put("traceId", id);
// обработка
// забыли clear → следующий запрос унаследует
```

Используйте Filter / Interceptor с `try/finally`.

### 4. MDC и async

`@Async`-метод теряет MDC. Spring Cloud Sleuth / Micrometer Tracing решает это.

### 5. JVM metrics + Prometheus

Без `micrometer-registry-prometheus` Spring Boot не отдаёт `/actuator/prometheus`. Не забудьте подключить.

### 6. Cardinality в метриках

```java
counter.increment(Tags.of("user_id", String.valueOf(userId)));   // ❌
```

Метрика с тысячами уникальных значений тэга → миллионы time series → Prometheus падает. Тэги — для **категорий** (status code), не идентификаторов.

### 7. histogram_quantile точность

Quantile считается по бакетам. Если бакеты грубые — p99 неточен. Настройте подходящие бакеты под ваш диапазон latency:
```java
Timer.builder("http.requests")
    .publishPercentileHistogram()
    .serviceLevelObjectives(Duration.ofMillis(100), Duration.ofMillis(500))
    .register(registry);
```

### 8. Логи без trace_id

Если несколько сервисов не настроены на распространение `traceparent` — потерять trace. Используйте OpenTelemetry / Sleuth, не пилите свой.

### 9. Health check проблемы

`/actuator/health` по default UP, если приложение запущено. Не проверяет, готово ли. Используйте `/health/readiness` (Spring Boot 2.3+) с проверкой БД/Kafka.

### 10. Slow log destination

Если шлёте логи в slow-сетевой destination (Splunk через HTTP) — рабочий поток ждёт. Используйте Async appender или batching.

### 11. Log explosion при ошибке

Цикл с retry, каждый раз WARN — миллион логов в минуту. Используйте rate-limiting или Sample logging.

### 12. Stack trace в response body

```java
@ExceptionHandler
public ResponseEntity<String> handle(Exception e) {
    return ResponseEntity.status(500).body(ExceptionUtils.getStackTrace(e));
}
```

Утечка информации о внутренней структуре → потенциальная уязвимость. Возвращайте generic message + лог.

---

## Что рассказать на собеседовании — заготовка

> «Логирование — SLF4J как facade, Logback как реализация (default в Spring Boot). Параметризую с {}, не конкатенацией — лениво, и при отключённом уровне не вычисляется. Stack trace через последний аргумент Throwable. Уровни: INFO — ключевые события, WARN — что-то странное, ERROR — реальная проблема. Не логирую пароли, токены, PII. MDC даёт контекст запроса через ThreadLocal — trace_id, user_id; чищу в finally, иначе утечка в пуле. В async теряется — для CompletableFuture / @Async нужен делегирующий executor или Spring Sleuth / Micrometer Tracing. Метрики через Micrometer — facade для Prometheus/Datadog. 4 типа: counter (только растёт), gauge (текущее), histogram (распределение для p99), summary. Spring Boot Actuator даёт /actuator/prometheus, /health/readiness и liveness — используются для K8s probes. Distributed tracing — OpenTelemetry стандарт, в Spring Boot 3 через Micrometer Tracing, автоинструментация HTTP / JDBC / Kafka. Trace_id в MDC — попадает в логи и связывает события через сервисы. Алертинг — на симптомы (errors, latency), не на причины (CPU). Кардинальность тегов в Prometheus критична — не делать user_id тэгом, иначе миллионы time series.»

---

## Чек-лист

- [ ] Знать иерархию SLF4J / Logback / Log4j2
- [ ] Различать уровни логирования и когда какой
- [ ] Уметь параметризовать сообщения через `{}`
- [ ] Помнить, что Throwable передаётся последним
- [ ] Объяснить MDC и зачем он
- [ ] Знать про MDC.clear() в finally
- [ ] Понимать distributed tracing и trace_id
- [ ] Знать OpenTelemetry как стандарт
- [ ] Различать 4 типа метрик
- [ ] Уметь использовать Micrometer
- [ ] Знать про Spring Boot Actuator endpoints
- [ ] Помнить про /health/readiness и liveness
- [ ] Понимать, почему cardinality важна для Prometheus
- [ ] Знать про structured logging (JSON)
- [ ] Помнить про async appenders
- [ ] Понимать principle "алерты на симптомы"
