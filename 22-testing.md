# 22. Тестирование

> Если не умеете писать тесты — middle вам пока не дадут. Спрашивают: JUnit 5 базис, Mockito (mock vs spy), как изолировать тест, TestContainers, аннотации Spring Test, F.I.R.S.T, AAA. И самое главное — что именно тестировать.

---

## Пирамида тестов

```
       ┌──────┐
       │ E2E  │   медленные, дорогие, хрупкие
       └──────┘
      ┌────────┐
      │  Int   │   умеренные
      └────────┘
     ┌──────────┐
     │   Unit   │   быстрые, дешёвые, много
     └──────────┘
```

- **Unit** — один класс, всё остальное замокано. Миллисекунды.
- **Integration** — несколько компонентов вместе (например, repository + БД). Секунды.
- **E2E** — всё приложение через HTTP. Десятки секунд / минуты.

Правило: **много unit, меньше integration, минимум E2E**.

---

## JUnit 5

### Базовые аннотации

```java
import org.junit.jupiter.api.*;

class CalculatorTest {

    @BeforeAll
    static void beforeAll() {}        // один раз перед всеми

    @BeforeEach
    void setUp() {}                    // перед каждым

    @Test
    void add_two_positives() {
        assertEquals(5, calc.add(2, 3));
    }

    @AfterEach
    void tearDown() {}

    @AfterAll
    static void afterAll() {}
}
```

`@BeforeAll`/`@AfterAll` — static (по умолчанию). Если хотите non-static — `@TestInstance(Lifecycle.PER_CLASS)`.

### Test Lifecycle

По умолчанию — **PER_METHOD**: новый instance класса для каждого теста. Гарантия изоляции.

`@TestInstance(Lifecycle.PER_CLASS)` — один instance на весь класс. Тогда `@BeforeAll` может быть non-static. Но осторожно — состояние между тестами утечёт.

### Assertions

```java
assertEquals(expected, actual);
assertEquals(expected, actual, "сообщение при fail");
assertEquals(expected, actual, () -> "ленивое сообщение");
assertNotEquals(a, b);
assertNull(x); assertNotNull(x);
assertTrue(cond); assertFalse(cond);
assertArrayEquals(expected, actual);
assertSame(a, b);                       // ==
assertThrows(NPE.class, () -> ...);
assertDoesNotThrow(() -> ...);
assertTimeout(Duration.ofSeconds(2), () -> ...);
assertAll(                              // все ассерты выполнятся
    () -> assertEquals(1, x),
    () -> assertEquals(2, y));
```

**AssertJ** — fluent assertions, читаемее:
```java
assertThat(actual).isEqualTo(expected);
assertThat(list).hasSize(3).contains(1, 2);
assertThat(thrown).isInstanceOf(NPE.class).hasMessage("...");
```

### Параметризованные тесты

```java
@ParameterizedTest
@ValueSource(ints = {1, 3, 5, 7})
void isOdd(int n) { assertTrue(n % 2 != 0); }

@ParameterizedTest
@CsvSource({
    "1, 2, 3",
    "4, 5, 9"
})
void add(int a, int b, int expected) {
    assertEquals(expected, calc.add(a, b));
}

@ParameterizedTest
@MethodSource("testCases")
void test(int a, int b, int expected) { ... }

static Stream<Arguments> testCases() {
    return Stream.of(
        Arguments.of(1, 2, 3),
        Arguments.of(4, 5, 9));
}

@ParameterizedTest
@EnumSource(Color.class)
void test(Color c) { ... }

@ParameterizedTest
@NullAndEmptySource
void test(String s) { ... }
```

### Другие аннотации

```java
@DisplayName("calculator: addition works")
@Disabled("flaky, see ticket-123")
@RepeatedTest(10)
@Timeout(value = 2, unit = SECONDS)
@Tag("slow")                          // фильтрация: -Dgroups=slow
@Nested                                // вложенные классы для группировки
```

---

## Mockito

### Mock vs Spy vs Stub

- **Stub** — объект с предзаданным поведением, простой.
- **Mock** — объект, имитирующий зависимость. Все методы по умолчанию возвращают null/0/false. Поведение настраивается.
- **Spy** — реальный объект, но можно перехватывать вызовы (partial mocking).

```java
List<String> mock = Mockito.mock(List.class);
List<String> spy = Mockito.spy(new ArrayList<>());

when(mock.size()).thenReturn(10);    // mock — настраиваем
spy.add("a");                         // spy реально добавит "a"
when(spy.size()).thenReturn(100);    // но можно перехватить
```

**По умолчанию используйте mock**. Spy — для legacy-кода или сложных partial cases.

