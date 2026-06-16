# 27. Сериализация и JSON

> Сериализация в Java — две разные темы: Java Serializable (legacy, опасный) и JSON-сериализация через Jackson (текущий стандарт). На middle ждут понимания: serialVersionUID, transient, проблемы Java serialization, аннотации Jackson, циклические ссылки, DTO vs Entity.

---

## Java Serialization

### Что это

Преобразование объекта в **поток байтов** (для сохранения / передачи) и обратно.

```java
class User implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    private transient String password;   // не сериализуется
}

try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("user.dat"))) {
    out.writeObject(user);
}
try (ObjectInputStream in = new ObjectInputStream(new FileInputStream("user.dat"))) {
    User u = (User) in.readObject();
}
```

### Serializable интерфейс

Маркер (без методов). Просто говорит JVM: "этот класс можно сериализовать".

### serialVersionUID

Версия класса. При десериализации сравнивается с serialVersionUID в потоке:
- Совпадают → ОК.
- Не совпадают → `InvalidClassException`.

```java
private static final long serialVersionUID = 1L;
```

**Если не указать** — компилятор вычислит сам, по структуре класса. **Любое изменение** (новое поле, перенаименование) → разный UID → старые сериализованные объекты не десериализуются.

**Best practice**: всегда указывайте явно. Меняйте только при намеренном breaking change.

### transient

Поле не сериализуется. Полезно для:
- Чувствительных данных (пароли).
- Производных значений (можно пересчитать).
- Ссылок на не-Serializable объекты.

При десериализации — поле получает дефолт (null/0/false).

### Проблемы Java Serialization

1. **Безопасность** — десериализация чужого потока = выполнение произвольного кода. Источник CVE.
2. **Versioning сложен** — изменения класса ломают совместимость.
3. **Производительность** — медленнее JSON/Protobuf.
4. **Размер** — большие байтстримы.
5. **Не human-readable**.
6. **Java-only**.

> Joshua Bloch (Effective Java): "There is no reason to use Java serialization in any new system you write."

**Замена**: JSON, Protobuf, Avro.

### readObject, writeObject

Можно кастомизировать:
```java
private void writeObject(ObjectOutputStream out) throws IOException {
    out.defaultWriteObject();   // стандартная запись
    // дополнительная логика
}
private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
    in.defaultReadObject();
    // валидация после десериализации
}
```

### Externalizable

Полный контроль над сериализацией:
```java
class User implements Externalizable {
    public void writeExternal(ObjectOutput out) {...}
    public void readExternal(ObjectInput in) {...}
}
```

Требует public no-arg constructor (для десериализации).

---

## Jackson — стандарт для JSON

### Базис

```java
ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(user);
User u = mapper.readValue(json, User.class);

// Дерево:
JsonNode tree = mapper.readTree(json);
String name = tree.get("name").asText();

// Полиморфизм:
List<User> users = mapper.readValue(json, new TypeReference<List<User>>() {});
```

### Аннотации

```java
public class User {
    @JsonProperty("user_name")
    private String name;

    @JsonIgnore
    private String password;

    @JsonInclude(JsonInclude.Include.NON_NULL)
    private String email;

    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd")
    private LocalDate birthDate;

    @JsonCreator
    public User(@JsonProperty("user_name") String name) { this.name = name; }
}
```

#### Основные

- `@JsonProperty("name")` — другое имя в JSON.
- `@JsonIgnore` — исключить.
- `@JsonIgnoreProperties({"a", "b"})` — на классе, исключить несколько.
- `@JsonInclude(NON_NULL)` — не сериализовать null.
- `@JsonInclude(NON_EMPTY)` — не сериализовать пустые коллекции/строки.
- `@JsonFormat` — формат даты, числа.
- `@JsonCreator` + `@JsonProperty` — для immutable классов (как создавать).
- `@JsonAlias({"name", "full_name"})` — читать из любого из этих ключей.

#### Полиморфизм

```java
@JsonTypeInfo(use = Id.NAME, property = "type")
@JsonSubTypes({
    @JsonSubTypes.Type(value = Cat.class, name = "cat"),
    @JsonSubTypes.Type(value = Dog.class, name = "dog")
})
abstract class Animal {}
class Cat extends Animal {}
class Dog extends Animal {}
```

JSON:
```json
{"type": "cat", "name": "Murka"}
```

### Циклические ссылки

```java
class User { List<Order> orders; }
class Order { User user; }
```

Сериализуем User → User.orders → Order.user → User.orders → ... → StackOverflowError.

Решения:
- `@JsonIgnore` на одной стороне.
- `@JsonManagedReference` + `@JsonBackReference`:
```java
class User {
    @JsonManagedReference List<Order> orders;
}
class Order {
    @JsonBackReference User user;
}
// Order.user не сериализуется
```
- `@JsonIdentityInfo`:
```java
@JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id")
class User {...}
```
Первое появление User — полный объект, последующие — только id.

### Даты / java.time

