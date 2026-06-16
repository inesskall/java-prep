# 10. String

> Маленькая на первый взгляд тема — на самом деле любимая ловушка. String Pool, иммутабельность, `==` vs `equals`, `intern()`, и почему `StringBuilder` не synchronized — всё это спрашивают. Если уверенно отвечаете — впечатление сразу плюс.

---

## Что такое String

Класс из `java.lang`, представляет строку символов. **Иммутабельный** — после создания не меняется. Все методы изменения (`concat`, `replace`, `substring`) **возвращают новый String**.

Внутри (до Java 9):
```java
public final class String {
    private final char[] value;
    private int hash;   // закэшированный hashCode
}
```

С Java 9 — **compact strings**:
```java
private final byte[] value;
private final byte coder;   // LATIN1 (1 байт/символ) или UTF16 (2 байта/символ)
```

Если строка состоит из ASCII/Latin-1 — она в 2 раза компактнее. Это **огромная** экономия памяти, так как многие приложения хранят сотни тысяч ASCII-строк.

---

## String Pool

**String Pool** (Pool of Interned Strings) — специальная область в **heap** (с Java 7+, до этого PermGen), где JVM хранит уникальные строки. Цель — экономия памяти: одну и ту же строку не хранить дважды.

```java
String a = "hello";   // в pool, ссылка на него
String b = "hello";   // тот же объект из pool
String c = new String("hello");   // НОВЫЙ объект в heap, НЕ из pool
String d = c.intern();             // получить строку из pool

a == b;          // true (одна ссылка)
a == c;          // false (разные объекты)
a == d;          // true
a.equals(c);     // true
```

**Литералы** автоматически кладутся в pool на этапе class-loading.

`new String("x")` создаёт новый объект в heap, **минуя pool**.

`s.intern()` — попросить pool: если такая строка есть, вернуть её; нет — добавить и вернуть.

---

## Разбор вопросов

### 217. Как работает String Pool

При загрузке класса все строковые литералы регистрируются в pool. Pool — хэш-таблица. Поиск/вставка O(1).

С Java 7 pool в **heap** → подвержен GC (если на строку никто не ссылается, может быть удалена). До Java 7 — в PermGen → могла быть утечкой памяти при злоупотреблении `intern()`.

### 218. Литерал vs new String

```java
String a = "abc";          // pool (один объект)
String b = new String("abc");   // pool + new в heap (два объекта)
```

`new String("abc")` создаёт **новый объект**, но содержимое `"abc"` всё равно живёт в pool (для эффективности, на это ссылается `value`).

### 219. Когда использовать intern()

```java
String s = readSomeString();
s = s.intern();   // занести/взять из pool
```

**Зачем**:
- Если в приложении миллион одинаковых строк (из БД, парсинга) — `intern()` оставит один экземпляр.

**Опасности**:
- До Java 7: PermGenOutOfMemory (PermGen маленький).
- С Java 7: pool в heap, но реализация — fixed hash table. Большое количество разных интернированных строк = долгий resolve, замедление.
- Большая часть проблем уже решается **G1 String Deduplication** автоматически (см. ниже).

Правило: не нужно по умолчанию. Используйте если профайлер показал жор памяти на строках.

### 220. Почему String immutable

Это **дизайн-решение**, несколько причин:
1. **Безопасность**: String используется в hashCode-ключах, в загрузке классов, в SecurityManager. Если бы был mutable — после check можно было бы изменить.
2. **String Pool**: pool требует, чтобы строки не менялись.
3. **Thread-safety**: иммутабельный объект потокобезопасен без блокировок.
4. **HashCode cache**: можно вычислить один раз и закэшировать.
5. **Производительность**: компилятор может оптимизировать (constant folding).

### 221-222. StringBuilder vs StringBuffer

| | StringBuilder | StringBuffer |
|---|--------------|--------------|
| Thread-safe | нет | да (`synchronized`) |
| Скорость | быстрее | медленнее на ~10-30% |
| Когда | по умолчанию | если действительно нужна синхронизация |

99% случаев — `StringBuilder`. `StringBuffer` — наследие.

### 223-224. Конкатенация через "+"

```java
String s = "a" + "b" + var;
```

**До Java 8** компилятор превращал в `new StringBuilder().append("a").append("b").append(var).toString()`.

**Java 9+** использует `invokedynamic` через `makeConcatWithConstants` — выбирает оптимальную стратегию в runtime (может вообще не создавать StringBuilder).