### @Mock, @InjectMocks

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock UserRepo userRepo;
    @Mock PaymentGateway payment;
    @InjectMocks OrderService service;   // создан с инжекцией mocks

    @Test
    void placesOrder() {
        when(userRepo.findById(1L)).thenReturn(Optional.of(new User()));
        when(payment.charge(any())).thenReturn(true);
        service.place(1L, BigDecimal.TEN);
        verify(payment).charge(BigDecimal.TEN);
    }
}
```

### Настройка mock — when / thenReturn / thenThrow

```java
when(repo.findById(1L)).thenReturn(Optional.of(user));
when(repo.findById(anyLong())).thenThrow(new RuntimeException());
when(repo.save(any(User.class))).thenAnswer(inv -> inv.getArgument(0));
```

**doReturn vs when**:
- `when(mock.method()).thenReturn(...)` — стандарт, но не подходит для void-методов и spy.
- `doReturn(...).when(mock).method()` — обязательно для void-методов:
```java
doNothing().when(mock).doSomething();
doThrow(new RuntimeException()).when(mock).doSomething();
```

### verify

```java
verify(mock).method();              // 1 раз
verify(mock, times(2)).method();    // 2 раза
verify(mock, never()).method();
verify(mock, atLeastOnce()).method();
verify(mock, atMost(3)).method();
verifyNoInteractions(mock);
verifyNoMoreInteractions(mock);

InOrder order = inOrder(mock1, mock2);
order.verify(mock1).a();
order.verify(mock2).b();
```

### ArgumentCaptor

Когда хотите проверить, **с какими аргументами** вызвали:
```java
ArgumentCaptor<Email> captor = ArgumentCaptor.forClass(Email.class);
verify(emailService).send(captor.capture());
Email sent = captor.getValue();
assertEquals("user@example.com", sent.getTo());
```

### Mockito с final/static

С Mockito 3.4+ можно mock-ать static методы (используя inline mock-maker):
```java
try (MockedStatic<Utils> mocked = mockStatic(Utils.class)) {
    mocked.when(Utils::nowMs).thenReturn(100L);
    ...
}
```

Аналогично можно mock-ать final-классы. Но если есть выбор — **рефакторинг лучше**: не привязывайтесь к static / final.

---

## Spring Test

### @SpringBootTest

Поднимает **весь** контекст Spring Boot. Самый тяжёлый, но самый "интеграционный":
```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class OrderControllerIT {
    @Autowired TestRestTemplate rest;
}
```

WebEnvironment:
- `MOCK` (default) — нет реального сервера, MockMvc.
- `RANDOM_PORT` / `DEFINED_PORT` — реальный embedded Tomcat.

### @WebMvcTest

Поднимает **только web слой** (контроллеры, фильтры, MessageConverters). Без service / repository — мокаем.

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mvc;
    @MockBean OrderService service;        // не реальный сервис

    @Test
    void getOrder() throws Exception {
        when(service.find(1L)).thenReturn(new Order(...));
        mvc.perform(get("/orders/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(1));
    }
}
```

Быстро (нет всего контекста), но требует @MockBean для зависимостей.

`@MockBean` (deprecated в Spring Boot 3.4) → `@MockitoBean`.

### @DataJpaTest

Только JPA слой. По default — H2 in-memory. С `@AutoConfigureTestDatabase(replace = NONE)` — реальная (TestContainers).

```java
@DataJpaTest
class UserRepoTest {
    @Autowired UserRepo repo;
    @Autowired TestEntityManager em;
}
```

### MockMvc

Тестирование контроллеров без HTTP-сервера:
```java
mvc.perform(post("/orders")
    .contentType(MediaType.APPLICATION_JSON)
    .content("""{"item": "book"}"""))
    .andExpect(status().isCreated())
    .andExpect(header().exists("Location"))
    .andExpect(jsonPath("$.id").isNumber());
```

### @Sql, @SpringBootTest + Testcontainers

```java
@SpringBootTest
@Testcontainers
class OrderIT {
    @Container
    static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", db::getJdbcUrl);
        r.add("spring.datasource.username", db::getUsername);
        r.add("spring.datasource.password", db::getPassword);
    }
}
```

---

## TestContainers

Лёгкий способ запустить Docker-контейнеры из теста. Альтернатива in-memory H2.

**Зачем не H2**:
- H2 ≠ Postgres → разные SQL-диалекты, типы. Тест на H2 пройдёт, прод упадёт.
- TestContainers даёт реальный Postgres/Kafka/Redis. Тесты ближе к проду.

**Стоимость**: тесты медленнее (старт контейнера ~5 сек). Лечится reused containers, `withReuse(true)`, или общий контейнер на класс/suite.

