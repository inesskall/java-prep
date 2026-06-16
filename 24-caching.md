# 24. Кэширование

> Кэш — главный инструмент производительности. На собеседовании ждут понимания: уровни (local/distributed), Spring Cache abstraction, аннотации, паттерны (cache-aside vs write-through), TTL, eviction, cache stampede, Redis vs Caffeine.

---

## Зачем кэширование

- **Уменьшить нагрузку** на БД / внешний API.
- **Снизить latency** (RAM/SSD vs сеть).
- **Сгладить пики** трафика.

**Цена**:
- Несогласованность с источником (stale data).
- Сложность инвалидации.
- Память.

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton.

---

## Виды кэширования

### Локальный (in-process)

Кэш в памяти приложения. Очень быстрый, но:
- Каждая инстанция имеет свой → разные данные.
- При рестарте теряется.

Библиотеки: **Caffeine** (текущий стандарт), **Guava Cache** (legacy), **Ehcache** (тяжёлый).

### Распределённый

Внешнее хранилище: **Redis**, **Hazelcast**, **Memcached**. Все инстанции видят одинаковые данные.

Минусы:
- Сеть (мс задержка).
- Точка отказа.
- Сложнее в эксплуатации.

### Гибридный (L1 + L2)

L1 — локальный (Caffeine), L2 — распределённый (Redis). Локальный быстрее, распределённый — для миссов.

При write — invalidate во всех instances (например, через Redis pub/sub).

---

## Уровни в приложении

- **HTTP-level**: CDN (Cloudflare), reverse proxy (Varnish, NGINX), `Cache-Control` headers.
- **Application-level**: Spring Cache (Caffeine / Redis).
- **DB-level**: query cache, materialized views.
- **Browser cache**: `Cache-Control: max-age=...`.

---

## Spring Cache Abstraction

Абстракция, не привязывает к конкретной реализации.

### Подключение

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

```java
@EnableCaching
@Configuration
class CacheConfig {}
```

По умолчанию — `ConcurrentMapCacheManager` (in-memory, без eviction). Для production — Caffeine или Redis.

### Аннотации

```java
@Cacheable("users")
public User findById(Long id) { return userRepo.findById(id).orElseThrow(); }
```

Логика прокси:
1. Берёт ключ (по умолчанию — все параметры).
2. Спрашивает кэш — есть?
3. Да → возвращает закэшированное, метод **НЕ выполняется**.
4. Нет → выполняет метод, кладёт результат в кэш, возвращает.

### @CachePut

Всегда **выполняет метод**, кладёт результат в кэш. Используется для update:
```java
@CachePut(value = "users", key = "#user.id")
public User update(User user) { return userRepo.save(user); }
```

### @CacheEvict

Удаляет из кэша:
```java
@CacheEvict("users")
public void delete(Long id) { userRepo.deleteById(id); }

@CacheEvict(value = "users", allEntries = true)
public void clearAll() {}

@CacheEvict(value = "users", beforeInvocation = true)
public void deleteAll() {}
// по default — после успешного выполнения. С beforeInvocation=true — до (на случай если метод бросит).
```

### @Caching

Для комбинации:
```java
@Caching(
    put = { @CachePut("users") },
    evict = { @CacheEvict(value = "userList", allEntries = true) }
)
public User save(User u) { return repo.save(u); }
```

### @CacheConfig

Дефолт на уровне класса:
```java
@CacheConfig(cacheNames = "users")
class UserService {
    @Cacheable     // unset cacheNames — берёт из @CacheConfig
    public User get(Long id) {...}
}
```

### Ключи

По умолчанию — `SimpleKeyGenerator`: все параметры. Хорошо для одного параметра, для нескольких — генерирует `SimpleKey`.

Кастомные ключи:
```java
@Cacheable(value = "users", key = "#id")
@Cacheable(value = "users", key = "#user.email")
@Cacheable(value = "users", key = "{#country, #city}")
@Cacheable(value = "users", key = "T(java.util.Objects).hash(#a, #b)")
```

