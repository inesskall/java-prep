# 5. Spring / Spring Boot

> Если вы Java middle и пишете в резюме Spring — вас будут пытать. DI, бины, proxy, `@Transactional` без работы при self-invocation — это must-know. Просто «использовал» не зачтётся.

---

## Что такое Spring

**Spring** — фреймворк для построения корпоративных Java-приложений. Ядро — IoC-контейнер (Inversion of Control), который сам создаёт объекты, связывает их зависимости, управляет жизненным циклом.

**Spring Boot** — надстройка, которая делает Spring «работающим из коробки»: автоконфигурация, embedded Tomcat, starter-зависимости, продакшн-фичи (Actuator).

---

## Базовые понятия

### IoC и DI

**Inversion of Control (IoC)** — принцип, когда поток управления передан фреймворку. Не вы создаёте объекты — их создаёт контейнер.

**Dependency Injection (DI)** — паттерн реализации IoC. Объекту «внедряют» его зависимости извне, а не он сам их ищет.

```java
// Без DI:
class OrderService {
    private final UserRepo userRepo = new UserRepoImpl();   // hard-coded
}

// С DI:
class OrderService {
    private final UserRepo userRepo;
    public OrderService(UserRepo userRepo) {   // зависимость инжектится
        this.userRepo = userRepo;
    }
}
```

### Bean

**Bean** — объект, управляемый Spring-контейнером (создание, инжекция, жизненный цикл, уничтожение).

### ApplicationContext

Контейнер, который хранит все bean-ы и предоставляет к ним доступ.

---

## Разбор вопросов

### 393-395. Dependency Injection: constructor, setter, field

```java
// Constructor injection (РЕКОМЕНДУЕТСЯ)
@Service
public class OrderService {
    private final UserRepo userRepo;
    public OrderService(UserRepo userRepo) {
        this.userRepo = userRepo;
    }
}
// С Spring 4.3+ для классов с одним конструктором @Autowired не нужен.
// Lombok: @RequiredArgsConstructor

// Setter injection
@Service
public class OrderService {
    private UserRepo userRepo;
    @Autowired
    public void setUserRepo(UserRepo userRepo) { this.userRepo = userRepo; }
}

// Field injection (НЕ РЕКОМЕНДУЕТСЯ)
@Service
public class OrderService {
    @Autowired private UserRepo userRepo;
}
```

**Почему constructor лучший**:
- **Иммутабельность** — поле `final`, не изменится.
- **Обязательность** — нельзя создать объект без зависимости. Не нужен `@NotNull`.
- **Тестируемость** — в тесте можно создать `new OrderService(mockRepo)` без Spring.
- **Циклические зависимости** видны сразу (Spring бросит ошибку при старте). У field — лезет лазейкой через прокси.
- **Принцип SRP** — если конструктор раздулся до 8 параметров, класс делает слишком много.

### 396-399. Bean lifecycle

```
1. Создание объекта (constructor)
2. Population of properties (setter injection)
3. setBeanName(), setBeanFactory(), setApplicationContext() — Aware-интерфейсы
4. BeanPostProcessor.postProcessBeforeInitialization
5. @PostConstruct / InitializingBean.afterPropertiesSet() / init-method
6. BeanPostProcessor.postProcessAfterInitialization   ← ЗДЕСЬ создаются прокси (AOP, @Transactional)
7. Bean готов к использованию
...
8. @PreDestroy / DisposableBean.destroy() / destroy-method — при остановке контекста
```

### 400. BeanPostProcessor

Интерфейс, через который вмешиваются в создание ВСЕХ бинов. Spring сам использует BeanPostProcessor для:
- AOP (создание прокси).
- `@Autowired` (внедрение зависимостей).
- `@Value`, `@PostConstruct`, `@Async`.

```java
@Component
public class MyBPP implements BeanPostProcessor {
    @Override
    public Object postProcessAfterInitialization(Object bean, String name) {
        if (bean instanceof MyInterface) {
            return Proxy.newProxyInstance(...);   // обернуть в прокси
        }
        return bean;
    }
}
```

### 401. @PostConstruct и @PreDestroy

Методы, выполняемые после внедрения зависимостей и перед уничтожением.

```java
@Service
public class CacheService {
    @PostConstruct
    public void warmUp() { /* загрузить начальные данные */ }

    @PreDestroy
    public void cleanup() { /* закрыть ресурсы */ }
}
```

**Важно**: `@PostConstruct` в Java 11 переехал из `javax.annotation` в `jakarta.annotation`. С Spring 6 — только `jakarta.*`.