```java
@Container
static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:16")
    .withDatabaseName("test")
    .withUsername("test")
    .withPassword("test");
```

В Spring Boot 3.1+ есть `@ServiceConnection`:
```java
@SpringBootTest
@Testcontainers
class OrderIT {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:16");
}
```
— автоматическая конфигурация без `@DynamicPropertySource`.

---

## F.I.R.S.T

Принципы хорошего unit-теста:
- **F**ast — миллисекунды, не секунды.
- **I**solated / **I**ndependent — не зависит от других тестов, порядка, env.
- **R**epeatable — одинаковый результат каждый раз.
- **S**elf-validating — pass/fail сам, не требует ручной проверки.
- **T**imely — пишется вместе с кодом (TDD), не "потом".

---

## AAA — структура теста

**Arrange / Act / Assert**:
```java
@Test
void chargesPayment() {
    // Arrange
    var order = new Order(BigDecimal.valueOf(100));
    when(gateway.charge(any())).thenReturn(true);

    // Act
    var result = service.placeOrder(order);

    // Assert
    assertTrue(result.isSuccess());
    verify(gateway).charge(BigDecimal.valueOf(100));
}
```

В JUnit 5 / BDD стиль:
- **Given** / **When** / **Then** — то же самое, разная номенклатура.

---

## Что и как тестировать

**Тестируйте поведение, не реализацию**. Тесты не должны ломаться при рефакторинге, если поведение то же.

**Плохо**:
```java
verify(repo).save(order);
verify(emailService).send(any());
verify(logger).info(anyString());      // ← тест в плену деталей реализации
```

**Лучше**:
```java
Order saved = repo.findById(1L);
assertEquals(PAID, saved.getStatus());   // проверяем результат, не путь
```

**Что НЕ тестировать**:
- Геттеры/сеттеры — нечего проверять.
- Тривиальные методы.
- Внешние библиотеки.
- Приватные методы — тестируйте через публичный API.

**Что тестировать**:
- Бизнес-логику (расчёты, правила).
- Edge cases: null, пусто, граничные числа.
- Ошибки: что бросается, как обрабатывается.
- Контракт API.

---

## Разбор вопросов

### 543-544. Зачем юнит-тесты, виды
См. выше.

### 545-546. Аннотации JUnit 5, lifecycle
См. выше.

### 547-548. Параметризованные тесты, источники
См. выше.

### 549. Assertions
См. выше.

### 550-553. Mockito basics
См. выше.

### 554. verify
См. выше.

### 555. ArgumentCaptor
См. выше.

### 556. Тестирование исключений

```java
@Test
void throwsWhenNegative() {
    assertThrows(IllegalArgumentException.class,
        () -> service.withdraw(-1));
}

// С AssertJ:
assertThatThrownBy(() -> service.withdraw(-1))
    .isInstanceOf(IllegalArgumentException.class)
    .hasMessageContaining("negative");
```

### 557. Test doubles
- **Dummy** — объект, нужен только для сигнатуры.
- **Stub** — простой объект с заданным ответом.
- **Mock** — проверяет, как с ним взаимодействовали.
- **Spy** — реальный объект + наблюдение.
- **Fake** — реальная реализация попроще (in-memory БД).

### 558-559. TestContainers
См. выше.

### 560-562. MockMvc, @WebMvcTest, @SpringBootTest
См. выше.

### 563. Coverage, JaCoCo

JaCoCo собирает coverage:
```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
</plugin>
```

Метрики:
- **Line coverage** — % выполненных строк.
- **Branch coverage** — % выполненных веток if/else.

**Не цель**: 100% coverage. **Цель**: покрыть критичную логику. 70-80% line coverage — нормально для backend.

### 564. Flaky tests

Тесты, которые иногда падают без видимой причины. Причины:
- Зависимость от времени / порядка.
- Sleep вместо ожидания состояния.
- Shared state между тестами.
- Гонки в многопоточном коде.

Решения:
- Изоляция (PER_METHOD).
- `Awaitility` для ожидания состояния.
- Виртуальное время.
- Не игнорировать flaky — исправлять.

### 565. F.I.R.S.T, AAA
См. выше.

### 566. Тестировать приватные методы?

**Нет**, тестируйте через публичный API. Если private невозможно протестировать публично → выделите в отдельный класс (значит, не private логика).

Реально нужно — используйте reflection (но это запах).

### 567. Mutation testing

Инструмент (PIT) **мутирует** ваш код (меняет `>` на `>=`, `+` на `-` и т.д.) и запускает тесты. Если тесты **проходят** на мутированном коде → тесты слабые, не ловят регрессию.

Гораздо полезнее, чем coverage.

---

## Подводные камни