SpEL — мощно, но осторожно: ошибки в SpEL не видны на компиляции.

### Условный кэш

```java
@Cacheable(value = "users", condition = "#id > 0")        // когда кэшировать
@Cacheable(value = "users", unless = "#result == null")   // когда НЕ кэшировать
```

---

## TTL и Eviction

Spring Cache abstraction **не предоставляет TTL** — это дело конкретного провайдера.

### Caffeine

```java
@Bean
CacheManager cacheManager() {
    CaffeineCacheManager cm = new CaffeineCacheManager("users", "orders");
    cm.setCaffeine(Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMinutes(10))
        .recordStats());
    return cm;
}
```

### Redis

```yaml
spring.cache.redis:
  time-to-live: 600000   # 10 минут
  cache-null-values: false
```

### Eviction policies

Когда кэш полон, какие записи удалять?

- **LRU (Least Recently Used)** — самые давно не используемые. Caffeine default (Window TinyLFU, гибрид).
- **LFU (Least Frequently Used)** — реже всего используемые.
- **FIFO (First In First Out)** — старейшие.
- **TTL** — по времени.
- **Random** — случайные.

Caffeine использует **TinyLFU + W-TinyLFU** — гибридный, превосходит LRU в большинстве workload-ов.

---

## Redis — что важно знать

### Структуры данных

- **String** (binary) — самое частое.
- **Hash** — Map<String, String>.
- **List** — двусвязный список.
- **Set** — множество без порядка.
- **Sorted Set (ZSet)** — Set с score, упорядоченный.
- **Stream** — append-only log (как Kafka, но в Redis).
- **HyperLogLog** — приближённый count distinct.
- **Bitmap**, **Geo**.

### Операции

Single-threaded — каждая команда атомарна.

```
SET key value EX 60
GET key
DEL key
INCR counter
HGET user:1 name
LPUSH queue task
```

### Persistence

- **RDB** — snapshot периодически. Быстро, но потеря данных между snapshot-ами.
- **AOF** (Append-Only File) — лог каждой команды. Надёжнее, медленнее.

Production обычно AOF + RDB.

### Кластеризация

- **Replication** — master + replicas. Read масштабирование.
- **Cluster** — sharding по hash slot-ам. До 1000 нод.
- **Sentinel** — failover для master.

### Redis vs Memcached

- **Redis** — структуры данных, persistence, replication. Универсальнее.
- **Memcached** — только key-value, в памяти. Проще, иногда быстрее на простых сценариях.

В 95% случаев — Redis.

---

## Caffeine — когда использовать

- Если **одна** инстанция / acceptable, что у каждой свой кэш.
- Когда нужна **очень низкая** latency (без сетевого round-trip).
- Для **L1** перед Redis.

Не подходит:
- Для общего состояния между инстанциями (используйте Redis).
- Для больших объёмов (heap ограничен).

```java
Cache<String, User> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(10, TimeUnit.MINUTES)
    .build();

User u = cache.get(id, this::loadFromDb);
```

---

## Паттерны кэширования

### Cache-Aside (Lazy Loading)

Приложение **само** управляет кэшом:
```java
User get(Long id) {
    User u = cache.get(id);
    if (u == null) {
        u = db.findById(id);
        cache.put(id, u);
    }
    return u;
}
```

Spring `@Cacheable` реализует это.

**Плюсы**: только нужные данные в кэше.
**Минусы**: первый запрос медленный.

### Read-Through

Кэш сам грузит из БД (cache provider знает источник).

### Write-Through

Запись идёт через кэш в БД одной операцией. Кэш всегда актуален.

### Write-Behind (Write-Back)

Запись только в кэш, асинхронно в БД. Быстро, но риск потери при падении кэша.

### Refresh-Ahead

Перед истечением TTL — фоновый перезапрос. Пользователь не ждёт.

Caffeine: `refreshAfterWrite(Duration)`.

---