### 402-404. Scopes

| Scope | Когда создаётся |
|-------|-----------------|
| `singleton` (по умолчанию) | Один на контекст |
| `prototype` | Новый на каждый запрос (getBean / inject) |
| `request` | Один на HTTP-запрос (web) |
| `session` | Один на HTTP-сессию |
| `application` | Один на ServletContext |
| `websocket` | Один на WebSocket-сессию |

**Тонкость**: singleton с prototype-зависимостью. Если в singleton инжектится prototype — он будет создан один раз, и singleton всегда будет работать с этим экземпляром.

```java
@Component
public class SingletonBean {
    @Autowired private PrototypeBean p;   // создан 1 раз
    public void use() { p.doSomething(); }
}
```

**Решение**: `ObjectFactory<PrototypeBean>`, `Provider<PrototypeBean>`, `@Lookup`, или `scoped-proxy`.

```java
@Component
public class SingletonBean {
    @Autowired private ObjectFactory<PrototypeBean> factory;
    public void use() { factory.getObject().doSomething(); }  // новый каждый раз
}
```

### 405-406. Прокси в Spring

**Когда Spring создаёт прокси для бина**:
- На классе/методе есть `@Transactional`.
- На классе/методе есть `@Async`.
- На классе/методе есть `@Cacheable`/`@CacheEvict`.
- Любой `@Aspect` с pointcut на этот класс.
- `@Scope("request")` с `proxyMode`.

**Типы прокси**:
1. **JDK Dynamic Proxy** — если у бина есть интерфейс. Прокси реализует тот же интерфейс.
2. **CGLIB Proxy** — если интерфейса нет. Создаётся subclass через bytecode. Поэтому Spring требует, чтобы класс/методы НЕ были `final`.

В Spring Boot по умолчанию CGLIB (с 2.x).

### 407-408. AOP

**Aspect-Oriented Programming** — программирование «срезов» функциональности (логирование, транзакции, секьюрити), которые применяются к разным классам без копирования кода.

**Термины**:
- **Join point** — место в коде, куда можно вмешаться (вызов метода, бросание исключения).
- **Pointcut** — выражение, выбирающее join points (`execution(* com.example.service.*.*(..))`).
- **Advice** — что выполнить: `@Before`, `@After`, `@Around`, `@AfterReturning`, `@AfterThrowing`.
- **Aspect** — модуль, объединяющий pointcut и advice.

```java
@Aspect
@Component
public class LoggingAspect {
    @Around("execution(* com.example.service.*.*(..))")
    public Object log(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        Object result = pjp.proceed();
        log.info("{} took {}ns", pjp.getSignature(), System.nanoTime() - start);
        return result;
    }
}
```

### 409-411. @Transactional и self-invocation

`@Transactional` оборачивает метод в прокси, который:
1. Открывает транзакцию (или присоединяется к существующей).
2. Вызывает реальный метод.
3. Коммитит / откатывает.

**Проблема self-invocation**:

```java
@Service
public class UserService {
    public void registerUser() {
        sendEmail();   // ← вызов через this, прокси МИНУЕТ → транзакции НЕТ
    }

    @Transactional
    public void sendEmail() { ... }
}
```

`registerUser()` вызывает `sendEmail()` напрямую (через `this`), а не через прокси-обёртку. Поэтому `@Transactional` на `sendEmail` НЕ работает.

**Решения**:
1. **Разделить классы**: метод с `@Transactional` в другом сервисе.
2. **Self-injection**: инжектить себя.
   ```java
   @Autowired private UserService self;
   public void registerUser() { self.sendEmail(); }
   ```
3. **AspectJ weaving** (compile-time или load-time) — настоящие байткод-модификации, не прокси. Сложно настраивать, редко используется.
4. **`AopContext.currentProxy()`** — требует `@EnableAspectJAutoProxy(exposeProxy = true)`.

То же касается `@Async`, `@Cacheable` — все на прокси.

### 412-414. Автоконфигурация, @SpringBootApplication, starters

**@SpringBootApplication** = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`.

**Автоконфигурация** работает так:
- Spring ищет в classpath файлы `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (раньше `spring.factories`).
- Загружает `@Configuration` классы.
- Каждый класс имеет условия (`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`).
- Если условия выполнены — создаёт бины. Если бин уже есть от пользователя — не создаёт (можно переопределить).

**Starter** — POM-зависимость, тянущая нужные библиотеки + автоконфигурацию.
- `spring-boot-starter-web` → tomcat, jackson, spring-mvc.
- `spring-boot-starter-data-jpa` → hibernate, JDBC, транзакции.

