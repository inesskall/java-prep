# 13. Records и Дженерики

> Records — относительно новая фича (Java 14+), но уже стандарт для DTO и value objects. Дженерики кажутся простыми, но PECS, type erasure, bounded wildcards и bridge methods регулярно валят даже опытных разработчиков.

---

## Часть 1: Records

### Что такое Record

**Record** (Java 14 preview, 16 stable) — компактный синтаксис для immutable классов-«значений». Заменяет boilerplate POJO с конструктором, геттерами, equals/hashCode/toString.

```java
public record Point(int x, int y) {}
```

Эквивалент:
```java
public final class Point {
    private final int x;
    private final int y;
    public Point(int x, int y) { this.x = x; this.y = y; }
    public int x() { return x; }
    public int y() { return y; }
    public boolean equals(Object o) { /* по x, y */ }
    public int hashCode() { /* по x, y */ }
    public String toString() { /* "Point[x=1, y=2]" */ }
}
```

### Разбор вопросов (1-10)

#### 1. Что такое Record и версия

Класс-носитель данных, появился в Java 14 (preview), стабилен в Java 16.

#### 2. Отличия от обычного класса

- **final** (нельзя наследовать).
- Поля **private final** автоматически.
- Конструктор, геттеры (`x()`, не `getX()`), equals/hashCode/toString — генерируются.
- Не может extends других классов (всегда implicit extends `java.lang.Record`).
- Может implement интерфейсы.
- Не может объявить **mutable instance** поля.

#### 3. Наследование

- Record **не может extends**, потому что уже extends `Record`. Множественное наследование классов в Java запрещено.
- От record **нельзя наследоваться** — он final.
- Record может **implement** интерфейсы.

#### 4. Дополнительные методы

Можно:
```java
public record Point(int x, int y) {
    public double distance(Point other) {
        return Math.hypot(x - other.x, y - other.y);
    }
}
```

#### 5. Автоматические методы

- Конструктор (canonical constructor).
- Аксессоры (`x()`, `y()`).
- `equals(Object)`, `hashCode()`, `toString()`.

#### 6. Переопределение конструктора

Три формы:

**Canonical (обычный)** — переопределяет генерируемый:
```java
public record Point(int x, int y) {
    public Point(int x, int y) {
        if (x < 0) throw new IllegalArgumentException();
        this.x = x;
        this.y = y;
    }
}
```

**Compact** — без объявления параметров, только тело:
```java
public record Point(int x, int y) {
    public Point {                                 // ← компактный
        if (x < 0) throw new IllegalArgumentException();
        // this.x = x; this.y = y; — авто добавит компилятор!
    }
}
```

**Дополнительный** — должен вызвать canonical:
```java
public record Point(int x, int y) {
    public Point(int x) { this(x, 0); }
}
```

#### 7. Compact constructor

См. выше. Удобно для **валидации** и **defensive copies**:
```java
public record Bag(List<Integer> items) {
    public Bag {
        Objects.requireNonNull(items);
        items = List.copyOf(items);   // переприсвоение здесь — норма
    }
}
```

#### 8. Static члены

Можно: static поля, static методы.
**Нельзя**: instance поля (только те, что в header) — компилятор запретит.

```java
public record Point(int x, int y) {
    public static final Point ORIGIN = new Point(0, 0);
    public static Point of(int x, int y) { return new Point(x, y); }
}
```

#### 9. Поля final

Все поля компонентов автоматически `private final`.

#### 10. Record как ключ HashMap

Да, отлично подходит: автоматический `equals`/`hashCode`, иммутабельность (если поля immutable).

**Ловушка** — mutable поля внутри record:
```java
public record Key(List<Integer> ids) {}
// hashCode зависит от ids.hashCode() → если ids изменится, ключ потеряется
```

#### Singleton через Record

```java
public record Singleton() {
    public static final Singleton INSTANCE = new Singleton();
    private Singleton {}   // подавляет создание извне — НЕТ, public по умолчанию
}
// Чаще через enum:
public enum Singleton { INSTANCE; }
```

