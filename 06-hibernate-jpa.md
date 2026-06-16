# 6. Hibernate / JPA

> Если в проекте используется Hibernate/JPA — про N+1 спросят гарантированно. Также любят жизненный цикл entity, разницу persist/merge, кэш первого уровня. Это блок, где новичка от middle отделяет умение объяснить, как ORM работает «под капотом».

---

## Что такое JPA и Hibernate

- **JPA (Jakarta Persistence API)** — стандарт (спецификация) ORM в Java. Только интерфейсы и аннотации (`EntityManager`, `@Entity`, `@OneToMany`).
- **Hibernate** — реализация JPA (плюс свои фичи: `Session`, `Criteria API` исторически, кэш 2L). Самая популярная.
- **Spring Data JPA** — обёртка над JPA, генерирующая реализации репозиториев по сигнатурам методов.

**Главная идея ORM**: вы работаете с объектами, фреймворк генерирует SQL.

```java
@Entity
class User {
    @Id @GeneratedValue Long id;
    String name;
    @OneToMany(mappedBy = "user") List<Order> orders;
}

User u = em.find(User.class, 1L);   // SELECT * FROM users WHERE id=1
u.setName("Vasya");                  // UPDATE на flush'е
```

---

## Жизненный цикл Entity

```
            new           
              │           
        ┌─────▼─────┐ persist()  ┌─────────────┐
        │ Transient │───────────▶│ Persistent  │
        │ (new)     │            │ (managed)   │
        └───────────┘            └──────┬──────┘
              ▲                  detach │  ▲ merge
              │                         ▼  │
              │                  ┌──────────┐
              │                  │ Detached │
              │                  └──────────┘
              │  remove
        ┌─────┴─────┐
        │  Removed  │
        └───────────┘
```

| Состояние | Описание |
|-----------|----------|
| **Transient** | `new User()` — обычный объект, Hibernate не знает о нём |
| **Persistent** (managed) | Находится в PersistenceContext, изменения отслеживаются, синхронизируются с БД |
| **Detached** | Был managed, но контекст закрыт или `detach()` вызвано. В памяти объект есть, но Hibernate не отслеживает |
| **Removed** | Помечен на удаление через `remove()`, ждёт `flush` |

Переходы:
- `persist(entity)`: transient → persistent
- `remove(entity)`: persistent → removed
- `detach(entity)` / закрытие EntityManager: persistent → detached
- `merge(entity)`: detached → persistent (возвращает НОВЫЙ managed-объект!)
- `find(id)`: загрузка → persistent

---

## Разбор вопросов

### 104. Проблема N+1

Самая частая ловушка. Запрашиваем список юзеров, для каждого лениво подгружаются заказы — получаем 1 (на юзеров) + N (на каждого юзера) запросов.

```java
@OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
List<Order> orders;

List<User> users = em.createQuery("SELECT u FROM User u", User.class).getResultList();
// 1 запрос: SELECT * FROM users
for (User u : users) {
    System.out.println(u.getOrders().size());
    // N запросов: SELECT * FROM orders WHERE user_id = ?
}
```

**Как решать**:
1. **JOIN FETCH** в JPQL:
   ```java
   "SELECT u FROM User u LEFT JOIN FETCH u.orders"
   ```
2. **EntityGraph**:
   ```java
   @EntityGraph(attributePaths = {"orders"})
   List<User> findAll();
   ```
3. **@BatchSize**: загрузить не по 1, а пачками:
   ```java
   @OneToMany @BatchSize(size = 50) List<Order> orders;
   // 1 + N/50 запросов
   ```
4. **DTO Projection** — взять только нужное:
   ```java
   "SELECT new com.UserDto(u.id, u.name, COUNT(o)) FROM User u LEFT JOIN u.orders o GROUP BY u"
   ```

### 105-107. Lazy vs Eager, LazyInitializationException

- **LAZY** — отложенная загрузка: связанные сущности грузятся при первом обращении.
- **EAGER** — сразу при загрузке родителя.

По умолчанию:
- `@OneToMany`, `@ManyToMany` — LAZY
- `@OneToOne`, `@ManyToOne` — **EAGER** (ловушка!)

**Правило**: **всегда LAZY**. Eager → лишние запросы и невозможность управлять, что грузится. Где нужны связи — используйте JOIN FETCH в конкретном запросе.