### 415-417. @ComponentScan, @Configuration, @Component vs @Service vs @Repository vs @Controller

**@ComponentScan** — сканировать пакет и регистрировать бины с `@Component`. По умолчанию сканируется пакет класса с `@SpringBootApplication` и подпакеты.

**@Configuration** — класс, содержащий объявления бинов:
```java
@Configuration
public class Config {
    @Bean
    public DataSource ds() { return new HikariDataSource(); }
}
```

**@Component** — базовая аннотация. Spring увидит и зарегистрирует.

**Семантические алиасы** (функционально одинаковые, но передают намерение):
- **@Service** — бизнес-логика.
- **@Repository** — слой работы с БД. **Дополнительно** оборачивает исключения JDBC/JPA в `DataAccessException` (через `PersistenceExceptionTranslationPostProcessor`).
- **@Controller** — Spring MVC контроллер.
- **@RestController** = `@Controller` + `@ResponseBody` (REST).

### 418-420. @Autowired, @Qualifier

`@Autowired` — попросить Spring внедрить бин. Поиск:
1. По типу.
2. Если несколько кандидатов — по имени поля (или параметру).
3. Если не нашёл — `NoUniqueBeanDefinitionException`.

```java
@Service public class EmailService implements NotifyService {}
@Service public class SmsService implements NotifyService {}

@Autowired private NotifyService notify;   // ❌ два кандидата

// Решения:
@Autowired @Qualifier("emailService") private NotifyService notify;
@Autowired private NotifyService emailService;   // имя поля совпадает с beanName
@Service @Primary public class EmailService implements NotifyService {}
```

### 421. Profiles

Профили — способ иметь разные бины/конфиги для разных окружений.

```java
@Service
@Profile("prod")
public class RealEmailService implements EmailService {}

@Service
@Profile("dev | test")
public class FakeEmailService implements EmailService {}
```

Активация:
```properties
spring.profiles.active=prod
```
Или через env: `SPRING_PROFILES_ACTIVE=prod`.

```properties
# application.properties (base)
# application-dev.properties (для dev)
# application-prod.properties (для prod)
```

---

## Дополнения — часто спрашивают сверху

### @Value vs @ConfigurationProperties

**@Value** — для одиночного значения из properties / env:
```java
@Value("${db.url}") String url;
@Value("${db.timeout:5000}") int timeout;   // default
@Value("#{systemProperties['user.name']}") String user;   // SpEL
```

**@ConfigurationProperties** — для группы связанных свойств (рекомендуется для большой конфигурации):
```java
@ConfigurationProperties(prefix = "db")
public record DbProps(String url, String user, int timeout) {}
```
```yaml
db:
  url: jdbc:postgresql://localhost
  user: admin
  timeout: 5000
```

Преимущества `@ConfigurationProperties`:
- Type-safe.
- Валидация через `@Validated` + `@NotNull` / `@Min`.
- Поддерживает relaxed binding (db.maxSize / db.max-size / DB_MAX_SIZE).
- Видна в `/actuator/configprops`.

### @ControllerAdvice + @ExceptionHandler

