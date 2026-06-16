# 15. Память и Garbage Collection

> Эту тему любят на собеседованиях с уклоном в performance. Базовое — heap/stack, поколения, OOM. Глубокое — алгоритмы GC, разница G1/ZGC/Shenandoah, как читать heap dump. Middle обязан знать, почему вызывать `System.gc()` — антипаттерн, и как живёт `String` в памяти.

---

## Карта памяти JVM

```
┌──────────────────────────────────────────────────────────┐
│                       JVM Process                         │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                       HEAP                           │  │
│  │  (общая для всех потоков, для GC)                    │  │
│  │  ┌──────────────────────┐   ┌──────────────────────┐ │  │
│  │  │   Young Generation    │   │    Old Generation    │ │  │
│  │  │  ┌────┐ ┌────┐ ┌────┐ │   │       (Tenured)      │ │  │
│  │  │  │Eden│ │S0  │ │S1  │ │   │                       │ │  │
│  │  │  └────┘ └────┘ └────┘ │   │                       │ │  │
│  │  └──────────────────────┘   └──────────────────────┘ │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
│  ┌──────────────────┐  ┌──────────────────┐               │
│  │     Metaspace     │  │   Code Cache     │   (native)    │
│  │  (метаданные      │  │  (JIT)           │               │
│  │   классов)        │  │                  │               │
│  └──────────────────┘  └──────────────────┘               │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  Stack (один на каждый поток):                       │  │
│  │  - локальные переменные, аргументы, return address    │  │
│  └─────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

---

## Разбор вопросов

### 452. Heap vs Stack

| | Heap | Stack |
|---|------|-------|
| Что хранится | Объекты | Локальные переменные, аргументы, return address |
| Доступ | Общий для всех потоков | Один на поток |
| Управление | GC | Автоматически (push/pop frame) |
| Размер | `-Xmx` (от MB до десятков GB) | `-Xss` (по умолчанию ~512KB - 1MB на поток) |
| Скорость | медленнее | очень быстрая |
| Ошибка переполнения | `OutOfMemoryError` | `StackOverflowError` |

### 453-454. Что хранится

**Heap**:
- Все объекты (`new Object()`, массивы, String).
- Поля объектов.
- Метаданные ссылок.

**Stack**:
- Примитивные локальные переменные (`int x = 5`).
- **Ссылки** на объекты (сам объект — в heap).
- Аргументы методов.
- Return address.

```java
public void method() {
    int x = 5;                    // x в stack
    Object o = new Object();      // ссылка o в stack, объект в heap
}
```

### 455-457. Что такое GC, когда объект — кандидат

**Garbage Collector** — фоновый процесс, удаляющий из heap объекты, на которые нет ссылок.

**Кандидат** — объект, до которого **нельзя добраться** по ссылкам от **GC roots**:
- Стек активного потока (локальные переменные).
- Static-поля классов.
- JNI-ссылки.
- Активные потоки.
- Synchronized-мониторы.

```java
Object o = new Object();
o = null;   // объект unreachable, кандидат на GC
```

**Утечка памяти в Java** — это когда ссылка случайно держит объект, который должен был быть собран:
```java
Map<Long, String> cache = new HashMap<>();
// никогда не очищается, растёт безгранично
```

### 458. Как возникает утечка

Типичные причины:
1. **Статические коллекции, которые не очищаются** (кэши без TTL).
2. **Listeners/Observers без unregister**.
3. **ThreadLocal в Thread Pool без remove()** — поток вернулся в pool со значением.
4. **Неправильное использование inner / anonymous класса** — держит ссылку на enclosing instance.
5. **ClassLoader leak** — JAR-ы и классы остались после reload.
6. **Connection / Stream / File без close**.

### 459. Поколения

Гипотеза: **большинство объектов умирает молодыми**. Поэтому heap делят на поколения:

| Поколение | Что | GC |
|-----------|-----|-----|
| Young | Свежие объекты | Minor GC, часто, быстро |
| Old (Tenured) | Долгоживущие | Major GC, редко, медленно |
| Metaspace | Метаданные классов | редко |

### 460. Young Generation

Три области:
- **Eden** — куда попадают новые объекты.
- **Survivor 0 (S0)**, **Survivor 1 (S1)** — для тех, кто пережил minor GC.

Алгоритм Minor GC (упрощённо):
1. Перенести живые из Eden в S0 (или S1).
2. Перенести живые из текущего Survivor в другой Survivor.
3. Очистить Eden и старый Survivor.
4. Объекты, пережившие N циклов (по умолчанию 15), → перевести в Old.

### 461. Old Generation (Tenured)

Для долгоживущих объектов. Major GC (Full GC) — реже, но дольше: ему надо просканировать весь heap.

### 462. Metaspace (PermGen до Java 8)

**Metaspace** (Java 8+) — хранит метаданные классов (структура классов, методов).

**Не в heap**, а в **native памяти**. По умолчанию неограничено (только OS limit), но можно ограничить `-XX:MaxMetaspaceSize`.

До Java 8 это был **PermGen** в heap, фиксированного размера → частая причина OOM при reload веб-приложений.

### 463. Алгоритмы GC

Самые известные:
- **Serial** — один поток, для маленьких приложений.
- **Parallel (Throughput Collector)** — много потоков для GC, для batch-обработки.
- **CMS (Concurrent Mark Sweep)** — старый concurrent. Удалён в Java 14.
- **G1 (Garbage First)** — current default с Java 9. Хорошо для больших heap-ов.
- **ZGC** — low-latency, паузы < 10ms даже для TB heap. Production с Java 15.
- **Shenandoah** — Red Hat-овский low-latency, аналог ZGC.
- **Epsilon** — "no-op" GC, ничего не собирает. Для нагрузочных тестов и микро-короткоживущих приложений.

### 464. G1 GC

**Garbage First** — default с Java 9.

Идея:
- Делит heap на **регионы** (~2048 штук, размером 1-32MB).
- В каждом регионе может быть Eden, Survivor, Old или Humongous (большие объекты).
- Сначала собирает регионы с **наибольшим количеством мусора** ("garbage first").
- Pause time **прогнозируемый** (можно задать `-XX:MaxGCPauseMillis=200`).

Хорош для:
- Heap 4-32 GB.
- Когда важна предсказуемость пауз.

### 465. ZGC

**Z Garbage Collector** — production с Java 15.

Цели:
- Паузы **< 10ms** даже для TB heap.
- Concurrent — почти всё работает параллельно с приложением.

Особенности:
- Использует **colored pointers** и **load barriers**.
- Generational ZGC с Java 21 — стало ещё быстрее.

Для критичных к latency приложений (HFT, real-time).

### 466. Shenandoah

Red Hat. Похож на ZGC: concurrent, low-pause. Раньше делал паузы независящими от размера heap.

Сейчас ZGC и Shenandoah почти равны в характеристиках. Выбор часто за тем, какой больше "поддержан" вашим JDK дистрибутивом.

### 467-468. Stop-the-World

**STW** — пауза приложения для работы GC. В paused время **ни один пользовательский поток не работает**.

- Serial / Parallel — длинные STW.
- G1 — короткие STW (фазы).
- ZGC / Shenandoah — почти всё concurrent, STW минимальны.

### 469. -Xms и -Xmx

- `-Xms` — initial heap size.
- `-Xmx` — max heap size.

```sh
java -Xms2g -Xmx4g MyApp
```

В контейнерах рекомендуют **выровнять** Xms и Xmx (`-Xms4g -Xmx4g`):
- Heap не растёт постепенно (нет GC-перетряхиваний).
- OOM в контейнере не из-за heap, а из-за памяти всего процесса.

### 470-471. OutOfMemoryError

Типы:
- **Java heap space** — кончился heap.
- **GC overhead limit exceeded** — GC занимает 98% времени, освобождая <2% — JVM сдаётся.
- **Metaspace** — кончилось место под классы (часто при reload).
- **Direct buffer memory** — `ByteBuffer.allocateDirect` исчерпал лимит (`-XX:MaxDirectMemorySize`).
- **Unable to create new native thread** — OS-лимит на потоки.
- **Compressed class space** — кончилось место под compressed class pointers.
- **PermGen space** (до Java 8).

### 472-473. Memory leak, инструменты

**Признаки leak**:
- Heap растёт со временем, не падает после Full GC.
- Старая generation растёт.

**Инструменты**:
- **VisualVM** — встроен в JDK (раньше), сейчас отдельно.
- **JConsole** — простая утилита.
- **JProfiler** — коммерческий, мощный.
- **YourKit** — коммерческий.
- **JMC (Java Mission Control)** + **Flight Recorder** — встроены, мощно.
- **Eclipse MAT** — для heap dump анализа, лучший для leak hunting.
- **async-profiler** — для CPU и аллокаций без перфоманс-импакта.

### 474-475. Heap dump

**Heap dump** — снимок всего содержимого heap в файл `.hprof`. Можно открыть в **Eclipse MAT** и проанализировать.

Как получить:
- `jcmd <pid> GC.heap_dump /tmp/heap.hprof`
- `jmap -dump:format=b,file=heap.hprof <pid>`
- При OOM автоматически: `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/`

В MAT:
- **Leak Suspects Report** — автоматически находит большие "корни".
- **Dominator Tree** — кто держит сколько памяти.
- **Histogram** — сколько объектов какого класса.

### 476-477. GC roots, reachability

См. вопросы 455-457.

**Reachable** — можно дойти от GC root по цепочке ссылок.
**Unreachable** — нельзя → кандидат на сбор.

**Reachability levels** (от сильной к слабой):
- **Strong** — обычная ссылка. Объект не собирается.
- **Soft** (`SoftReference`) — собирается при нехватке памяти.
- **Weak** (`WeakReference`) — собирается при следующем GC.
- **Phantom** (`PhantomReference`) — для post-mortem cleanup.

`WeakHashMap`, `ThreadLocal` используют слабые ссылки.

### 478-479. System.gc()

`System.gc()` **просит** JVM сделать GC. JVM может проигнорировать.

**Почему не стоит**:
- Не гарантирует выполнение.
- Обычно вызывает **Full GC** — длинный STW.
- Часто симптом не там, где проблема.
- Может быть отключено: `-XX:+DisableExplicitGC`.

Если думаете, что нужен `System.gc()` — почти всегда лучше:
- Проверить, не держите ли вы лишние ссылки.
- Тюнить параметры GC.
- Использовать `WeakReference` / `SoftReference`.

Допустимые случаи: бенчмарки, конкретные edge cases при работе с native памятью.

---

## Тюнинг JVM — что стоит знать

```sh
java \
  -Xms4g -Xmx4g                          # одинаковый heap
  -XX:+UseG1GC                            # default
  -XX:MaxGCPauseMillis=200                # цель паузы
  -XX:+HeapDumpOnOutOfMemoryError         # дамп при OOM
  -XX:HeapDumpPath=/tmp                   # куда
  -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=10,filesize=10M
  MyApp
