# 12. CompletableFuture и асинхронность

> CompletableFuture спрашивают, когда в проекте есть микросервисы / параллельные запросы. Главные ловушки: используют commonPool по умолчанию, не разбираются с обработкой ошибок (handle vs exceptionally vs whenComplete), путают thenApply и thenCompose.

---

## Что такое CompletableFuture

`Future<T>` (Java 5) — обещание результата, но **нельзя**:
- Подписаться на завершение (callback).
- Скомбинировать несколько Future.
- Завершить вручную.
- Обработать исключение неблокирующе.

`CompletableFuture<T>` (Java 8) исправляет всё это: это **Future + composability + callbacks + manual completion**.

```java
CompletableFuture<String> f = CompletableFuture.supplyAsync(() -> "hello")
    .thenApply(s -> s + " world")
    .thenAccept(System.out::println);   // печатает "hello world"
```

---

## Минимальная карта методов

| Цель | Метод | Возврат |
|------|-------|---------|
| Создать готовый | `completedFuture(v)` | CF<T> |
| Создать с задачей | `supplyAsync(Supplier)` | CF<T> |
| Создать с задачей void | `runAsync(Runnable)` | CF<Void> |
| Transform | `thenApply(Function)` | CF<R> |
| Flat-map (CF→CF) | `thenCompose(Function<T, CF<R>>)` | CF<R> |
| Side effect with result | `thenAccept(Consumer)` | CF<Void> |
| Side effect no result | `thenRun(Runnable)` | CF<Void> |
| Combine two | `thenCombine(other, BiFunction)` | CF<R> |
| Two side effects | `thenAcceptBoth(other, BiConsumer)` | CF<Void> |
| Wait either | `applyToEither(other, Function)` | CF<R> |
| All complete | `CompletableFuture.allOf(...)` | CF<Void> |
| Any complete | `CompletableFuture.anyOf(...)` | CF<Object> |
| Handle errors | `exceptionally(Function<Throwable, T>)` | CF<T> |
| Handle both | `handle(BiFunction<T, Throwable, R>)` | CF<R> |
| Observe both | `whenComplete(BiConsumer<T, Throwable>)` | CF<T> |
| Get result | `get()` (checked) / `join()` (unchecked) | T |

Каждый метод имеет три варианта:
- **Без Async** — выполняется в потоке, который завершил предыдущий шаг (или вызвавшем).
- **Async** — выполняется в **commonPool**.
- **Async с Executor** — выполняется в указанном пуле.

---

## Разбор вопросов

### 28-30. CompletableFuture vs Future, создание

**Future**:
```java
Future<Integer> f = executor.submit(() -> 42);
int r = f.get();   // блокирует
```

Минусы:
- Только блокирующее ожидание.
- Нет цепочек.
- Нет обработки ошибок без try/catch на `get()`.

**CompletableFuture**:
```java
CompletableFuture<Integer> f = CompletableFuture.completedFuture(42);
CompletableFuture.supplyAsync(() -> heavy());
```

### 31. thenApply vs thenCompose

**thenApply** — функция `T → R`:
```java
CompletableFuture<Integer> f = fetchUser().thenApply(User::getId);
```

**thenCompose** — функция `T → CompletableFuture<R>` (flatMap):
```java
CompletableFuture<Order> f = fetchUser()
    .thenCompose(user -> fetchOrder(user.getId()));   // fetchOrder возвращает CF
```

С `thenApply` получили бы `CompletableFuture<CompletableFuture<Order>>` — вложенный future, неудобно. `thenCompose` склеивает.

Аналогия: `map` vs `flatMap` в Stream/Optional.

### 32. thenAccept vs thenRun

**thenAccept** — Consumer (видит результат):
```java
fetch().thenAccept(r -> log.info("got: {}", r));
```

**thenRun** — Runnable (не видит результат):
```java
fetch().thenRun(() -> log.info("done"));
```

Оба возвращают `CompletableFuture<Void>` (результат не приходит дальше по цепочке).

### 33-34. Обработка ошибок: handle / exceptionally / whenComplete

| Метод | Параметры | Возврат | Меняет результат? |
|-------|-----------|---------|--------------------|
| `exceptionally(fn)` | `Throwable → T` | `CF<T>` | да, но только при ошибке |
| `handle(fn)` | `(T, Throwable) → R` | `CF<R>` | да, всегда вызывается |
| `whenComplete(consumer)` | `(T, Throwable)` (void) | `CF<T>` | нет, только observe |