Глобальная обработка исключений в REST:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(NotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(NotFoundException e) {
        return ResponseEntity.status(404).body(new ApiError(e.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException e) {
        var errors = e.getBindingResult().getFieldErrors().stream()
            .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
            .toList();
        return ResponseEntity.badRequest().body(new ApiError("Validation failed", errors));
    }
}
```

С Spring Boot 3 — `ProblemDetail` (RFC 7807) — стандарт для JSON ошибок:
```java
@ExceptionHandler(NotFoundException.class)
ProblemDetail handle(NotFoundException e) {
    return ProblemDetail.forStatusAndDetail(NOT_FOUND, e.getMessage());
}
```

### Валидация: Jakarta Bean Validation

```java
public record CreateUserRequest(
    @NotBlank String name,
    @Email String email,
    @Min(18) int age) {}

@PostMapping("/users")
public User create(@Valid @RequestBody CreateUserRequest req) {...}
```

Аннотации: `@NotNull`, `@NotBlank`, `@NotEmpty`, `@Size`, `@Min`, `@Max`, `@Email`, `@Pattern`, `@Past`, `@Future`, `@AssertTrue`, custom.

Группы валидации: `@Validated(OnCreate.class)`.

Caused by: `MethodArgumentNotValidException` — ловите в `@ControllerAdvice`.

### HTTP clients в Spring

| Клиент | Когда |
|--------|-------|
| `RestTemplate` | Legacy. **Не рекомендуется** для новых проектов |
| `WebClient` | Reactive, поддерживает sync (через `.block()`) |
| `RestClient` (Spring Boot 3.2+) | Fluent API, sync — современная замена RestTemplate |
| `HttpInterface` | Spring 6: декларативные клиенты по интерфейсу |

```java
@HttpExchange("/api")
interface UserClient {
    @GetExchange("/users/{id}")
    User getUser(@PathVariable Long id);
}
```

### @Lazy

Откладывает создание бина до первого использования. Полезно для:
- Тяжёлых бинов, нужных не всегда.
- Разрыва циклических зависимостей.

```java
@Lazy @Autowired private HeavyService heavy;
```

### @Conditional

Создавать бин только при условии:
```java
@Bean
@ConditionalOnProperty(name = "feature.x.enabled", havingValue = "true")
public FeatureX featureX() {...}

@ConditionalOnClass(name = "com.example.SomeClass")
@ConditionalOnMissingBean
@ConditionalOnProfile("dev")
```

Используется в автоконфигурациях Spring Boot.

### Spring Boot starters

`spring-boot-starter-X` — пакет зависимостей + autoconfig для домена X:
- `web` — Spring MVC + Tomcat + Jackson.
- `webflux` — реактивный.
- `data-jpa` — Hibernate + Spring Data.
- `security` — Spring Security.
- `actuator` — observability.
- `test` — JUnit, Mockito, MockMvc.

### ApplicationContext vs BeanFactory

- **BeanFactory** — низкоуровневая абстракция, lazy-инициализация.
- **ApplicationContext** — наследник, на практике используется всегда. Добавляет events, i18n, AOP integration, environment.

### Spring Events

```java
@Component
class OrderService {
    @Autowired ApplicationEventPublisher publisher;

    void place(Order o) {
        publisher.publishEvent(new OrderPlacedEvent(o.getId()));
    }
}

@EventListener
void onOrderPlaced(OrderPlacedEvent e) {...}

@TransactionalEventListener(phase = AFTER_COMMIT)
void onOrderPlacedAfterCommit(OrderPlacedEvent e) {...}

@EventListener
@Async
void onOrderPlacedAsync(OrderPlacedEvent e) {...}
```

Полезно для decoupling: бизнес-логика не знает о email-сервисе, который слушает.

### Embedded server

Spring Boot включает embedded Tomcat по default. Можно сменить на:
- **Jetty**: `spring-boot-starter-jetty`.
- **Undertow**: `spring-boot-starter-undertow` (быстрее на async).

С Spring Boot 3.2 — поддержка virtual threads в Tomcat:
```yaml
spring.threads.virtual.enabled: true
```

### DataSource и HikariCP

HikariCP — connection pool по default в Spring Boot. Самый быстрый.

```yaml
spring.datasource:
  url: jdbc:postgresql://localhost/db
  hikari:
    maximum-pool-size: 20
    minimum-idle: 5
    connection-timeout: 30000
    idle-timeout: 600000
    max-lifetime: 1800000
```

Тонкости:
- `maximum-pool-size` обычно 10-30. Больше — контр-продуктивно.
- При connection leak (не вернули в pool) — `leakDetectionThreshold`.
- `max-lifetime` < время удержания DB соединения (например, в PG `idle_in_transaction_timeout`).

### @Scheduled и @Async

```java
@EnableScheduling
@EnableAsync

@Scheduled(fixedRate = 60000)
public void everyMinute() {...}

@Scheduled(cron = "0 0 * * * *")
public void hourly() {...}

@Async
public CompletableFuture<String> asyncCall() {...}
```

Тонкости:
- `@Scheduled` использует один поток по default — настройте `TaskScheduler` для пула.
- `@Async` использует SimpleAsyncTaskExecutor — настройте `TaskExecutor`.
- Self-invocation не работает (как и @Transactional).

### Что часто спрашивают «между строк»

- **Циклические зависимости** — с Spring Boot 2.6+ запрещены. Лечите рефакторингом, не `@Lazy`.
- **Bean overriding** — с 2.1+ default запрещён. `spring.main.allow-bean-definition-overriding=true` — обход.
- **WebMvc vs WebFlux** — нельзя смешивать в одном приложении.
- **`@Component` vs `@Bean`** — `@Component` для своих классов (Spring создаёт), `@Bean` для third-party или явной конструкции.

---

## Подводные камни

### 1. @Transactional на private/protected/package-private методе

`@Transactional` на private методе — **не работает**. Прокси не может перехватить — у него нет доступа.

Spring 6 поддерживает protected (раньше — нет). Но безопасный вариант — `public`.

### 2. @Transactional + checked exception → НЕТ rollback

По умолчанию rollback только на `RuntimeException` и `Error`. Если бросаете `IOException` — транзакция **закоммитится**.

```java
@Transactional(rollbackFor = Exception.class)   // вернуть откат на всё
public void doIt() throws IOException { ... }
```

### 3. Circular dependencies

```java
A inject B
B inject A
// ❌ при constructor injection — ошибка при старте.
```

С Spring Boot 2.6+ Spring **запрещает** циклы по умолчанию. Раньше тихо разруливал через setter/field. Правильное решение — рефакторинг (выделить общий код в третий бин).

### 4. @Bean методы вызывают друг друга

```java
@Configuration
public class Config {
    @Bean public A a() { return new A(b()); }
    @Bean public B b() { return new B(); }
}
```

Сколько объектов `B` создастся? **Один**. Потому что Spring оборачивает `@Configuration` класс в CGLIB-прокси, и вызов `b()` внутри `a()` проходит через прокси (как в внешнем коде).

`@Configuration(proxyBeanMethods = false)` — отключить прокси, тогда `b()` создаст новый объект каждый раз.

### 5. `@ComponentScan` не видит ваш пакет

```
com.example.app.Application       // @SpringBootApplication
com.other.MyService               // ← НЕ найдётся
```

Spring сканирует **подпакеты** класса с `@SpringBootApplication`. Если ваш бин в чужом пакете — добавьте `@ComponentScan(basePackages = {"com.example", "com.other"})`.

### 6. Множественные `DataSource` / `EntityManagerFactory`

Если в проекте две БД — придётся вручную конфигурировать оба `DataSource`, `EntityManagerFactory`, `TransactionManager`. Spring Boot автоконфигурацию для второго не сделает.

### 7. @Value не подставляется в @Component, если не указан

```java
@Value("${some.prop}") private String prop;
// Если some.prop нет в properties → BeanInitializationException

@Value("${some.prop:default}") private String prop;   // ← default
```

### 8. @Async на этом же бине не работает (та же self-invocation)

```java
@Component class S {
    public void a() { b(); }    // выполнится синхронно
    @Async public void b() {}
}
```

### 9. `@PostConstruct` + `@Transactional` НЕ работает

В `@PostConstruct` прокси ещё не создан (точнее, контекст ещё не до конца проинициализирован). Транзакция не откроется.

Решение: `ApplicationRunner` / `@EventListener(ApplicationReadyEvent.class)`.

### 10. Lombok + Spring constructor injection

```java
@Service
@RequiredArgsConstructor   // Lombok сгенерит конструктор с final полями
public class OrderService {
    private final UserRepo userRepo;
    private final ProductRepo productRepo;
}
```

Это идиоматический Spring middle-код.

---

## Что рассказать на собеседовании — заготовка

> «Spring — IoC-контейнер: я объявляю компоненты, контейнер их создаёт и связывает. Инжекцию делаю через constructor — final поля, обязательные зависимости, видны циклы, легко тестировать. Bean-ы по умолчанию singleton, для prototype в singleton использую ObjectFactory. Под капотом многие фичи работают через AOP-прокси: @Transactional, @Async, @Cacheable. Поэтому self-invocation их ломает — вызываю метод через this, минуя прокси. Решаю self-injection или выносом в другой бин. По default @Transactional откатывает только на RuntimeException — для checked указываю rollbackFor. С автоконфигурацией Spring Boot смотрит classpath и conditional-аннотации, создаёт бины, которые не переопределены пользователем.»

---

## Чек-лист

- [ ] Объяснить, почему constructor injection — best practice
- [ ] Описать lifecycle бина по шагам (включая BeanPostProcessor)
- [ ] Понимать, что прокси создаются на этапе postProcessAfterInitialization
- [ ] Объяснить разницу JDK Dynamic Proxy и CGLIB
- [ ] Рассказать про self-invocation и 3 способа её обойти
- [ ] Знать, что @Transactional по умолчанию rollback только на unchecked
- [ ] Понимать singleton + prototype проблему и решение через ObjectFactory
- [ ] Знать, в чём смысл @Repository (translation of exceptions)
- [ ] Объяснить, как работают @Profile и условия автоконфигурации
- [ ] Помнить, что @PostConstruct не имеет транзакции