**В цикле + дорого**:
```java
String s = "";
for (int i = 0; i < 10000; i++) s += i;   // ❌ создаёт StringBuilder на каждой итерации
```

Это создаст 10000 промежуточных строк. **Правильно** — явный StringBuilder:
```java
StringBuilder sb = new StringBuilder();
for (...) sb.append(i);
String s = sb.toString();
```

### 225-226. == vs equals

`==` сравнивает **ссылки** (адреса объектов).
`.equals()` сравнивает **содержимое**.

```java
String a = "abc";
String b = "abc";
String c = new String("abc");
a == b;          // true (один объект в pool)
a == c;          // false
a.equals(c);     // true
```

**Никогда** не сравнивайте String через `==`, кроме очень специфических случаев (например, сравнение интернированных по id).

### 227. Где хранится String Pool

- До Java 7: PermGen.
- С Java 7: **heap**.
- С Java 8: PermGen удалён, его роль (метаданные классов) — в Metaspace (нативная память). Pool по-прежнему в heap.

### 228. OOM из-за Pool

С Java 7+: pool в heap → исчерпание памяти heap. До Java 7 — PermGen OOM из-за `intern()` слишком многого.

Сейчас редкая проблема, но возможна при чрезмерном `intern()`.

### 229-230. substring() — изменение в Java 7

До Java 7: `substring` создавал новый String с **той же char[]**, только новые offset/count. Это давало O(1), но удерживало в памяти весь оригинал, даже если из него нужны только 3 байта (memory leak).

С Java 7u6: `substring` копирует char[] → O(n), но не держит лишнее.

### 231. split()

`split(regex)` — разбивает по регулярному выражению. **Внимание — regex**:
```java
"a.b.c".split(".");    // [] (пустой массив — точка это any char в regex)
"a.b.c".split("\\.");  // ["a", "b", "c"]
"a|b".split("|");      // [, a, |, b] — не очевидно
```

Для простых разделителей быстрее `StringTokenizer` или ручной парсинг.

### 232. replace() vs replaceAll()

- `replace(char, char)` / `replace(CharSequence, CharSequence)` — **обычная замена** (без regex).
- `replaceAll(regex, replacement)` — **regex**.
- `replaceFirst(regex, repl)` — только первое вхождение.

```java
"a.b".replace(".", "-");      // "a-b"
"a.b".replaceAll(".", "-");   // "---" (точка в regex = любой символ)
"a.b".replaceAll("\\.", "-"); // "a-b"
```

### 233-234. Encoding

**String внутри** — UTF-16 (или Latin-1 с Java 9). **Файлы / сети** — байты в какой-то кодировке.

```java
byte[] bytes = "привет".getBytes(StandardCharsets.UTF_8);
String s = new String(bytes, StandardCharsets.UTF_8);
```

**Никогда** не используйте без указания кодировки:
```java
"hi".getBytes();              // ❌ default charset — зависит от ОС
new String(bytes);             // ❌ default charset
```

Всегда `StandardCharsets.UTF_8`.

### 235. Compact strings

Java 9+: если строка только из Latin-1 символов (большинство европейских + ASCII), хранится в `byte[]` по 1 байту, поле `coder` = `LATIN1`. Иначе — `byte[]` по 2 байта, `coder` = `UTF16`.

Прирост: в 2 раза меньше памяти для ASCII строк, что для серверного приложения — гигантская экономия.

Включено по умолчанию. Отключение: `-XX:-CompactStrings`.

### 236. Сколько памяти занимает String?

Грубая оценка (64-bit JVM, без compressed oops):
- Заголовок объекта: 16 байт.
- Поле `byte[] value`: ссылка (8 байт).
- Поле `int hash`: 4 байта.
- Поле `byte coder`: 1 байт.
- Выравнивание: до кратного 8.
- Сам массив: 16 (заголовок) + длина (Latin-1) или длина×2 (UTF16) + выравнивание.

`"hello"` ≈ 40-50 байт.

### 237. Изменение String через рефлексию

Можно. Это плохо.
```java
String s = "hello";
Field f = String.class.getDeclaredField("value");
f.setAccessible(true);
byte[] v = (byte[]) f.get(s);
v[0] = 'H';   // изменили!
```

Теперь все ссылки на `"hello"` (включая в pool) увидят `"Hello"`. Это сломает hashCode-кэш, нарушит инварианты других объектов, использующих эту строку.

В Java 17+ модульная система это всё затрудняет (нужно `--add-opens java.base/java.lang=ALL-UNNAMED`).