**LazyInitializationException** — попытка обратиться к LAZY-полю **вне сессии** (контекст уже закрыт).

```java
User u;
try (EntityManager em = ...) {
    u = em.find(User.class, 1L);
}   // контекст закрыт
u.getOrders();   // LazyInitializationException
```

Решения:
- Подгрузить заранее (JOIN FETCH, EntityGraph).
- Развернуть в DTO **внутри** транзакции.
- Open Session in View (OSIV) — антипаттерн, держит сессию на весь HTTP-запрос. По умолчанию **включено** в Spring Boot — отключите: `spring.jpa.open-in-view=false`.

### 108-109. Fetch стратегии и @BatchSize

Кроме LAZY/EAGER, Hibernate поддерживает стратегии:
- **SELECT** (default LAZY) — отдельный запрос на каждую связь.
- **JOIN** — JOIN в одном запросе (EAGER часто использует это).
- **SUBSELECT** — `WHERE parent_id IN (SELECT id FROM parents WHERE …)`.
- **BATCH** — N+1 → 1 + N/batch (`@BatchSize`).

### 110-112. Жизненный цикл, кэш 1L

**Кэш первого уровня** = PersistenceContext = "карта" `Map<EntityKey, Entity>` в EntityManager-е.

Свойства:
- Один на EntityManager / Session.
- Гарантия: за время сессии один и тот же id даёт один и тот же Java-объект.
- **Repeatable reads** в рамках одной транзакции.
- **Закрывается с EntityManager**.

```java
User u1 = em.find(User.class, 1L);   // SELECT
User u2 = em.find(User.class, 1L);   // из кэша, без SELECT
assert u1 == u2;
```

### 113-114. Кэш второго уровня

**L2 cache** — общий для всех сессий, на уровне `SessionFactory`. Не включён по умолчанию.

Когда оправдан:
- Часто читаемые **редко меняемые** данные (справочники, конфиг).
- Read-mostly данные.

Не подходит для:
- Часто обновляемых данных.
- Многоинстансного приложения без распределённого кэша (Hazelcast, Infinispan).

Настройка:
```java
@Entity @Cacheable @Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
class Currency { ... }
```
```properties
spring.jpa.properties.hibernate.cache.use_second_level_cache=true
spring.jpa.properties.hibernate.cache.region.factory_class=...
```

### 115. Dirty checking

При flush Hibernate сравнивает текущее состояние managed-объектов с **снимком (snapshot)**, сделанным при загрузке. Изменённые поля → UPDATE.

```java
@Transactional
public void rename(Long id, String name) {
    User u = em.find(User.class, id);
    u.setName(name);    // никакого em.save() / merge() — это будет UPDATE на flush
}
```

Это и хорошо (просто и удобно), и плохо: загрузка всей сущности ради изменения одного поля. При большой нагрузке — нативный update быстрее.

### 116. Flush

**Flush** — синхронизация состояния PersistenceContext с БД (отправка SQL).

Когда происходит:
1. Перед commit транзакции.
2. Перед выполнением JPQL/Criteria запроса (чтобы запрос видел изменения).
3. Явно `em.flush()`.

`FlushMode`: `AUTO` (по умолчанию, как выше), `COMMIT` (только при commit), `MANUAL` (только явно).

**Внимание**: flush ≠ commit. Flush отправляет SQL, но транзакция ещё не закоммичена. Откат возможен.

### 117-118. persist / merge / refresh

**persist(entity)** — пометить transient-объект как managed. Insert будет на flush.
- Если у entity есть id → исключение или операция merge.
- Полученный объект — тот же самый.

**merge(entity)** — для detached-объектов. Hibernate:
1. Ищет в PersistenceContext объект с тем же id.
2. Если есть — копирует в него поля из переданного.
3. Если нет — загружает из БД и копирует.
4. Возвращает **managed-копию** (другой Java-объект!).

```java
User detached = new User();
detached.setId(1L);
detached.setName("Vasya");

User managed = em.merge(detached);
assert managed != detached;   // НЕ тот же объект!
```

Главная ошибка: использовать `detached` после merge — он останется detached, изменения не сохранятся.

**refresh(entity)** — перечитать состояние объекта из БД, перетереть локальные изменения.

### 119. EntityManager vs Session

`EntityManager` (JPA) — стандарт.
`Session` (Hibernate) — родной API Hibernate, наследует `EntityManager`. Имеет дополнительные методы (`saveOrUpdate`, `merge` с разной семантикой, `replicate`).