Запретить публичное создание у record нельзя — canonical constructor **должен** быть как минимум того же уровня доступа, что и record. Поэтому для singleton **используйте enum**, не record.

#### Record Pattern (Java 21)

```java
record Point(int x, int y) {}
record Line(Point a, Point b) {}

if (line instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
    // деструктурировали в локальные переменные
}
```

Очень удобно для алгебраических типов (sealed + record + pattern matching switch).

---

## Часть 2: Дженерики

### Что такое дженерики

**Generics** (Java 5) — параметризация типов. Класс/метод работает с разными типами, но компилятор проверяет типобезопасность.

**До дженериков**:
```java
List list = new ArrayList();
list.add("a");
String s = (String) list.get(0);   // явный каст, риск ClassCastException
```

**С дженериками**:
```java
List<String> list = new ArrayList<>();
list.add("a");
String s = list.get(0);   // без каста, типобезопасно
```

### Type erasure

В runtime дженерик-информация **стирается**. `List<String>` и `List<Integer>` в runtime — оба просто `List`. Компилятор вставляет касты «как тогда»:

```java
List<String> l = new ArrayList<>();
l.add("a");
String s = l.get(0);
// после компиляции — l.get(0) возвращает Object, потом каст к String
```

**Следствия**:
- Нельзя `instanceof List<String>` (только `instanceof List`).
- Нельзя `new T()` или `new T[10]` — компилятор не знает, какой `T` в runtime.
- Нельзя перегрузить методы только по generic-параметру:
  ```java
  void m(List<String>) {}
  void m(List<Integer>) {}   // compile error — после стирания одна сигнатура
  ```
- В runtime через reflection generic-параметр можно достать через `Type` (для полей, методов, параметров классов) — это **не stirание для метаданных**, только для значений.

### Разбор вопросов (11-26)

#### 11-12. Что такое и преимущества

См. выше.

Преимущества:
- Типобезопасность на этапе компиляции.
- Меньше явных кастов.
- Универсальные алгоритмы (`Collections.sort`).

#### 13. Type erasure

См. выше.

#### 14. Массивы дженерик-типа

**Нельзя** напрямую:
```java
List<String>[] arr = new List<String>[10];   // ❌ compile error
```

Потому что массивы **reified** (помнят тип в runtime) и **covariant** (Object[] o = String[]; o[0] = Integer — RuntimeException), а дженерики — invariant. Это рассогласование.

Обходные:
```java
@SuppressWarnings("unchecked")
List<String>[] arr = (List<String>[]) new List[10];   // сырой массив + каст
List<List<String>> list = new ArrayList<>();          // используем List вместо массива
```

#### 15. Bounded type parameters

```java
public <T extends Number> double sumOf(List<T> list) {
    double s = 0;
    for (T t : list) s += t.doubleValue();   // доступны методы Number
    return s;
}
```

`T extends Number` — параметр ограничен.

Несколько границ:
```java
public <T extends Number & Comparable<T>> T max(List<T> list) { ... }
```

#### 16. `<? extends T>` vs `<? super T>` (wildcards)

**`<? extends T>`** — **covariance**: T или его наследник. Можно ЧИТАТЬ как T.

```java
List<? extends Number> list = new ArrayList<Integer>();   // OK
Number n = list.get(0);   // OK
list.add(Integer.valueOf(1));   // ❌ compile error — компилятор не знает, какой именно подтип
```

**`<? super T>`** — **contravariance**: T или его родитель. Можно ПИСАТЬ T.

```java
List<? super Integer> list = new ArrayList<Number>();   // OK
list.add(1);   // OK — Integer впишется в любого родителя
Number n = list.get(0);   // ❌ можно прочитать только как Object
```

#### 17. PECS (Producer Extends, Consumer Super)