### 238. String Deduplication в G1 GC

**G1 String Deduplication** (опционально, с Java 8u20):
- При GC сканируются ссылки на String.
- Если две String имеют одинаковое содержимое (но разные char[]) — `value` заменяется на одну ссылку.
- Сами String-объекты остаются разными, но массивы общие.

Включение: `-XX:+UseStringDeduplication`. С Java 18 — для G1 default включён.

Это **автоматическая** оптимизация, лучше чем ручной `intern()`.

### 239. String — Comparable, CharSequence

- `Comparable<String>`: естественный порядок — лексикографический (по UTF-16 code units).
- `CharSequence`: общий интерфейс для String / StringBuilder / StringBuffer / CharBuffer. API, работающие с любой "последовательностью символов", принимают `CharSequence`.

---

## Подводные камни

### 1. `String.format()` медленный

Использует regex и parse pattern на каждый вызов. На горячих путях — `+` или StringBuilder быстрее.

### 2. `Locale` в `toLowerCase()` / `toUpperCase()`

В турецком языке `I.toLowerCase()` = `ı` (без точки). Если работаете с тех. строками (коды, имена файлов):
```java
"FOO".toLowerCase(Locale.ROOT);   // "foo" гарантированно
```

### 3. `String.intern()` снижает производительность parallel

`intern()` — глобальная таблица с локами. На высокой конкуренции — bottleneck.

### 4. `Arrays.asList(s.split(","))` и пустые элементы

```java
",a,b,,".split(",");          // [, a, b, , ] — длина 5? нет, 4!
",a,b,,".split(",", -1);      // длина 5
```

`split` без второго аргумента **отбрасывает trailing пустые**. Часто баг.

### 5. Сравнение String через `equalsIgnoreCase`

Внутри делает `toUpperCase` для каждой пары символов — медленнее, чем `equals`. Если делаете много раз — приведите оба к lower заранее.

### 6. `String.chars()` возвращает `IntStream`

```java
"hello".chars().forEach(System.out::println);   // печатает 104, 101, ...
"hello".chars().mapToObj(c -> (char) c).forEach(System.out::println);   // h, e, ...
```

### 7. `String.matches(regex)` создаёт Pattern каждый вызов

Дорого. Если в цикле:
```java
Pattern p = Pattern.compile("\\d+");
for (String s : input) if (p.matcher(s).matches()) ...
```

### 8. `+` vs `concat` vs `StringBuilder` — производительность

- `+` (Java 9+) — самый универсальный, JIT оптимизирует.
- `concat` — 1 копирование, ок для 2 строк.
- `StringBuilder` — для **многих** конкатенаций в цикле.

### 9. `String s = null; s += "a"` → "nulla"

`+=` для String с null **не бросает NPE**. Спецификация: null превращается в "null".

### 10. `text block` (Java 15+) и trailing whitespace

```java
String json = """
    {"a": 1}
    """;
```

Compiler нормализует indentation. Но trailing whitespace может быть неожиданным. `String.stripIndent()` — явно.

---

## Что рассказать на собеседовании — заготовка

> «String — иммутабельный класс, внутри байтовый массив (с Java 9 — compact strings, byte[] с маркером Latin1/UTF16). Иммутабельность даёт безопасность, потокобезопасность, кэширование hashCode и String Pool. Литералы автоматически интернируются в pool — общая память для одинаковых строк. == сравнивает ссылки, для содержимого — equals. new String(...) минует pool. Конкатенация через + на современной Java эффективна, но в цикле — StringBuilder. StringBuffer — наследие, синхронизирован, почти не нужен. Encoding всегда явно указываю StandardCharsets.UTF_8, иначе попадаю на default charset платформы. intern() редко нужен — G1 String Deduplication делает то же автоматически.»

---

## Чек-лист

- [ ] Объяснить, почему String иммутабельный (5 причин)
- [ ] Различать литерал и new String, знать про String Pool
- [ ] Понимать разницу == и equals
- [ ] Знать про compact strings (Java 9+)
- [ ] Уметь объяснить, когда нужен StringBuilder, а когда нет
- [ ] Помнить, что StringBuffer — synchronized, редко нужен
- [ ] Знать про изменение substring в Java 7
- [ ] Помнить про опасности split (regex, trailing empty)
- [ ] Всегда явно указывать кодировку (StandardCharsets.UTF_8)
- [ ] Знать про String Deduplication в G1
- [ ] Понимать, что замена через рефлексию ломает кэш и pool