## Cache Stampede (Thundering Herd)

**Сценарий**: ключ истёк, 1000 запросов одновременно идут в кэш, все пропускают, все грузят из БД → пиковая нагрузка.

**Решения**:
1. **Single-flight** — только один поток грузит, остальные ждут. Caffeine делает это автоматически в `get(key, loader)`.
2. **Probabilistic early expiration** — иногда обновлять до TTL.
3. **Refresh-ahead**.
4. **Lock** — distributed lock в Redis на ключ.

В Spring `@Cacheable` с Caffeine — single-flight встроен.

---

## Разбор вопросов

### 693-694. Виды кэширования
См. выше.

### 695-697. @Cacheable, @CachePut, @CacheEvict, @Caching, @CacheConfig
См. выше.

### 698-699. TTL, eviction policies
См. выше.

### 700-702. Redis
См. выше.

### 703. Caffeine vs Redis
См. выше.

### 704. Cache stampede
См. выше.

### 705-706. Консистентность с БД, write-through/write-behind/cache-aside
См. выше.

### 707. Key generation

Параметры через SpEL или собственный `KeyGenerator`:
```java
@Bean("customKeyGen") KeyGenerator gen() { return (target, m, args) -> ...; }

@Cacheable(value = "users", keyGenerator = "customKeyGen")
```

### 708. Stale data

Кэш отдаёт устаревшее. Решения:
- Короткий TTL.
- Active invalidation при обновлении (@CacheEvict).
- Event-based invalidation (Redis pub/sub).
- Версия данных в ключе (cache busting).

### 709. Инвалидация

Самая сложная часть. Подходы:
- **На запись** — `@CacheEvict` при update.
- **TTL** — рано или поздно стухнет.
- **Tag-based** — пометить связанные ключи и инвалидировать пачкой (Redis не из коробки, нужны решения).
- **Event-based** — broker уведомляет о изменении.

### 710. null значения

Caffeine **не разрешает** null значения (с 2.x). Если ваш метод может вернуть null:
```java
@Cacheable(value = "users", unless = "#result == null")
```
Или:
```java
@Cacheable("users")
public Optional<User> find(Long id) {...}
```

Кэшировать Optional — норм. Хранить `null` нельзя.

В Redis — `cache-null-values: false` рекомендуется.

### 711. Проблемы распределённого кэширования

- **Согласованность** между инстанциями приложения и кэшом.
- **Сетевая задержка**.
- **Точка отказа** — что делать, если Redis недоступен?
- **Cache stampede** на масштабе.
- **Hot key** — один ключ читают миллион раз → один shard Redis перегружен.

### 712. Hit rate

`hits / (hits + misses)` — насколько кэш полезен. 90% — отлично, 50% — задумайтесь.

Метрики в Caffeine: `cache.stats()` → CacheStats.

В Spring + Micrometer:
```java
cm.setCaffeine(Caffeine.newBuilder().recordStats());
// плюс CacheMetricsRegistrar
```

---

## Подводные камни

### 1. Self-invocation

Как и любая AOP-аннотация, `@Cacheable` не работает при вызове через `this`:
```java
public void doStuff() { findById(1L); }   // НЕ через прокси
@Cacheable("users") public User findById(Long id) {...}
```
Решения: см. файл [05](05-spring.md).

### 2. @Cacheable на private методе

Не работает (AOP-прокси не перехватит).

### 3. Кэширование мутабельных объектов

Если положили `User` и потом изменили его поле — изменения видны через кэш!
```java
User u = service.get(1L);
u.setName("X");        // ← объект в кэше тоже изменился!
User u2 = service.get(1L);
u2.getName();           // "X"
```

Используйте immutable объекты в кэше или копии.

### 4. Серилизация для Redis

Объекты для Redis должны быть сериализуемы. JdkSerializationRedisSerializer (default) — медленно и Java-only. **Jackson JSON** или **Protobuf** — лучше.

