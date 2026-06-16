# 4. Stream API

> Stream API — обязательный навык middle Java. Если на собеседовании увидят, что вы пишете цикл вместо `.stream()...collect(...)` для коллекций — будут вопросы. Но и обратное страшнее: вижу middle, который параллельный поток на 5 элементах с side effects запускает — и сразу даунгрейд.

---

## Что такое Stream

**Stream** — это поток данных, через который можно пропустить цепочку операций (фильтр, маппинг, сортировка, агрегация) и получить результат.

**ВАЖНО**: Stream — НЕ коллекция. Это:
- **Описание вычисления**, а не данные.
- **Lazy** — ничего не происходит, пока не вызвана терминальная операция.
- **Одноразовый** — нельзя пройти по нему дважды.
- Не модифицирует источник.

**Создание**:
```java
Stream<Integer> s1 = List.of(1,2,3).stream();
Stream<Integer> s2 = Stream.of(1,2,3);
IntStream s3 = IntStream.range(0, 10);
Stream<String> s4 = Files.lines(Path.of("a.txt"));   // lazy чтение файла!
Stream<Integer> s5 = Stream.iterate(1, x -> x * 2);  // бесконечный
```

---

## Анатомия pipeline

```
[Source] -> [intermediate] -> [intermediate] -> ... -> [TERMINAL]
list      filter           map                       collect
```

- **Intermediate** (промежуточные): возвращают Stream. Ленивые — не выполняются сразу. Примеры: `filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`, `skip`, `peek`.
- **Terminal** (терминальные): запускают pipeline и возвращают результат (или void). Примеры: `collect`, `reduce`, `forEach`, `count`, `toArray`, `findFirst`, `anyMatch`.

Без терминальной операции **ничего не происходит**:
```java
list.stream().peek(System.out::println);   // НЕ напечатает ничего
list.stream().peek(System.out::println).count();  // напечатает
```

---

## Разбор вопросов

### 318. Преимущества Stream

- Декларативность: «что» а не «как».
- Композиция операций.
- Лёгкий переход к параллельному выполнению.
- Лаконичность.

**Не преимущества**:
- НЕ всегда быстрее цикла (часто медленнее на 10-30% из-за boxing и аллокаций).
- НЕ заменяет циклы — там, где нужен break/continue со сложной логикой, цикл понятнее.

### 319. Intermediate vs Terminal

См. выше. Запомните: intermediate возвращает Stream, terminal — результат или void.

### 320-322. filter, map, collect

```java
List<String> result = users.stream()
    .filter(u -> u.getAge() >= 18)
    .map(User::getName)
    .collect(Collectors.toList());   // или .toList() в Java 16+
```

- `filter(Predicate)` — оставляет элементы, удовлетворяющие условию.
- `map(Function)` — превращает каждый элемент в другой.
- `collect(Collector)` — собирает в коллекцию.

### 323. Collectors — встроенные

```java
.collect(Collectors.toList())                // List (mutable до Java 16)
.collect(Collectors.toSet())                 // Set
.collect(Collectors.toMap(k, v))             // Map
.collect(Collectors.toUnmodifiableList())    // immutable
.collect(Collectors.joining(", ", "[", "]")) // "1, 2, 3" → "[1, 2, 3]"
.collect(Collectors.counting())              // Long
.collect(Collectors.summingInt(...))         // сумма
.collect(Collectors.averagingDouble(...))    // среднее
.collect(Collectors.groupingBy(User::getCity))           // Map<City, List<User>>
.collect(Collectors.groupingBy(User::getCity, Collectors.counting()))  // Map<City, Long>
.collect(Collectors.partitioningBy(u -> u.getAge() > 18))  // Map<Boolean, List<User>>
```

### 324-325. flatMap vs map

`map` — 1 → 1: каждый элемент превращается в один.
`flatMap` — 1 → N: каждый элемент превращается в Stream, потоки **склеиваются**.

```java
List<List<Integer>> nested = List.of(List.of(1,2), List.of(3,4));
nested.stream().map(l -> l.stream());   // Stream<Stream<Integer>> — плохо
nested.stream().flatMap(l -> l.stream()); // Stream<Integer> [1,2,3,4]

// Все слова из всех предложений:
List<String> words = sentences.stream()
    .flatMap(s -> Arrays.stream(s.split(" ")))
    .collect(Collectors.toList());
```

