# 16. Паттерны проектирования

> Паттерны — это словарь общения инженеров. Не надо знать все 23 GoF наизусть, но Singleton, Factory, Builder, Strategy, Observer, Decorator, Proxy — must-have. Лучший ответ всегда не "это вот такой класс", а "вот где это встречается в реальной Java".

---

## Категории паттернов (GoF)

| Категория | О чём |
|-----------|-------|
| **Creational** (порождающие) | Как создаются объекты |
| **Structural** (структурные) | Как составляются объекты |
| **Behavioral** (поведенческие) | Как объекты взаимодействуют |

| Creational | Structural | Behavioral |
|------------|------------|------------|
| Singleton | Adapter | Strategy |
| Factory Method | Decorator | Observer |
| Abstract Factory | Proxy | Command |
| Builder | Facade | Iterator |
| Prototype | Composite | State |
| | Bridge | Template Method |
| | Flyweight | Chain of Responsibility |
| | | Mediator |
| | | Memento |
| | | Visitor |
| | | Interpreter |

---

## Разбор вопросов

### 480-481. Что такое паттерны и их категории
См. выше.

### 482-485. Singleton

**Singleton** — гарантия одного экземпляра класса в JVM.

#### Способы реализации

**Eager (раннее создание)**:
```java
public class Singleton {
    private static final Singleton INSTANCE = new Singleton();
    private Singleton() {}
    public static Singleton getInstance() { return INSTANCE; }
}
```
Просто, потокобезопасно, но создаётся при загрузке класса даже если не нужен.

**Lazy (наивный, не thread-safe)**:
```java
public class Singleton {
    private static Singleton instance;
    public static Singleton getInstance() {
        if (instance == null) instance = new Singleton();   // ❌ race
        return instance;
    }
}
```

**Double-checked locking**:
```java
public class Singleton {
    private static volatile Singleton instance;
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized(Singleton.class) {
                if (instance == null) instance = new Singleton();
            }
        }
        return instance;
    }
}
```
Без `volatile` — **сломан** (см. файл [01](01-многопоточность.md)).