```java
@Bean
RedisCacheConfiguration redisConfig() {
    return RedisCacheConfiguration.defaultCacheConfig()
        .serializeValuesWith(SerializationPair.fromSerializer(
            new GenericJackson2JsonRedisSerializer()));
}
```

### 5. ConcurrentHashMap NEW cache key collision

`SimpleKeyGenerator` использует `SimpleKey(params)`. Если у двух методов одного класса одинаковые параметры — **тот же ключ в кэше**:

```java
@Cacheable("users") User findById(Long id) {...}
@Cacheable("users") String getName(Long id) {...}   // ← коллизия!
```

Используйте разные `cacheNames`.

### 6. @CacheEvict + транзакция

`@CacheEvict` срабатывает после метода. Если в той же транзакции что-то ещё → если транзакция откатилась, кэш уже инвалидирован.

Лучше: `@CacheEvict(beforeInvocation = false)` (default) + transactional event listener:
```java
@TransactionalEventListener(phase = AFTER_COMMIT)
void onUserUpdated(UserUpdatedEvent e) { cacheManager.getCache("users").evict(e.id()); }
```

### 7. Очень короткий TTL

TTL 5 сек = кэш на грани пользы. Лучше 1+ минуты + event-based invalidation.

### 8. Кэш в памяти и leak

Без `maximumSize` `ConcurrentMapCacheManager` растёт безгранично. В проде — обязательно Caffeine с лимитами.

### 9. Кэш + auth context

```java
@Cacheable("data")
public Data get(Long id) {...}
```
Если результат **зависит от текущего пользователя** (разрешения) → одному отдадите данные другого! Включайте user в ключ:
```java
@Cacheable(value = "data", key = "{#id, authentication.name}")
```

### 10. Cache poisoning

Внешний пользователь подбирает ключи так, чтобы заполнить кэш бесполезными данными → нужные данные эвиктятся. Лечится: rate limit, маленький bounded размер, не позволять анонимный ввод формировать ключ.

---

## Что рассказать на собеседовании — заготовка

> «Кэширование — главный инструмент производительности. Уровни: HTTP (CDN), приложение (Caffeine/Redis), БД. В Spring использую Cache Abstraction: @Cacheable читает или вычисляет и сохраняет, @CachePut всегда выполняет и сохраняет (для update), @CacheEvict удаляет (для delete). Для одной инстанции беру Caffeine — он использует TinyLFU, лучше LRU; для распределённого — Redis. Часто L1 Caffeine + L2 Redis. Cache stampede — когда 1000 запросов одновременно мисят ключ и грузят БД; Caffeine single-flight встроен. Паттерны: cache-aside (приложение управляет) — самый распространённый, Spring так и работает; write-through синхронный, write-behind асинхронный с риском потери; refresh-ahead подгружает до TTL. TTL и eviction policy задаю в конфиге провайдера, не в Spring. Гарантирую инвалидацию через @CacheEvict (после commit транзакции) или events. Мутабельные объекты в кэше опасны — мутация снаружи мутирует и в кэше. Кэширование данных, зависящих от пользователя, требует user в ключе — иначе утечка.»

---

## Чек-лист

- [ ] Знать виды кэширования: local, distributed, HTTP, БД
- [ ] Объяснить @Cacheable, @CachePut, @CacheEvict, @CacheConfig
- [ ] Помнить, что Spring Cache не задаёт TTL — это дело провайдера
- [ ] Знать минимум 3 eviction policy
- [ ] Различать Caffeine и Redis по применению
- [ ] Понимать паттерны: cache-aside, write-through, write-behind, refresh-ahead
- [ ] Объяснить cache stampede и single-flight
- [ ] Знать про hit rate как метрику
- [ ] Помнить про опасности кэширования мутабельных объектов
- [ ] Помнить про user в ключе для auth-зависимых данных
- [ ] Уметь обходить self-invocation для @Cacheable
- [ ] Знать про @CacheEvict и транзакции (TransactionalEventListener)
- [ ] Помнить про cache poisoning и hot key