```

Для Java 17+ — `-Xlog:gc*:` заменяет старый `-XX:+PrintGCDetails`.

---

## Подводные камни

### 1. JVM heap vs container memory

В Docker JVM долго не знала про cgroup лимиты и брала память по host. С Java 10+ JVM учитывает cgroup. Тем не менее: **Xmx должен быть < container limit**, потому что есть metaspace, native, threads.

Грубо: heap 70-75% от container memory limit.

### 2. `String.intern()` и memory leak

До Java 7 — pool в PermGen, OOM. Сейчас в heap, но всё равно — глобальная таблица.

### 3. ByteBuffer.allocateDirect — не учитывается в Xmx

Direct memory отдельно. Можно ограничить `-XX:MaxDirectMemorySize`. Утечки direct memory часто пропускают.

### 4. ThreadLocal без remove

Если ThreadLocal в потоке пула: поток вернулся в pool, значение осталось → leak. Всегда `try { ... } finally { tl.remove(); }`.

### 5. Inner / Anonymous class держит ссылку на enclosing

```java
class Outer {
    int data;
    Runnable r = () -> System.out.println(data);   // лямбда захватывает this!
}
```

Если хранить `r` в долгоживущей коллекции — Outer не соберётся.

### 6. Static finalizer queue

Если переопределить `finalize()` — объект попадает в finalizer queue, который обрабатывает **один поток**. Если он не справляется — OOM. **Не используйте `finalize`** (deprecated с Java 9, удалено в Java 18). Для cleanup — `try-with-resources` / `Cleaner`.

### 7. Big string concatenation in logs

```java
log.debug("value: " + heavyObject.toString());   // toString выполнится всегда, даже если debug отключён
log.debug("value: {}", heavyObject);              // toString только если уровень включён
```

### 8. SoftReference и cache — не панацея

`SoftReference` собирается **только** при нехватке памяти. JVM может ждать почти до OOM, прежде чем чистить. Кэш на SoftReference может вырасти до неприличия.

Лучше Caffeine с TTL и size limit.

### 9. `-XX:+AlwaysPreTouch`

Заставляет JVM коснуться каждой страницы heap при старте — пресечь "growth lag". Полезно для серверов, замедляет старт.

### 10. ZGC / Shenandoah требуют 64-bit и оперативки

Они хранят дополнительные метаданные. Минимум — гигабайты. Для маленьких приложений overhead не оправдан.

### 11. Compressed Oops

Для heap < 32GB JVM использует 32-битные ссылки вместо 64-битных → экономия памяти. При преодолении 32GB — ссылки 64-битные, расход памяти резко растёт. Часто **проще оставить heap < 32GB**, чем перейти на 48-64GB.

---

## Что рассказать на собеседовании — заготовка

> «JVM делит heap на Young (Eden + S0 + S1) и Old. Большинство объектов умирает молодыми — там minor GC, быстрый. Пережившие N циклов попадают в Old, для него — major (full) GC, длинный. Metaspace с Java 8 — для метаданных классов, в native памяти. Default GC с Java 9 — G1: регионы, выбирает с наибольшим мусором первыми, целевая пауза задаётся через -XX:MaxGCPauseMillis. Для low-latency — ZGC или Shenandoah, паузы < 10ms даже на TB heap. Утечки в Java — это случайные strong-ссылки: ThreadLocal в пуле без remove, статичные кэши без TTL, listener без unregister. Диагностика — heap dump через jmap или -XX:+HeapDumpOnOutOfMemoryError, открываю в Eclipse MAT, смотрю dominator tree. System.gc() не вызываю — это подсказка JVM, обычно вызывает full GC, симптом не там, где причина. В контейнере Xmx делаю меньше container limit — есть metaspace, native, threads.»

---

## Чек-лист

- [ ] Различать heap, stack, metaspace, native
- [ ] Объяснить, что хранится в каждом
- [ ] Понимать поколения и почему они нужны
- [ ] Знать структуру Young (Eden + 2 Survivor)
- [ ] Объяснить, что такое GC roots и reachability
- [ ] Перечислить алгоритмы GC и для чего каждый
- [ ] Знать default GC с Java 9 — G1
- [ ] Понимать STW и почему в ZGC/Shenandoah он мал
- [ ] Знать -Xms, -Xmx, и почему их часто выравнивают
- [ ] Перечислить типы OOM
- [ ] Знать инструменты: VisualVM, JFR, MAT
- [ ] Объяснить, почему `System.gc()` — антипаттерн
- [ ] Помнить про утечки: ThreadLocal в пуле, static cache, listeners
- [ ] Знать про compressed oops и порог 32GB