Без модуля `jackson-datatype-jsr310` Jackson не умеет `LocalDate`. Spring Boot подключает автоматически.

```java
ObjectMapper mapper = new ObjectMapper();
mapper.registerModule(new JavaTimeModule());
mapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);   // в строки ISO, не как long
```

Spring Boot конфигурация:
```yaml
spring.jackson:
  serialization.write-dates-as-timestamps: false
  default-property-inclusion: non_null
  date-format: "yyyy-MM-dd'T'HH:mm:ss.SSSXXX"
  time-zone: UTC
```

### Кастомные сериализатор / десериализатор

```java
public class MoneySerializer extends JsonSerializer<Money> {
    @Override
    public void serialize(Money m, JsonGenerator gen, SerializerProvider sp) throws IOException {
        gen.writeString(m.getAmount() + " " + m.getCurrency());
    }
}

@JsonSerialize(using = MoneySerializer.class)
private Money price;

// Или регистрировать модуль:
SimpleModule module = new SimpleModule();
module.addSerializer(Money.class, new MoneySerializer());
mapper.registerModule(module);
```

### DTO vs Entity

**Антипаттерн**: отдавать Entity из контроллера:
- Утечка внутренней структуры (как у вас БД устроена).
- Циклические ссылки.
- LazyInitializationException, когда сериализуется LAZY-связь.
- Security — может вернуть лишние поля (password hash).

**DTO** (Data Transfer Object) — отдельный класс для API. Plain record / class с нужными полями.

```java
record OrderDto(Long id, BigDecimal total, String customerName) {}

// В контроллере:
@GetMapping("/orders/{id}")
OrderDto get(@PathVariable Long id) {
    return mapper.toDto(service.findById(id));
}
```

Маппинг:
- Вручную.
- **MapStruct** — генерирует код, type-safe, быстро.
- **ModelMapper** — рефлексия, медленно.

### Spring Boot конфигурация ObjectMapper

```java
@Bean
public Jackson2ObjectMapperBuilderCustomizer customizer() {
    return builder -> builder
        .featuresToDisable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
        .featuresToEnable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
}
```

Или один ObjectMapper:
```java
@Bean
@Primary
public ObjectMapper objectMapper() {
    return JsonMapper.builder()
        .addModule(new JavaTimeModule())
        .addModule(new ParameterNamesModule())   // для record / Kotlin
        .build();
}
```

---

## Альтернативы Jackson

- **Gson** (Google) — проще, медленнее.
- **JSON-B** (Jakarta EE) — стандарт.
- **kotlinx.serialization** — для Kotlin.

В Spring Boot — Jackson, не нужно ничего менять.

---

## Другие форматы

### Protobuf

Бинарный, schema-first:
```proto
syntax = "proto3";
message User {
  int32 id = 1;
  string name = 2;
}
```

Преимущества:
- Меньше размер (в разы).
- Быстрее парсинг.
- Schema evolution (новые поля = старые игнорируют).
- Контракт.

Минусы:
- Не human-readable.
- Нужна кодогенерация.
- Полиглотный, но требует setup.

Используется в gRPC.

### Avro

Schema-first, поддерживает schema evolution. Стандарт в Kafka с Schema Registry.

---

## Разбор вопросов

### 633-634. Сериализация, Serializable
См. выше.

### 635-636. serialVersionUID
См. выше.

### 637. transient
См. выше.

### 638. Проблемы Java serialization
См. выше.

### 639-641. Jackson, ObjectMapper, @JsonProperty
См. выше.

### 642-643. @JsonIgnore, @JsonInclude, @JsonCreator
См. выше.

### 644-645. null, @JsonFormat
См. выше.

### 646. Даты
См. выше.

### 647. Кастомные сериализаторы
См. выше.

### 648. @JsonTypeInfo
См. выше.

### 649. Циклические ссылки
См. выше.

### 650. writeValueAsString vs readValue
- `writeValueAsString(obj)` — объект → JSON-строка.
- `readValue(json, Class)` — JSON → объект.
- `writeValue(File, obj)` — записать в файл.
- `readTree(json)` — JsonNode (дерево).

### 651. ObjectMapper глобально в Spring Boot
См. выше.

### 652. DTO vs Entity
См. выше.

---

## Подводные камни

### 1. Jackson и no-arg constructor

По default Jackson требует **публичный no-arg constructor**. Для record / immutable классов — `@JsonCreator` + `@JsonProperty` или `jackson-module-parameter-names`:

```java
public record User(@JsonProperty("name") String name) {}
```

С `ParameterNamesModule` имена параметров берутся из bytecode (нужен `-parameters` флаг компилятора, в Spring Boot включён).

### 2. Lombok + Jackson

`@Data` создаёт сеттеры — Jackson инжектит через сеттеры. Для immutable — `@AllArgsConstructor` + `@Builder` или record.

### 3. Unknown properties

```java
mapper.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);   // ignore, default в Boot
```

По default Spring Boot **не падает** на unknown — удобно для версионирования API.

### 4. Циклические ссылки и Spring Data