**Holder pattern (Bill Pugh's)** — лучший lazy:
```java
public class Singleton {
    private Singleton() {}
    private static class Holder { static final Singleton I = new Singleton(); }
    public static Singleton getInstance() { return Holder.I; }
}
```
Безопасен из-за гарантии инициализации классов JVM.

**Enum (рекомендован Joshua Bloch'ом)**:
```java
public enum Singleton {
    INSTANCE;
    public void doSomething() { ... }
}
```
- Thread-safe.
- Защищён от рефлексии и сериализации (это enum).
- Самый короткий.

#### Проблемы Singleton
- **Глобальное состояние** = усложняет тестирование.
- **Hidden dependencies** — клиент не видит зависимость в API.
- В DI-контейнерах (Spring) singleton-scope бины — то же самое, но управляется контейнером и легче подменяется в тестах.

### 486. Factory Method vs Abstract Factory

**Factory Method** — метод создания, который подклассы переопределяют:
```java
abstract class Dialog {
    abstract Button createButton();   // factory method
    void render() {
        Button b = createButton();
        b.draw();
    }
}
class WindowsDialog extends Dialog { Button createButton() { return new WindowsButton(); } }
class MacDialog extends Dialog { Button createButton() { return new MacButton(); } }
```

**Abstract Factory** — фабрика, создающая **семейство** связанных объектов:
```java
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
class WindowsFactory implements GUIFactory { ... }
class MacFactory implements GUIFactory { ... }
```

Разница: Factory Method — один объект через наследование. Abstract Factory — семейство через композицию (передают фабрику).

### 487. Когда Builder

Когда у объекта много опциональных параметров (4+). Конструктор с 8 параметрами нечитаем; setter после `new` ломает immutability.

```java
Pizza p = Pizza.builder()
    .size(12)
    .cheese(true)
    .pepperoni(true)
    .build();
```

В стандартной библиотеке: `StringBuilder`, `Stream.Builder`, `HttpClient.newBuilder()`.

Lombok: `@Builder`.

### 488. Prototype

Создать новый объект **копированием существующего**. В Java — `clone()` или copy-конструктор.

```java
public class Document implements Cloneable {
    @Override
    public Document clone() {
        try { return (Document) super.clone(); }
        catch (CloneNotSupportedException e) { throw new AssertionError(); }
    }
}
```

`Cloneable` контракт сломан, лучше: copy-конструктор или Builder + immutable.

### 489-490. Strategy и Observer

**Strategy** — алгоритм выбирается в runtime:
```java
interface SortStrategy { void sort(int[] a); }
class QuickSort implements SortStrategy { ... }
class MergeSort implements SortStrategy { ... }

class Sorter {
    private final SortStrategy strategy;
    Sorter(SortStrategy s) { this.strategy = s; }
}
```

В Java: `Comparator`, `Predicate`, `Function` — это стратегии. Лямбды — синтаксис для них.

**Observer** — объект уведомляет подписчиков о событиях:
```java
interface Listener { void on(Event e); }
class Publisher {
    private final List<Listener> listeners = new ArrayList<>();
    public void subscribe(Listener l) { listeners.add(l); }
    public void fire(Event e) { listeners.forEach(l -> l.on(e)); }
}
```

В Java:
- Старое: `java.util.Observer` / `Observable` (deprecated с Java 9).
- Сейчас: `PropertyChangeListener`, Spring `ApplicationEventPublisher`, Java FX bindings, Reactor `Flux`.

### 491-492. Decorator vs наследование, State vs Strategy

**Decorator** — обернуть объект в обёртку, добавляющую функциональность:
```java
Reader r = new BufferedReader(new InputStreamReader(new FileInputStream("a.txt")));
//                              ←----- decorator ------←
```

Преимущества над наследованием:
- Можно комбинировать (Decorator A + B + C, не нужно делать AB, AC, ABC классы).
- Runtime: добавлять/убирать обёртки.

**State** vs **Strategy**:
- Strategy — выбирает **алгоритм**, обычно один раз.
- State — объект **меняет своё поведение** при изменении состояния (например, заказ: pending → paid → shipped, каждое состояние ведёт себя иначе).

Структурно похожи (объект + интерфейс с реализациями), отличаются намерением.

### 493. Виды Proxy

- **Remote Proxy** — представляет удалённый объект (RMI).
- **Virtual Proxy** — отложенная инициализация (Hibernate LAZY).
- **Protection Proxy** — контроль доступа.
- **Smart Proxy** — добавляет логику (логирование, кэширование).

В Spring AOP-прокси (Hibernate lazy, `@Transactional`, `@Async`) — это Smart/Virtual Proxy.

JDK динамический прокси:
```java
InvocationHandler handler = (proxy, method, args) -> { ... };
MyInterface p = (MyInterface) Proxy.newProxyInstance(loader, new Class[]{MyInterface.class}, handler);
```

CGLIB — для классов без интерфейса.

### 494. Iterator

Обход коллекции без раскрытия её внутреннего устройства. В Java: `Iterator`, `Iterable` — встроены. `for-each` использует.

```java
for (Item i : list) { ... }   // компилируется в list.iterator() + hasNext/next
```

### 495. Антипаттерны

- **God Object** — один класс делает всё.
- **Spaghetti Code** — переплетённый flow без структуры.
- **Lava Flow** — мёртвый код, который "вдруг кому-то нужен".
- **Magic Numbers / Strings** — литералы без объяснения.
- **Premature Optimization** — оптимизация без замеров.
- **Big Ball of Mud** — нет архитектуры вообще.
- **Singleton как глобальное состояние** — overuse.
- **Anemic Domain Model** — Entity только с геттер/сеттерами, вся логика в Service.
- **Service Locator** — антипаттерн против DI (зависимость скрыта в Locator-е, не видна в API).
- **Stringly Typed** — всё через String, без типов.
- **Yo-Yo Problem** — глубокая иерархия наследования, надо бегать по родителям, чтобы понять метод.

---

## Где паттерны в стандартной Java

| Паттерн | Пример в JDK |
|---------|--------------|
| Singleton | `Runtime.getRuntime()` |
| Factory Method | `Calendar.getInstance()`, `Collection.iterator()` |
| Abstract Factory | `DocumentBuilderFactory` (XML) |
| Builder | `StringBuilder`, `Stream.Builder`, `HttpClient.newBuilder()` |
| Prototype | `Object.clone()` |
| Adapter | `Arrays.asList()` (массив → List), `InputStreamReader` (byte → char) |
| Decorator | `BufferedReader`, `Collections.unmodifiableList()` |
| Facade | `URL` (скрывает HTTP/SSL/Socket) |
| Proxy | JDK Dynamic Proxy, JPA lazy, Spring AOP |
| Composite | Swing `Container`, `JPanel` |
| Bridge | `JDBC` (interface + drivers) |
| Strategy | `Comparator`, `Predicate`, `Function` |
| Observer | `PropertyChangeListener`, Spring `@EventListener` |
| Iterator | `Iterator`, `Iterable` |
| Template Method | `AbstractList`, Spring `JdbcTemplate` |
| Chain of Responsibility | Servlet `Filter`, Spring `HandlerInterceptor` |
| Command | `Runnable`, `Callable` |
| State | `Thread.State` |
| Mediator | Reactor `Sinks` |
| Memento | `Date` (в смысле, immutable snapshot) |

---

## Паттерны в Spring

| Паттерн | Реализация |
|---------|------------|
| Singleton | default scope бинов |
| Prototype | `@Scope("prototype")` |
| Factory Method | `@Bean` методы в `@Configuration` |
| Builder | многие `@Configuration` — RestTemplate.Builder, WebClient.Builder |
| Strategy | `Authenticator`, `PasswordEncoder` |
| Template Method | `JdbcTemplate`, `JmsTemplate`, `RestTemplate` |
| Decorator | `BeanPostProcessor`, AOP advices |
| Proxy | `@Transactional`, `@Async`, `@Cacheable` |
| Observer | `ApplicationEventPublisher`, `@EventListener` |
| Chain of Responsibility | `Filter`, `HandlerInterceptor` |
| Adapter | Spring MVC `HandlerAdapter` для контроллеров |

---

## Подводные камни

### 1. Singleton ломается от reflection и сериализации

```java
Singleton s1 = Singleton.getInstance();
Constructor<Singleton> c = Singleton.class.getDeclaredConstructor();
c.setAccessible(true);
Singleton s2 = c.newInstance();   // второй экземпляр!
```

И сериализация-десериализация создаёт новый объект.

**Защита**:
- В конструкторе проверять, не создан ли уже.
- `readResolve()` для сериализации.
- Или `enum` — там защита уже встроена.

### 2. Builder без required-полей

Builder часто допускает `build()` без всех required полей → null. Решения:
- Required поля в `builder(req1, req2)`.
- Валидация в `build()`.

### 3. Builder для immutable + изменение исходного объекта

`@Builder.toBuilder()` Lombok делает копию builder из объекта — удобно. Без `toBuilder` — придётся писать вручную:
```java
Pizza updated = original.builder().size(14).build();   // ❌ original.builder() — нет такого
```

### 4. Strategy без чёткой границы интерфейса

Если каждая стратегия имеет уникальные методы — это уже не стратегия, а просто разные классы.

### 5. Decorator vs Subclass — путаница

`BufferedReader` — decorator, не subclass `FileReader`. Decorator оборачивает любую реализацию.

### 6. Observer и утечка памяти

Listener держит ссылку на observer, observer на listener → если нет unsubscribe, оба не соберутся (если есть путь от GC root).

Решение: WeakReference на listener, явный unsubscribe в `@PreDestroy`.

### 7. Proxy и `final` методы

JDK Dynamic Proxy — только интерфейсы.
CGLIB Proxy — наследование, поэтому `final` методы не могут быть проксированы.

### 8. Чрезмерное использование паттернов

Создавать `AbstractFactoryFactoryBuilder` ради двух классов — антипаттерн (over-engineering). YAGNI.

### 9. Anemic Domain Model

```java
class Order {
    Long id;
    BigDecimal total;
    // только getters/setters
}
class OrderService {
    public void cancel(Order o) { o.setStatus(CANCELLED); }   // вся логика тут
}
```

DDD пропагандирует rich domain: бизнес-логику в Entity. Но это спорно для типичных Java-сервисов.

### 10. "Я использую паттерн X" — не аргумент

На собеседовании говорите: «здесь мне нужно подменять алгоритм сортировки → Strategy → передаю Comparator». Не «давайте используем Strategy потому что это паттерн».

---

## Что рассказать на собеседовании — заготовка

> «Паттерны — словарь для общения. В Java многие встроены: BufferedReader — Decorator, Comparator — Strategy, JdbcTemplate — Template Method, JPA lazy — Virtual Proxy. Spring — это коллекция паттернов: бины singleton по default, @Transactional через Smart Proxy, события через Observer (@EventListener). Singleton делаю через enum или Holder, не через double-checked locking — последний без volatile сломан. Builder — когда у immutable объекта много опциональных полей. Strategy и State структурно похожи, но Strategy выбирает алгоритм, State описывает поведение в зависимости от внутреннего состояния. Антипаттерны замечаю: God Object, Anemic Domain Model, Singleton как глобальное состояние, Service Locator. Главное правило — паттерн решает проблему, не наоборот: не нужно зашивать AbstractFactoryFactory туда, где хватит обычного метода.»

---

## Чек-лист

- [ ] Назвать 3 категории паттернов GoF
- [ ] Знать 4 способа реализации Singleton, выбрать лучший (enum/Holder)
- [ ] Объяснить, почему DCL без volatile сломан
- [ ] Различать Factory Method и Abstract Factory
- [ ] Знать, когда применять Builder
- [ ] Объяснить разницу Strategy и State
- [ ] Привести пример Decorator из JDK (BufferedReader)
- [ ] Знать виды Proxy (Virtual, Smart, Remote)
- [ ] Помнить, где Spring использует Proxy (Transactional, Async, AOP)
- [ ] Помнить связь Comparator/Predicate/Function ↔ Strategy
- [ ] Знать минимум 5 антипаттернов
- [ ] Уметь сказать, в каком JDK-классе какой паттерн