В Spring-проектах используют JPA `EntityManager`, реже разворачивают в Session через `em.unwrap(Session.class)`.

### 120-122. Оптимистическая и пессимистическая блокировка

**Оптимистическая** — поле `@Version`, при UPDATE проверяется и инкрементируется. При расхождении — `OptimisticLockException`.

```java
@Entity
class Account {
    @Id Long id;
    BigDecimal balance;
    @Version Long version;
}
// UPDATE accounts SET balance=?, version=version+1 WHERE id=? AND version=?
```

Без блокировок в БД. Подходит, когда конфликты редки.

**Пессимистическая** — БД-уровневая блокировка `SELECT ... FOR UPDATE`:

```java
em.find(Account.class, id, LockModeType.PESSIMISTIC_WRITE);
@Lock(LockModeType.PESSIMISTIC_WRITE)
Optional<Account> findById(Long id);
```

Конкуренты ждут. Подходит, когда конфликтов много или цена ошибки высокая.

### 123-124. Cascade

`CascadeType` — какие операции "проваливаются" на связанные сущности:
- `PERSIST` — сохранять детей с родителем.
- `MERGE` — мерджить детей.
- `REMOVE` — удалять детей с родителем.
- `REFRESH`, `DETACH`.
- `ALL` — всё вместе.

```java
@OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
List<Order> orders;
```

**Не ставьте CascadeType.REMOVE на @ManyToMany** — удалит "родителя" с другой стороны.

### 125. orphanRemoval

`orphanRemoval = true` — если ребёнок удалён из коллекции родителя, он будет удалён из БД.

```java
user.getOrders().remove(order);   // на flush'е DELETE FROM orders WHERE id=?
```

Без orphanRemoval — `order.user_id` станет null (FK-нарушение, если столбец NOT NULL).

### 126-127. @OneToMany, @ManyToOne, bidirectional

```java
@Entity
class User {
    @OneToMany(mappedBy = "user") List<Order> orders;
}

@Entity
class Order {
    @ManyToOne @JoinColumn(name = "user_id") User user;   // ← owning side
}
```

**Owning side** — сторона, которая знает foreign key. У `mappedBy` указывается имя поля владельца на другой стороне.

**Важно для bi-directional**: при добавлении надо синхронизировать **обе стороны**:
```java
public void addOrder(Order o) {
    orders.add(o);
    o.setUser(this);
}
```

Иначе после persist одна сторона будет видеть, другая — нет (до сброса контекста).

### 128. Бесконечная рекурсия при сериализации

```
User -> orders -> Order -> user -> orders -> ...   // StackOverflowError
```

Решения:
- DTO без связей (лучший вариант).
- `@JsonIgnore` на одной стороне.
- `@JsonManagedReference` / `@JsonBackReference` (Jackson).
- `@JsonIdentityInfo`.

### 129-132. JPQL, Criteria, JOIN FETCH, projection

**JPQL** — SQL-like язык, работающий с сущностями (не таблицами):
```java
"SELECT u FROM User u WHERE u.age > :age"
```

**Criteria API** — type-safe построение запросов в коде. Многословно, но рефакторинг-safe.

**JOIN FETCH** — fetch связи в одном SQL-запросе:
```sql
"SELECT u FROM User u LEFT JOIN FETCH u.orders WHERE u.id = :id"
```

**Projection** — DTO/tuple запросы (взять только нужные поля):
```java
"SELECT new com.UserDto(u.id, u.name) FROM User u"
```

### 133. Стратегии наследования

- **SINGLE_TABLE** (default) — все подклассы в одной таблице с discriminator-колонкой.
  - Плюс: быстро.
  - Минус: колонок много, NULL-ы.
- **JOINED** — общие поля в одной таблице, специфичные в дочерних. JOIN на чтение.
  - Плюс: нормализация.
  - Минус: медленнее.