```java
fetch()
    .exceptionally(ex -> defaultValue)       // fallback
    .handle((value, ex) -> ex != null ? null : transform(value))
    .whenComplete((value, ex) -> log.info("done"));   // обычно для логирования
```

### 35-37. allOf, anyOf

**allOf** — ждёт все, возвращает `CF<Void>`. Результаты получаем сами через `.join()`:
```java
CompletableFuture<UserDto> u = fetchUser(id);
CompletableFuture<List<Order>> o = fetchOrders(id);
CompletableFuture<Profile> p = fetchProfile(id);

CompletableFuture.allOf(u, o, p)
    .thenApply(v -> new ProfilePage(u.join(), o.join(), p.join()));
```

`.join()` после allOf не блокирует — они уже готовы.

**anyOf** — ждёт первый завершённый, возвращает `CF<Object>` (потеряли тип):
```java
CompletableFuture<Object> first = CompletableFuture.anyOf(mirror1, mirror2, mirror3);
```

Полезно, когда нужен любой быстрый ответ.

### 38. thenApply vs thenApplyAsync

```java
f.thenApply(x -> heavy(x));         // в потоке, завершившем f
f.thenApplyAsync(x -> heavy(x));    // в commonPool
f.thenApplyAsync(x -> heavy(x), myExecutor);   // в myExecutor
```

**Без Async**: если f уже завершён — в вызывающем потоке. Если f завершится позже — в потоке, который завершил f. Лёгкие операции — ок. Тяжёлые — нет (блокируют тот же поток).

### 39. Какой пул по умолчанию

`ForkJoinPool.commonPool()`. Размер = `Runtime.availableProcessors() - 1`.

**Проблема**: это глобальный пул на JVM. Если кто-то одновременно делает `parallelStream`, `CompletableFuture.async`, `Files.lines().parallel()` — все на одном пуле. Блокирующая операция убивает весь пул.

### 40. Свой Executor

```java
ExecutorService myPool = Executors.newFixedThreadPool(10);
CompletableFuture.supplyAsync(() -> heavy(), myPool);

// Для I/O в Java 21+:
ExecutorService vt = Executors.newVirtualThreadPerTaskExecutor();
```

### 41-42. Блокирующий код

**Блокирующий** — поток засыпает в ожидании: `Thread.sleep`, `socket.read`, JDBC-запрос, `lock.lock`.

**Неблокирующий** — поток не ждёт, регистрирует callback (NIO, Netty).

Опасность блокировок в `CompletableFuture` без своего пула: commonPool тонет.

### 43. Параллельные запросы к микросервисам

**Классика**:
```java
public ProfilePage loadProfile(Long userId) {
    CompletableFuture<User> u = CompletableFuture.supplyAsync(() -> userClient.fetch(userId), httpPool);
    CompletableFuture<List<Order>> o = CompletableFuture.supplyAsync(() -> orderClient.fetch(userId), httpPool);
    CompletableFuture<Stats> s = CompletableFuture.supplyAsync(() -> statsClient.fetch(userId), httpPool);
    
    return CompletableFuture.allOf(u, o, s)
        .thenApply(v -> new ProfilePage(u.join(), o.join(), s.join()))
        .join();
}
```

Без `httpPool` — в commonPool, что плохо.

Java 21: можно использовать `Executors.newVirtualThreadPerTaskExecutor()` и не париться о размере.

### 44. supplyAsync

`supplyAsync(Supplier<T>)` — запустить задачу в commonPool и вернуть CF на её результат:
```java
CompletableFuture<String> f = CompletableFuture.supplyAsync(() -> {
    Thread.sleep(1000);
    return "done";
});
```

Аналог `runAsync(Runnable)` для void.

### 45. Отменить CompletableFuture

```java
boolean cancelled = future.cancel(mayInterruptIfRunning);   // mayInterrupt игнорируется в CF!
```

**Особенность**: `mayInterruptIfRunning` в CompletableFuture **игнорируется**. Cancel просто помечает CF как завершённый с `CancellationException`. Реальная задача (Supplier в supplyAsync) продолжит выполняться. Это потому, что в CF нет связи с Thread.

Если нужно реально прервать — управляйте задачей через `Future` ExecutorService:
```java
Future<?> f = executor.submit(task);
f.cancel(true);   // прерывает реально
```

### 46. Исключение в цепочке