Правило (Joshua Bloch):
- Если коллекция **отдаёт** (produces) T — `<? extends T>`.
- Если коллекция **принимает** (consumes) T — `<? super T>`.
- Если и то и другое — обычный T (invariant).

`Collections.copy`:
```java
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    // dest — consumer (записываем в него), src — producer (читаем из него)
}
```

#### 18. Примитивы как generic-параметры

**Нельзя**: `List<int>` — compile error.

Причина — type erasure: компилятор подставляет `Object`, примитив не подойдёт. Используйте обёртки: `List<Integer>`.

Java Project Valhalla (в работе) обещает примитивные generics (`List<int>`), но пока нет.

#### 19. Raw types

```java
List list = new ArrayList();   // raw type
list.add("a");
list.add(1);
String s = (String) list.get(1);   // ClassCastException
```

Использовать **нельзя** в новом коде. Только для совместимости со старым (pre-Java 5). Компилятор предупреждает.

#### 20. `new T()`

Нельзя — после стирания `T` неизвестен. Обходные:
- Передать `Class<T>`:
  ```java
  public <T> T create(Class<T> clazz) throws Exception {
      return clazz.getDeclaredConstructor().newInstance();
  }
  ```
- Передать `Supplier<T>`:
  ```java
  public <T> T create(Supplier<T> supplier) { return supplier.get(); }
  ```

#### 21. `List<?>` vs `List<Object>`

**`List<?>`** — список **чего-то неизвестного**. Можно только читать как Object, нельзя добавлять (кроме null).

**`List<Object>`** — список именно Object. Можно добавлять любые Object.

```java
void method(List<?> list) { list.add(null); }       // OK
void method(List<?> list) { list.add("a"); }       // ❌ compile error
void method(List<Object> list) { list.add("a"); } // OK

List<String> ss = new ArrayList<>();
List<?> wild = ss;          // OK
List<Object> obj = ss;      // ❌ List<String> НЕ подтип List<Object>
```

#### 22. Перегрузка по generic-параметру

**Нельзя**:
```java
void process(List<String> l) {}
void process(List<Integer> l) {}   // compile error — same erasure
```

Имя метода надо менять или использовать разные сигнатуры.

#### 23. Recursive type bound

```java
public <T extends Comparable<T>> T max(List<T> list) { ... }
```

`T extends Comparable<T>` — T должен быть сравним сам с собой. Это шаблон для типов, упорядочиваемых "со своими".

Пример: `Enum<E extends Enum<E>>`.

#### 24. Наследование (вариативность)

`List<String>` НЕ подтип `List<Object>`, хотя `String` подтип `Object`. **Generics invariant** по умолчанию.

Почему: если бы было ковариантно, то:
```java
List<Object> objs = new ArrayList<String>();   // если разрешить...
objs.add(1);                                    // положили Integer в List<String>!
```

Сломалась бы типобезопасность.

Для вариативности — wildcards (`? extends`, `? super`).

#### 25. Bridge methods

Компилятор иногда генерирует **bridge method** для сохранения полиморфизма после type erasure:

```java
class Box<T> { public void set(T t) {} }
class StringBox extends Box<String> { @Override public void set(String s) {} }

// После erasure StringBox.set(Object) теряется → компилятор генерирует bridge:
// public void set(Object o) { set((String) o); }
```

Видны в стектрейсе под именем «`set$Sx`» иногда — если стек кажется длинным «дважды один метод», это bridge.

#### 26. Множественные границы

```java
public <T extends Number & Comparable<T>> T max(List<T> list) { ... }
```

`T` — и Number, и Comparable<T>. Class должен быть первым (если есть), потом интерфейсы через `&`.

---

## Подводные камни

### 1. `new ArrayList<>()` — diamond operator

Java 7+: компилятор выводит generic из левой части.
```java
List<String> l = new ArrayList<>();
```

В Java 5-6 надо было дублировать:
```java
List<String> l = new ArrayList<String>();
```

### 2. Запоминать generic в runtime — через Class