### 326-330. Параллельные стримы

```java
list.parallelStream().filter(...).collect(toList());
list.stream().parallel().filter(...);
```

**Под капотом**: `ForkJoinPool.commonPool()`. Количество потоков = `Runtime.availableProcessors() - 1`.

**Когда выгодно**:
- Источник хорошо делится (ArrayList, массивы — да; LinkedList, Files.lines — нет).
- Каждый элемент дорого обрабатывается (тяжёлые вычисления).
- Размер большой (тысячи+).
- Нет shared state.

**Когда НЕ выгодно** (90% случаев):
- Маленькие коллекции.
- Лёгкие операции.
- I/O внутри (заблокирует commonPool — пострадает всё приложение).
- `findFirst` (тяжелее в parallel из-за порядка).

**Опасности**:
- **Shared mutable state** — race condition:
  ```java
  List<Integer> result = new ArrayList<>();
  list.parallelStream().forEach(result::add);   // ❌ CME / лост элементы
  ```
  Решение: `.collect(toList())` или `Collections.synchronizedList()` или `ConcurrentLinkedQueue`.
- **Использует commonPool** — если внутри stream сделать что-то блокирующее, заблокируете глобальный пул, и это убьёт `CompletableFuture.runAsync` в других местах.

### 331-333. Side effects

```java
List<Integer> sum = new ArrayList<>();
list.stream().forEach(sum::add);   // ❌ side effect
```

Внутри stream-операций (filter/map/forEach) **нельзя** изменять внешнее состояние:
- В параллельном — race condition.
- В sequential — работает, но это запах. Используйте `collect` или `reduce`.

**Правильно**:
```java
List<Integer> result = list.stream().collect(toList());
int total = list.stream().mapToInt(Integer::intValue).sum();
```

### 334-335. reduce vs collect

**reduce** — свёртка в **одно значение**:
```java
int sum = list.stream().reduce(0, Integer::sum);
Optional<Integer> max = list.stream().reduce(Integer::max);
```

**collect** — мутабельная свёртка через накопитель:
```java
List<Integer> list = stream.collect(toList());
```

Принцип: `reduce` подразумевает иммутабельное накопление (плохо для коллекций — создавать копию на каждый элемент), `collect` — мутабельное (хорошо).

### 336. peek

`peek(Consumer)` — промежуточная операция, выполняет действие над элементом и пропускает дальше. **Только для отладки!**

```java
list.stream()
    .peek(x -> log.debug("before filter: {}", x))
    .filter(x -> x > 0)
    .peek(x -> log.debug("after filter: {}", x))
    .collect(toList());
```

**Не используйте peek для side effects** в продакшн-коде — JVM может оптимизировать peek (если результат не нужен) и не выполнить его.

### 337. Повторное использование Stream

**Нельзя**. После терминальной операции stream закрыт.

```java
Stream<Integer> s = list.stream();
s.count();              // ok
s.count();              // IllegalStateException: stream has already been operated upon
```

Решение: создавайте stream заново через `Supplier<Stream<T>>`:
```java
Supplier<Stream<Integer>> supplier = () -> list.stream();
supplier.get().count();
supplier.get().filter(...).collect(toList());
```

### 338-339. Lazy evaluation

Intermediate операции **не выполняются** до терминальной. Это даёт оптимизации:

```java
list.stream()
    .map(x -> { System.out.println("map " + x); return x * 2; })
    .filter(x -> { System.out.println("filter " + x); return x > 5; })
    .findFirst();
```

Если первый прошёл filter — остальные не маппятся. Это **fusion**: операции склеиваются и применяются к каждому элементу подряд.

### 340-341. distinct, sorted, limit, skip, short-circuiting

- `distinct()` — удаляет дубликаты (через equals/hashCode). Stateful — должен помнить виденные.
- `sorted()` — сортирует. Stateful — должен собрать всё перед сортировкой.
- `limit(n)` — берёт первые n. Short-circuit — может прекратить раньше.
- `skip(n)` — пропускает первые n.

**Short-circuiting** — операции, которые могут завершить pipeline раньше. Это `limit`, `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`. Особенно важно для бесконечных стримов:

```java
Stream.iterate(1, x -> x + 1)
    .filter(x -> x % 7 == 0)
    .limit(5)
    .forEach(System.out::println);   // 7 14 21 28 35
```

### 342-343. anyMatch, allMatch, noneMatch, findFirst, findAny

```java
boolean any = list.stream().anyMatch(x -> x > 0);   // хоть один?
boolean all = list.stream().allMatch(x -> x > 0);   // все?
boolean none = list.stream().noneMatch(x -> x > 0); // ни один?

Optional<Integer> first = list.stream().filter(x -> x > 0).findFirst();
Optional<Integer> any2 = list.parallelStream().filter(x -> x > 0).findAny();
// findAny в parallel — быстрее, не гарантирует порядок
```

### 344-345. Stream → Map, коллизии

```java
Map<Integer, String> map = users.stream()
    .collect(Collectors.toMap(User::getId, User::getName));
```

Если будут **дубликаты ключей** → `IllegalStateException: Duplicate key`.

Решение — merge function:
```java
.collect(Collectors.toMap(
    User::getId,
    User::getName,
    (existing, replacement) -> existing));   // оставить первое
```

Или сгруппировать:
```java
.collect(Collectors.groupingBy(User::getCity));
```

### 346. Optional в Stream

```java
List<Optional<User>> users = ids.stream().map(this::findUser).collect(toList());

// Только присутствующие, развёрнутые:
List<User> presentUsers = ids.stream()
    .map(this::findUser)
    .flatMap(Optional::stream)        // Java 9+ — пустой / [user]
    .collect(toList());

// До Java 9:
.filter(Optional::isPresent).map(Optional::get)
```

---

## Дополнения

### Дополнительные Collectors

```java
Collectors.toUnmodifiableList()             // immutable
Collectors.toUnmodifiableMap(k, v)
Collectors.toUnmodifiableSet()

Collectors.toConcurrentMap(k, v)            // для parallel stream

Collectors.collectingAndThen(
    Collectors.toList(),
    Collections::unmodifiableList)           // обернуть результат

Collectors.mapping(User::getName, toList())  // вложенный
Collectors.filtering(u -> u.isActive(), toList())
Collectors.reducing(0, Integer::sum)

Collectors.teeing(                           // Java 12+: два collector → BiFunction
    summingInt(...),
    counting(),
    (sum, cnt) -> sum / cnt)
```

### Stream.iterate, Stream.generate, Stream.concat

```java
// iterate бесконечный
Stream.iterate(1, x -> x * 2).limit(10);

// iterate с условием (Java 9+)
Stream.iterate(1, x -> x < 100, x -> x * 2);

// generate (supplier, бесконечный)
Stream.generate(Math::random).limit(10);

// empty
Stream.empty();

// of single
Stream.ofNullable(maybeNull);   // 1 или 0 элементов

// concat
Stream.concat(s1, s2);
```

### forEach vs forEachOrdered

```java
list.parallelStream().forEach(System.out::println);          // порядок не гарантирован
list.parallelStream().forEachOrdered(System.out::println);   // последовательно, медленнее
```

### Stream.Builder

Когда элементы добавляются динамически:
```java
Stream.Builder<Integer> b = Stream.builder();
if (cond) b.add(1);
b.add(2);
Stream<Integer> s = b.build();
```

### takeWhile / dropWhile (Java 9+)

```java
Stream.of(1,2,3,4,5,1,2).takeWhile(x -> x < 4);   // 1,2,3 — до первого нарушения
Stream.of(1,2,3,4,5,1,2).dropWhile(x -> x < 4);   // 4,5,1,2 — пропустить пока true
```

Полезно на отсортированных стримах.

### Stream и Optional

```java
Optional<User> u = userRepo.findById(id);
u.stream().map(User::getName);   // Java 9+: Optional → Stream (0 или 1)
```

### Что иногда спрашивают

- **Может ли Stream быть infinite?** — да, `Stream.iterate`/`generate`. Без `limit` некоторые терминальные операции зависнут.
- **Что вернёт `Stream.empty().reduce(0, Integer::sum)`?** — 0 (identity).
- **Что вернёт `Stream.empty().reduce(Integer::sum)`?** — `Optional.empty()`.
- **Можно ли передать Stream в метод и потом снова использовать?** — нет, одноразовый.

### Производительность