Исключение «пробрасывается» по цепочке к ближайшему `exceptionally` / `handle` / `whenComplete`:

```java
CompletableFuture.supplyAsync(() -> {
    throw new RuntimeException("oops");
})
.thenApply(x -> x.toUpperCase())     // НЕ выполнится
.thenApply(x -> x.length())          // НЕ выполнится
.exceptionally(ex -> -1)             // ПОЙМАЕТ
.thenAccept(System.out::println);    // напечатает -1
```

Исключение оборачивается в `CompletionException` при пробросе. В `exceptionally`/`handle` его надо разворачивать:
```java
.exceptionally(ex -> {
    Throwable cause = ex instanceof CompletionException ? ex.getCause() : ex;
    ...
})
```

### 47. Повторно использовать CF

Да! CompletableFuture — это **значение**. Можно подписать сколько угодно цепочек на один CF:
```java
CompletableFuture<Integer> base = supplyAsync(this::compute);
CompletableFuture<String> a = base.thenApply(x -> "a=" + x);
CompletableFuture<String> b = base.thenApply(x -> "b=" + x);
// base выполнится ОДИН раз
```

### 48-49. Timeout

С Java 9:
```java
future.orTimeout(5, TimeUnit.SECONDS);            // на timeout — CompletionException(TimeoutException)
future.completeOnTimeout(default, 5, TimeUnit.SECONDS);   // на timeout — вернуть default
```

До Java 9 — самописное через ScheduledExecutorService.

**Важно**: timeout не отменяет реально работу. Это просто сигнал «дальше я не жду».

### 50. thenCombine vs thenCompose

**thenCombine(other, BiFunction)** — ждёт ОБА и комбинирует:
```java
CompletableFuture<Integer> sum = priceA.thenCombine(priceB, Integer::sum);
```

**thenCompose** — пайплайн, второй CF зависит от результата первого:
```java
CompletableFuture<Order> o = fetchUser().thenCompose(u -> fetchOrder(u.getId()));
```

Разница: combine — параллельно + объединение, compose — последовательно + flatMap.

### 51. Тестирование CompletableFuture

- `completedFuture(value)` — мок успешного.
- `failedFuture(exception)` (Java 9+) — мок ошибки.
- `future.join()` или `get(timeout)` для assertion.
- В тестах с виртуальным временем — `TestScheduler` от reactor / `Awaitility`.

```java
@Test
void test() throws Exception {
    CompletableFuture<String> result = service.processAsync("input");
    assertEquals("OUTPUT", result.get(5, TimeUnit.SECONDS));
}
```

### 52. CompletableFuture vs реактивное программирование

**CompletableFuture** — **один результат**, push-стиль. Хорошо для:
- Параллельных независимых запросов.
- Простых цепочек.

**Reactive (Reactor/RxJava)** — **поток событий**, backpressure, scheduler:
- Real-time данные.
- Сложные пайплайны с буферизацией, throttling.
- Streaming.

Если просто нужно параллельно дёрнуть 3 микросервиса — CompletableFuture. Если у вас Server-Sent Events / WebSocket / Kafka stream → реактив.

### 53. join() vs get()

```java
future.get()    throws InterruptedException, ExecutionException
future.join()   // unchecked: CompletionException, CancellationException
```

`join()` удобнее в цепочках и lambda — нет checked exception. По функции одинаковы.

### 54. Manual completion

```java
CompletableFuture<String> cf = new CompletableFuture<>();
// в другом потоке / в callback:
cf.complete("result");           // успех
cf.completeExceptionally(ex);    // ошибка
cf.cancel(true);                 // отмена
```

Полезно для обёртки callback-based API в CompletableFuture.

### 55. Retry с CompletableFuture

```java
public <T> CompletableFuture<T> withRetry(Supplier<CompletableFuture<T>> action, int retries) {
    return action.get().handle((value, ex) -> {
        if (ex == null) return CompletableFuture.completedFuture(value);
        if (retries <= 0) return CompletableFuture.<T>failedFuture(ex);
        return withRetry(action, retries - 1);
    }).thenCompose(Function.identity());
}
```

В проде используйте библиотеку: **Resilience4j** (retry, circuit breaker, rate limiter, bulkhead) — она всё это умеет.

---

## Подводные камни

### 1. CompletionException