```java
public class Repo<T> {
    private final Class<T> clazz;
    public Repo(Class<T> clazz) { this.clazz = clazz; }
}
```

Без `Class<T>` в runtime непонятно, какой T.

### 3. Super type token

```java
public abstract class TypeRef<T> {
    public Type getType() {
        return ((ParameterizedType) getClass().getGenericSuperclass())
                .getActualTypeArguments()[0];
    }
}
TypeRef<List<String>> ref = new TypeRef<>(){};
// ref.getType() == List<String>
```

Используется в Jackson, RestTemplate (`ParameterizedTypeReference`). Хак: тип сохранён в **сигнатуре супер-класса**, не стирается.

### 4. `instanceof T` нельзя

```java
public <T> boolean isOfType(Object o) {
    return o instanceof T;   // ❌ compile error
}
public <T> boolean isOfType(Object o, Class<T> clazz) {
    return clazz.isInstance(o);   // ✓
}
```

### 5. Static поля generic-класса

Static поля — **общие** для всех инстансов разных T. Нельзя:
```java
class Box<T> {
    static T defaultValue;   // ❌ compile error
}
```

### 6. Record с дженериком

```java
public record Pair<A, B>(A first, B second) {}
Pair<String, Integer> p = new Pair<>("a", 1);
```

Работает.

### 7. Generic + array — `T[]` через Array.newInstance

```java
@SuppressWarnings("unchecked")
public static <T> T[] makeArray(Class<T> clazz, int size) {
    return (T[]) Array.newInstance(clazz, size);
}
```

### 8. Comparable без generic — устарело

```java
public int compareTo(Object o) {...}   // legacy
public int compareTo(MyClass o) {...}  // современно, через Comparable<MyClass>
```

### 9. Record + Lombok

Record не нуждается в `@Data`, но Lombok может добавлять `@With` для копии-с-заменой одного поля. Также Lombok нельзя ставить на record-компонент.

### 10. Record и сериализация

Record имеет встроенную сериализационную семантику: при readObject вызывается canonical constructor — валидация в нём работает, инварианты сохранены. Это безопаснее обычной Java serialization.

---

## Что рассказать на собеседовании — заготовка

> «Record — синтаксический сахар для immutable data class. final, поля private final, конструктор/геттеры/equals/hashCode/toString сгенерированы. Идеально для DTO и value objects. Имеет canonical, compact, дополнительные конструкторы — compact чаще всего для валидации и defensive copy. Generic-ики в Java реализованы через type erasure — в runtime типа нет. Поэтому нельзя new T(), instanceof List<String>, перегрузка по generic-параметру. PECS: producer extends, consumer super. <? extends T> — могу читать как T, не могу писать. <? super T> — наоборот. Generics invariant — List<String> не подтип List<Object>. Для динамического type info — Class<T> или super type token (TypeRef в Jackson). Reflection видит generic в сигнатурах классов/методов/полей, но не в значениях runtime.»

---

## Чек-лист

### Records
- [ ] Объяснить отличия record от обычного класса
- [ ] Знать 3 типа конструкторов: canonical, compact, дополнительные
- [ ] Понимать, что нельзя добавить instance-поля
- [ ] Знать про record patterns (Java 21)
- [ ] Помнить про защиту mutable полей через compact constructor
- [ ] Уметь объяснить, почему для Singleton лучше enum, а не record

### Generics
- [ ] Объяснить type erasure и его следствия
- [ ] Помнить PECS на примере Collections.copy
- [ ] Различать <? extends T> и <? super T>
- [ ] Знать, что generics invariant (не covariant как массивы)
- [ ] Помнить, что нельзя new T() / new T[] / List<String>[]
- [ ] Знать про bridge methods
- [ ] Уметь использовать Class<T> и super type token для runtime
- [ ] Понимать recursive bound: T extends Comparable<T>
- [ ] Помнить, что static-поля не могут зависеть от T
- [ ] Знать про raw types и почему их избегать