- Stream **обычно медленнее** ручного цикла на 10-30% (boxing, lambda аллокации).
- На hot path — простой for-цикл.
- `IntStream.range` или массивы примитивов быстрее `Stream<Integer>`.

---

## Подводные камни

### 1. `.toList()` (Java 16+) возвращает immutable

```java
List<Integer> a = list.stream().collect(Collectors.toList()); // mutable ArrayList
List<Integer> b = list.stream().toList();                     // immutable
b.add(4);   // UnsupportedOperationException
```

### 2. groupingBy возвращает mutable

```java
Map<City, List<User>> m = users.stream()
    .collect(Collectors.groupingBy(User::getCity));
// m и список внутри — mutable.
```

### 3. boxing в IntStream → Stream<Integer>

```java
IntStream.range(0, 1_000_000)
    .filter(x -> x % 2 == 0)
    .boxed()             // ← все в Integer, дорого
    .collect(toList());
```

Если можно — оставайтесь в `IntStream/LongStream/DoubleStream` (примитивные стримы).

### 4. `Stream.iterate` бесконечный — без limit зависнет

```java
Stream.iterate(1, x -> x + 1).forEach(System.out::println);   // вечный цикл
Stream.iterate(1, x -> x < 100, x -> x + 1)   // Java 9+: с условием выхода
```

### 5. parallelStream вне commonPool

`parallelStream` использует общий пул на всё JVM. Если хотите свой — оберните в submit:
```java
ForkJoinPool myPool = new ForkJoinPool(4);
myPool.submit(() -> list.parallelStream()...).get();
```

### 6. Sequential vs Parallel и порядок

```java
list.stream().findFirst();           // первый по порядку
list.parallelStream().findFirst();   // тоже первый, но дороже
list.parallelStream().findAny();     // любой, дешевле
```

`forEach` в parallel не сохраняет порядок. Нужен порядок — `forEachOrdered`.

### 7. sorted на бесконечном стриме = зависание

`sorted` должен собрать всё. Бесконечный → OOM.

### 8. `Stream<Integer>` vs `IntStream` — sum

`Stream<Integer>.reduce(0, Integer::sum)` работает, но boxing.
`IntStream.sum()` — нативно, быстрее.

```java
int s = list.stream().mapToInt(Integer::intValue).sum();
```

### 9. peek в JVM может быть оптимизирован

```java
list.stream().peek(x -> log("seen " + x)).count();  // peek может не выполниться
```

Java 9+ оптимизирует count для коллекций известного размера. Не полагайтесь на peek в продакшне.

### 10. `findFirst` в parallel — не оптимизация

`findFirst` в parallel требует синхронизации (надо знать порядок). На большом стриме `findFirst()` в parallel может быть **медленнее** sequential.

---

## Что рассказать на собеседовании — заготовка

> «Stream — это ленивый pipeline вычислений. Промежуточные операции типа filter/map не выполняются, пока не вызвана терминальная (collect, reduce, forEach). Это даёт fusion и short-circuiting — например, findFirst после filter обработает только нужный минимум. Параллельные стримы использую осторожно: они идут через общий ForkJoin pool, в нём нельзя блокироваться, и они выгодны только при большом N и тяжёлых операциях без shared state. Side effects (изменение внешней переменной) внутри stream — это запах: в параллельном race condition, в sequential — нечитаемо. Вместо forEach с мутацией — collect или reduce. Stream одноразовый — если нужно несколько раз, делаю Supplier<Stream>. Для примитивов беру IntStream/LongStream, чтобы не было boxing.»

---

## Чек-лист

- [ ] Различать intermediate и terminal операции
- [ ] Объяснить lazy evaluation и short-circuiting
- [ ] Показать разницу map / flatMap на примере
- [ ] Знать основные Collectors (toMap с merge function, groupingBy, joining)
- [ ] Понимать опасности parallelStream (commonPool, shared state, блокировки)
- [ ] Помнить, что Stream одноразовый и как обойти через Supplier
- [ ] Знать, что toList() (Java 16) даёт immutable, а Collectors.toList() — mutable
- [ ] Объяснить, почему side effects во forEach — антипаттерн
- [ ] Уметь решить дубликаты при toMap через mergeFunction
- [ ] Знать про IntStream/LongStream для производительности