При исключении внутри supplyAsync:
- В `exceptionally(Throwable t -> ...)` — `t` обёрнут в `CompletionException`. Внутри `t.getCause()` — настоящее.
- В `whenComplete((v, t) -> ...)` — то же самое.
- На `join()` — летит `CompletionException`.
- На `get()` — летит `ExecutionException`.

Перед обработкой разворачивайте:
```java
Throwable cause = (ex instanceof CompletionException && ex.getCause() != null) ? ex.getCause() : ex;
```

### 2. Блокирующий код в commonPool

```java
CompletableFuture.supplyAsync(() -> jdbcTemplate.queryForList(...))   // ❌
```

Если запрос медленный — commonPool тонет. Используйте свой пул для I/O.

### 3. `cancel()` не реально cancel

Уже было — задача продолжает выполняться.

### 4. Создание CF через supplyAsync без try/catch

```java
CompletableFuture.supplyAsync(() -> {
    throw new IOException();   // checked — compile error
});
```

`Supplier` не throws checked. Оборачивайте:
```java
CompletableFuture.supplyAsync(() -> {
    try { return doIo(); }
    catch (IOException e) { throw new UncheckedIOException(e); }
});
```

### 5. thenApply vs thenApplyAsync — кто выполнит

```java
f1.thenApply(this::heavy);   // если f1 готов — в потоке вызывающего .thenApply!
```

Это удивляет. Если хотите гарантию исполнения в пуле — `thenApplyAsync`.

### 6. Висячий CompletableFuture

Если создали CF, но никогда `get/join/then*` — поведение зависит от того, был ли он создан через async (тогда задача выполнится) или вручную (тогда не зависнет, но просто не будет результата). Утечек нет, но логика может потеряться.

### 7. CF не interruptible сами по себе

`Thread.sleep` внутри supplyAsync не прервётся при `cancel`. Если хотите interrupt — оборачивайте в Future / используйте ExecutorService напрямую.

### 8. Цепочка из 20 then* — нечитаемо

Длинные цепочки CompletableFuture быстро превращаются в спагетти. Помогает:
- Выделение методов с понятными именами.
- Reactor/RxJava для сложных сценариев.
- Java 21+ Virtual Threads — позволяет писать синхронно, не теряя масштабируемости.

### 9. thenCombine с 5 future

Нет `thenCombineX` для 5 — только для двух. Для большего — `allOf`:
```java
CompletableFuture.allOf(a, b, c, d, e)
    .thenApply(v -> combine(a.join(), b.join(), c.join(), d.join(), e.join()));
```

### 10. join в map — антипаттерн

```java
list.stream().map(id -> fetchAsync(id).join()).collect(toList());   // ❌ последовательно
```

Делает запросы по одному. Правильно:
```java
List<CompletableFuture<R>> futures = list.stream().map(this::fetchAsync).toList();
CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
    .thenApply(v -> futures.stream().map(CompletableFuture::join).toList())
    .join();
```

---

## Что рассказать на собеседовании — заготовка

> «CompletableFuture — это `Future` + composability. Можно цепочки thenApply (map), thenCompose (flatMap для CF), параллельные через thenCombine или allOf/anyOf. Исключения проброшены через цепочку до exceptionally/handle/whenComplete — handle ловит и успех и ошибку, exceptionally — только ошибку. Главная ловушка — пул: async-методы по умолчанию используют commonPool, в нём нельзя ничего блокирующего. Для I/O всегда даю свой Executor — а с Java 21 беру newVirtualThreadPerTaskExecutor и не парюсь о размере. Тонкости: исключение оборачивается в CompletionException — разворачиваю через getCause; cancel() в CF не прерывает реальную работу; thenApply без Async может выполниться в потоке вызывающего — для дорогих операций беру Async-варианты.»

---

## Чек-лист

- [ ] Объяснить разницу Future и CompletableFuture
- [ ] Знать разницу thenApply / thenCompose (map / flatMap)
- [ ] Различать handle / exceptionally / whenComplete
- [ ] Помнить, что async-методы используют ForkJoinPool.commonPool
- [ ] Уметь выполнить 3 параллельных запроса и объединить через allOf
- [ ] Понимать, что cancel() не прерывает задачу
- [ ] Знать про orTimeout / completeOnTimeout (Java 9+)
- [ ] Помнить про CompletionException и getCause()
- [ ] Уметь сделать retry через handle + thenCompose
- [ ] Понимать, когда брать CompletableFuture, а когда — реактив
- [ ] Знать, что Virtual Threads (Java 21) меняют игру для I/O