- **TABLE_PER_CLASS** — каждый конкретный класс в своей таблице.
  - Минус: UNION ALL при polymorphic query.

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "type")
abstract class Vehicle { ... }
```

---

## Подводные камни

### 1. Equals/hashCode у Entity по id — ловушка с null id

Если equals по `id` и id `null` (несохранённый) → две новые сущности равны → одна перетрёт другую в Set/HashMap.

Решения:
- Использовать `UUID` как id, генерируемый в коде (не из БД).
- Реализовать `equals`/`hashCode` через бизнес-ключ.
- Не класть несохранённые сущности в HashSet.

### 2. `findAll()` на огромной таблице

Spring Data `findAll()` без пагинации = `SELECT * FROM ...` → OOM. Используйте `Page` / `Slice`.

### 3. Toxic combo: EAGER + N+1

`@ManyToOne` EAGER + список юзеров → на каждый юзер отдельный SELECT для company. Хотя `JOIN` обычно используется, в сложных случаях вырождается в N+1.

### 4. OSIV (Open Session in View)

Spring Boot включает по умолчанию. Сессия Hibernate держится до конца HTTP-ответа. Скрывает LazyInitializationException, но:
- Любое чтение в шаблоне/контроллере → отдельный SQL.
- Сложно отследить, что и когда грузится.
- Снижает throughput.

**Лучше**:
```properties
spring.jpa.open-in-view=false
```
И явно подгружать в сервисе с JOIN FETCH.

### 5. `save()` всегда делает merge?

В Spring Data `save()` смотрит на id:
- Если id null/0 → `persist`.
- Если id есть → `merge`.

Поэтому `save()` для updated entity возвращает **другой объект**, и его надо использовать дальше.

### 6. Bidirectional + add без синхронизации

```java
user.getOrders().add(order);   // не установили order.user
em.persist(user);              // ❌ FK NULL → ошибка
```

### 7. `@Transactional` + LAZY = всё работает; вне = LazyInit

Внутри транзакции — сессия открыта, ленивая загрузка работает. Вышли — нет.

Поэтому: либо вся работа с entity внутри `@Transactional`, либо разворачивать в DTO до выхода.

### 8. flush != commit

```java
em.flush();             // SQL отправлен в БД
throw new RuntimeException();   // транзакция откатится, изменений в БД не будет
```

### 9. Криcталические запросы из Spring Data

```java
List<User> findByOrders_Status(String status);
```

Сгенерирует JPQL. На простых случаях — удобно. На сложных — пишите `@Query`. Не пытайтесь выразить все условия через имя метода — нечитаемо.

### 10. `setMaxResults` + JOIN FETCH

```sql
"SELECT u FROM User u LEFT JOIN FETCH u.orders" + setMaxResults(10)
```
Hibernate **загрузит всех юзеров в память** и обрежет до 10, потому что не может корректно использовать SQL LIMIT с JOIN на коллекцию. Лог: `HHH000104: firstResult/maxResults specified with collection fetch; applying in memory!`.

Решение: загрузить id в первом запросе, потом по id во втором.

---

## Что рассказать на собеседовании — заготовка

> «JPA — это спецификация, Hibernate — реализация. Главная сущность — PersistenceContext, кэш 1 уровня. Все managed-объекты в нём отслеживаются, на flush сравниваются со снимком и генерируется SQL — это dirty checking. Из коробки коллекции LAZY, ToOne связи EAGER — последнее ловушка, всегда переопределяю в LAZY. Главная проблема — N+1: лечу JOIN FETCH, EntityGraph или @BatchSize. LazyInit исключаю отключением OSIV и подгрузкой в сервисе. Для редких конкурентных обновлений — @Version (оптимистическая блокировка), для частых — PESSIMISTIC_WRITE. persist для новых, merge для detached — но обязательно работаю с возвращённым объектом из merge. Equals/hashCode по id опасен — для несохранённых сущностей all-equal, ломает Set.»

---

## Чек-лист

- [ ] Объяснить жизненный цикл Entity и переходы между состояниями
- [ ] Рассказать про проблему N+1 и 4 способа её решить
- [ ] Помнить, что ToMany — LAZY, ToOne — EAGER по умолчанию
- [ ] Объяснить LazyInitializationException и почему отключить OSIV
- [ ] Разница persist / merge / save (Spring Data)
- [ ] Знать, что dirty checking делает UPDATE без вызова save
- [ ] Различать кэш 1L (на сессию) и 2L (на SessionFactory)
- [ ] Помнить, что merge возвращает НОВЫЙ объект
- [ ] Знать про @Version и пессимистические локи
- [ ] Помнить про синхронизацию обеих сторон в bidirectional связях
- [ ] Знать, что setMaxResults + JOIN FETCH → in-memory pagination