### 1. Mockito с реальными зависимостями

```java
@InjectMocks OrderService service;   // если в OrderService есть конструктор с final полями — OK
```

`@InjectMocks` пробует constructor injection, потом setter, потом field. Если в конструкторе зависимости не моки — оставит null.

### 2. `@MockBean` пересоздаёт контекст

Каждый разный набор `@MockBean` → новый Spring контекст. Кэш не помогает → медленно. Группируйте тесты с одинаковыми моками.

### 3. `@Transactional` в тестах

Откатывает транзакцию после теста — изоляция данных. Но: ленивые поля могут не подгрузиться если контекст закрылся раньше (хотя обычно работает).

### 4. Thread.sleep в тестах

```java
service.startAsync();
Thread.sleep(1000);
assertTrue(service.isDone());   // hope and pray
```

Лучше Awaitility:
```java
await().atMost(5, SECONDS).until(service::isDone);
```

### 5. Тестирование void-методов

Через verify и captor — проверяете эффекты:
```java
service.notifyUser(user);
verify(emailService).send(user.getEmail(), eq("welcome"));
```

### 6. Same mock в нескольких тестах

```java
@Mock OrderService service;

@Test void a() { when(service.find(1L)).thenReturn(...); }
@Test void b() { when(service.find(1L)).thenReturn(...); }
```

`@ExtendWith(MockitoExtension.class)` **переинициализирует** моки перед каждым тестом. Если не так — `Mockito.reset(mock)`.

### 7. Mockito не любит null в матчерах

```java
verify(mock).method(any(), eq("hello"));   // OK
verify(mock).method("a", eq("hello"));     // ❌ — если используешь матчер, ВСЕ должны быть матчерами
```

### 8. Тесты с реальным временем

```java
boolean isExpired() { return Instant.now().isAfter(deadline); }
```

В тесте без `Clock` invariant зависит от реального времени. Лучше инжектить `Clock`:
```java
private final Clock clock;
boolean isExpired() { return clock.instant().isAfter(deadline); }

// В тесте:
new Service(Clock.fixed(Instant.parse("2025-01-01T00:00:00Z"), ZoneOffset.UTC));
```

### 9. Lombok + @InjectMocks

С `@RequiredArgsConstructor` Lombok создаёт конструктор → `@InjectMocks` использует его. Без `@Mock` для каждой зависимости — null. Убедитесь, что все объявлены.

### 10. Coverage as goal

Гоняться за 100% coverage = писать бесполезные тесты на геттеры и валить уровень тестов. Coverage — ориентир, не цель.

---

## Что рассказать на собеседовании — заготовка

> «Пирамида: много unit, меньше integration, минимум E2E. JUnit 5 — @Test, @BeforeEach/All, @ParameterizedTest с источниками — ValueSource, CsvSource, MethodSource. По умолчанию новый instance на каждый тест — изоляция. Mockito: @Mock делает заглушку, @Spy — обёртку над реальным объектом, @InjectMocks внедряет моки в тестируемый. Для проверки взаимодействия — verify; чтобы захватить аргументы — ArgumentCaptor; для void методов через doNothing/doThrow. AssertJ предпочитаю стандартным assert — читаемее. В Spring: @WebMvcTest для контроллеров с MockMvc (быстро, нет полного контекста), @DataJpaTest для repository, @SpringBootTest для интеграционных. Для БД в тестах — TestContainers с реальным Postgres, не H2 — Postgres-specific SQL не сломается тихо. F.I.R.S.T: тесты быстрые, независимые, повторяемые. Тестирую поведение, не реализацию — иначе любой рефакторинг ломает тесты. На coverage не гоняюсь — лучше mutation testing через PIT, оно проверяет, ловят ли тесты регрессию.»

---

## Чек-лист

- [ ] Объяснить пирамиду тестов
- [ ] Знать аннотации JUnit 5 и lifecycle
- [ ] Уметь писать параметризованные тесты с разными источниками
- [ ] Различать mock, spy, stub, fake, dummy
- [ ] Знать @Mock, @InjectMocks, @MockBean / @MockitoBean
- [ ] Понимать when/thenReturn vs doReturn/when
- [ ] Использовать verify с timesQuantity и InOrder
- [ ] Применять ArgumentCaptor
- [ ] Различать @WebMvcTest, @DataJpaTest, @SpringBootTest
- [ ] Знать про TestContainers и почему не H2
- [ ] Помнить про F.I.R.S.T и AAA
- [ ] Объяснить, почему не тестировать private методы
- [ ] Знать про flaky tests и Awaitility
- [ ] Понимать смысл mutation testing
- [ ] Уметь инжектить Clock для тестируемого времени