Entity с bidirectional `@OneToMany` → Jackson зациклится при автосериализации.

Лечится:
- DTO (рекомендуется).
- `@JsonIgnore` на обратной связи.
- `@JsonManagedReference` + `@JsonBackReference`.

### 5. `BigDecimal` округление

```json
{"price": 0.1}        // как число — теряет точность
{"price": "0.10"}     // как строка — сохраняет
```

```java
mapper.enable(JsonGenerator.Feature.WRITE_BIGDECIMAL_AS_PLAIN);
mapper.enable(DeserializationFeature.USE_BIG_DECIMAL_FOR_FLOATS);
```

### 6. Long vs Number в JS

JavaScript теряет точность для `long > 2^53`. Возвращайте как String:
```java
@JsonSerialize(using = ToStringSerializer.class)
private Long id;
```

### 7. enum

```json
{"status": "ACTIVE"}
```

```java
@JsonProperty("ACTIVE") ACTIVE,
@JsonProperty("INACTIVE") INACTIVE;
```

Без аннотаций — по `name()`. Используют `@JsonValue` на методе для custom:
```java
public enum Status {
    ACTIVE("a"), INACTIVE("i");
    private final String code;
    Status(String code) { this.code = code; }
    @JsonValue public String getCode() { return code; }
}
```

### 8. Date vs LocalDate vs Instant

`Date` — legacy, mutable, timezone-naive. Используйте `LocalDate`/`LocalDateTime`/`Instant`.

`Instant` — момент UTC, для API между сервисами идеально. `OffsetDateTime` — с явным offset, тоже хорошо для API.

### 9. Сериализация null vs пропуск

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
private String optional;
// "optional" не появится в JSON если null.
```

Иногда клиент ожидает `"field": null` — для отличия "не задано" от "явно null". Тогда не используйте NON_NULL.

### 10. JSON Patch (RFC 6902)

Когда хотите послать **изменения**, не весь объект:
```json
[{"op": "replace", "path": "/name", "value": "Vasya"}]
```

В Spring — `json-patch` библиотека.

### 11. Streaming для больших JSON

`mapper.readValue()` грузит весь JSON в память. Для гигантов:
```java
JsonParser parser = mapper.getFactory().createParser(file);
while (parser.nextToken() != null) {...}
```

Или `mapper.readerFor(User.class).readValues(file)`.

### 12. Сериализация Optional

`Optional<String>` сериализуется в `{"value": "x"}` или null? По default — странно. Подключите `Jdk8Module`:
```java
mapper.registerModule(new Jdk8Module());
```

С ним `Optional.of("x")` → `"x"`, `Optional.empty()` → `null`.

---

## Что рассказать на собеседовании — заготовка

> «Java Serialization (Serializable, ObjectOutputStream) — legacy и опасный: десериализация чужого потока = выполнение кода (источник CVE), versioning сложен, не human-readable, Java-only. Bloch писал — не использовать в новом коде. Для transient полей пропускается, serialVersionUID лучше задавать явно — иначе любая правка ломает совместимость. Стандарт — JSON через Jackson. ObjectMapper в Spring Boot настраивается через application.yml или Builder. Аннотации: @JsonProperty переименовать, @JsonIgnore исключить, @JsonInclude(NON_NULL) опускать null, @JsonFormat для дат, @JsonCreator для immutable. Polymorphic через @JsonTypeInfo + @JsonSubTypes. Циклические ссылки между Entity лечатся DTO — главное правило: Entity не отдаю из контроллера, иначе утечка структуры, LazyInit и проблемы с security. Маппинг между Entity и DTO — MapStruct, генерирует код, type-safe. Для high-throughput / cross-language — Protobuf (gRPC) или Avro (Kafka). Гочи: Lombok @Data делает Jackson через сеттеры — для immutable лучше record + ParameterNamesModule. Long > 2^53 теряет точность в JS — серилизую как String.»

---

## Чек-лист

### Java Serialization
- [ ] Знать про Serializable, serialVersionUID, transient
- [ ] Объяснить, почему Java serialization устарела
- [ ] Знать про readObject/writeObject и Externalizable
- [ ] Помнить про security risk (deserialization attacks)

### Jackson
- [ ] Уметь сериализовать/десериализовать через ObjectMapper
- [ ] Знать основные аннотации: @JsonProperty, @JsonIgnore, @JsonInclude, @JsonFormat
- [ ] Понимать @JsonCreator для immutable / record
- [ ] Знать про @JsonTypeInfo для полиморфизма
- [ ] Уметь решать циклические ссылки (3 способа)
- [ ] Помнить про JavaTimeModule для java.time
- [ ] Знать про ParameterNamesModule для record

### Архитектура
- [ ] Знать про DTO vs Entity и почему не отдавать Entity из контроллера
- [ ] Помнить про MapStruct для маппинга
- [ ] Знать про Protobuf и Avro как альтернативы JSON
- [ ] Понимать про потерю точности Long в JS
- [ ] Знать про BigDecimal в JSON
