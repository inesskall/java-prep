# 3. HashMap / equals / hashCode

> Эту тему спрашивают на собеседовании практически всегда. Просят нарисовать на доске устройство, рассказать что такое коллизии, и обязательно — контракт equals/hashCode. Если не знаете — это сразу junior.

---

## Что такое HashMap простыми словами

HashMap — это структура «ключ → значение» с **в среднем O(1) на поиск/вставку**. Работает через хэширование: ключ преобразуется в число, по числу выбирается «корзина» (bucket), куда кладётся пара.

**Зачем нужно**: если бы для поиска значения по ключу мы перебирали список — O(n). С хэшированием — O(1).

---

## Внутреннее устройство HashMap

### Поля
```java
transient Node<K,V>[] table;        // массив корзин
int size;                            // количество пар
int threshold;                       // capacity × loadFactor — после rehashing
final float loadFactor;              // по умолчанию 0.75
static final int DEFAULT_INITIAL_CAPACITY = 16;
```

### Node
```java
static class Node<K,V> {
    final int hash;       // закэшированный хэш
    final K key;
    V value;
    Node<K,V> next;       // следующий узел в bucket-е (LinkedList)
}
```

### Поток put(K, V)

1. **Вычислить hash**: `hash = key.hashCode() ^ (key.hashCode() >>> 16)` — старшие 16 бит «подмешивают» к младшим (чтобы избежать коллизий, когда низкие биты совпадают).
2. **Индекс bucket-а**: `index = (n - 1) & hash`, где `n` — размер таблицы. Это работает быстро, потому что `n` всегда степень двойки (тогда `& (n-1)` эквивалентно `% n`).
3. **Если bucket пуст** — создать узел, положить.
4. **Если bucket занят**:
   - Пройти по цепочке (LinkedList) и сравнить ключи через `equals`.
   - Найден → перезаписать значение.
   - Не найден → добавить в конец цепочки.
5. **Если в bucket > 8 узлов** и размер таблицы ≥ 64 → bucket превращается в **Red-Black Tree** (treeify). Это с Java 8.
6. **Если size > threshold** → `resize()` (×2 таблицу + перераспределить элементы).

### Поток get(K)

1. Вычислить hash → найти индекс bucket-а.
2. Пройти по цепочке (или дереву) — сравнивать через `equals`.
3. Вернуть значение.

---

## Контракт equals/hashCode — это ОБЯЗАТЕЛЬНО

Если переопределяете `equals()` — **должны** переопределить `hashCode()`. И наоборот.

### Правила equals
1. **Рефлексивность**: `x.equals(x) == true`.
2. **Симметричность**: `x.equals(y) == y.equals(x)`.
3. **Транзитивность**: `x.equals(y) && y.equals(z)` → `x.equals(z)`.
4. **Консистентность**: повторные вызовы дают тот же результат, если объекты не изменились.
5. **`x.equals(null) == false`**.

### Правила hashCode
1. Если `x.equals(y)` → `x.hashCode() == y.hashCode()` (**обязательно**).
2. Если `x.hashCode() == y.hashCode()` → `x.equals(y)` НЕ обязательно (это коллизия — нормально).
3. Множественные вызовы дают одинаковый результат, если объект не изменился.

### Правильная реализация

```java
public class Person {
    private final String name;
    private final int age;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Person p)) return false;
        return age == p.age && Objects.equals(name, p.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
}
```

**Лучше**: используйте `record` (Java 14+) — он сгенерирует корректные equals/hashCode за вас.

---

## Разбор вопросов

### 262-265. Устройство, bucket, коллизии

**Bucket** — ячейка в массиве `table`. Bucket-ов изначально 16. Каждый bucket может содержать список (или дерево) узлов.

**Коллизия** — когда два разных ключа попадают в один bucket. Происходит когда:
- Два ключа имеют одинаковый `hashCode()`.
- Или разные `hashCode()`, но одинаковый индекс после `& (n-1)`.

**HashMap справляется** через цепочку в bucket-е (а с Java 8 — через дерево при > 8 элементов).

### 266-267. Что происходит при достижении 8 элементов в bucket

**Treeify**: bucket превращается из LinkedList в **Red-Black Tree**. Поиск падает с O(n) до O(log n).

**НО**: treeify происходит только если размер таблицы ≥ **64**. Если меньше — будет resize() вместо treeify.

При уменьшении до 6 элементов → дерево обратно превращается в список (**untreeify**).

### 268-272. Контракт equals/hashCode и его нарушения

**Если переопределили equals, не переопределили hashCode**:
```java
class BadKey {
    int id;
    public boolean equals(Object o) { return ((BadKey)o).id == this.id; }
    // hashCode() по умолчанию — от Object → разные для каждого объекта
}

Map<BadKey, String> map = new HashMap<>();
map.put(new BadKey(1), "a");
map.get(new BadKey(1));   // null! Положили в один bucket, ищем в другом.
```

**Если переопределили hashCode, не equals**:
```java
class BadKey2 {
    int id;
    public int hashCode() { return id; }
    // equals() по умолчанию — сравнение по ссылке
}

Map<BadKey2, String> map = new HashMap<>();
map.put(new BadKey2(1), "a");
map.get(new BadKey2(1));   // null! В правильный bucket попали, но equals false.
```

### 273-274. Изменяемые ключи в HashMap

```java
class MutableKey {
    int id;
    public int hashCode() { return id; }
    public boolean equals(Object o) { return ((MutableKey)o).id == this.id; }
}

MutableKey k = new MutableKey();
k.id = 1;
map.put(k, "a");
k.id = 2;          // ← опасность!
map.get(k);        // null! Ищем в bucket для 2, но положили в bucket для 1.
map.containsKey(k); // false. Но при итерации ключ виден.
```

**Никогда не используйте mutable ключи**. Используйте `String`, `Integer`, `record`, классы с `final` полями.

### 275-276. Требования к ключу

- Хороший `hashCode()` (равномерное распределение).
- Корректный `equals()`.
- **Иммутабельность**: hashCode не должен меняться после put.
- (Желательно) Быстрый `hashCode()` — он вызывается часто.

**Почему String популярный ключ**:
- Иммутабельный → hashCode стабилен.
- Хороший `hashCode()` (полином по символам).
- Закэшированный hashCode внутри String (вычисляется один раз).

### 277-280. Load factor, capacity, rehashing

**Capacity** — размер массива `table`. По умолчанию 16. Всегда **степень двойки**.

**Load factor** — порог заполнения. По умолчанию 0.75. Чем больше — тем плотнее набивается мапа, больше коллизий, меньше памяти. Чем меньше — меньше коллизий, больше памяти.

**Threshold = capacity × loadFactor**. По умолчанию: 16 × 0.75 = 12. При достижении → resize.

**Rehashing**:
- Создаётся новый массив **в 2 раза больше**.
- Каждый элемент **перевычисляется** на новое место. (С Java 8 оптимизация: элемент остаётся в старом индексе ИЛИ в `oldIndex + oldCapacity` — это можно вычислить по одному биту хэша.)
- Дорого! Если знаете заранее размер — задайте capacity:
```java
new HashMap<>(expectedSize / 0.75 + 1);
```
Или с Java 19: `HashMap.newHashMap(expectedSize)`.

### 281-282. Сложность

**Средняя**: O(1) для `get/put`.

**Худший случай**:
- До Java 8: O(n) — все элементы в одном bucket в LinkedList.
- С Java 8: O(log n) — благодаря treeify до Red-Black Tree.

Чтобы получить плохую сложность — нужно либо ужасный hashCode, либо специальная атака (Hash DoS attack — отправка ключей со специально подобранными хэшами).

### 283-284. HashMap в многопотоке, ConcurrentHashMap

**HashMap не thread-safe**: при одновременных put может потеряться элемент, бесконечный цикл при resize (до Java 8), `NullPointerException`.

**ConcurrentHashMap**:
- Java 7: 16 сегментов, лок на сегмент.
- Java 8+: лок на bucket (первый узел). Чтение без блокировок. Запись лочит только конкретный bucket.
- CAS для пустых bucket-ов.
- Запрещает `null` ключи и значения (в HashMap — разрешены оба).

### 285-286. null в HashMap

- **Ключ null**: можно один. Кладётся в `table[0]` без вызова hashCode.
- **Значение null**: можно сколько угодно.
- Но `map.get(k) == null` неоднозначно: «нет ключа» или «есть, но null». Используйте `containsKey()`.

### 287. HashMap vs Hashtable

| | HashMap | Hashtable |
|---|---------|-----------|
| Thread-safe | нет | да (synchronized на каждом методе) |
| null ключ/значение | да | нет |
| Версия | 1.2 | 1.0 (наследие) |
| Производительность | быстрая | медленная |

**Никогда не используйте Hashtable**. Если нужна потокобезопасность — `ConcurrentHashMap`.

### 288. WeakHashMap

Ключи хранятся как `WeakReference`. Если на ключ нет других ссылок (кроме самой мапы) — GC может удалить ключ, и запись исчезнет.

Применение: кэши, метаданные объектов. Если объект «умер» — не надо помнить о нём.

```java
WeakHashMap<Object, String> map = new WeakHashMap<>();
Object k = new Object();
map.put(k, "a");
k = null;
System.gc();
// map может быть пустой
```

### 289. Как выбрать initial capacity

Если знаете, что в мапе будет ~N элементов:
```java
new HashMap<>((int)(N / 0.75) + 1);
```
Java 19+:
```java
HashMap.newHashMap(N);
```

Это избавит от resize-ов при наполнении.

### 290. ArrayList или HashMap для пар?

Если N маленькое (≤ ~10) и нужно искать редко — ArrayList. Линейный поиск, но cache locality хорошая.
Если N большое или искать часто — HashMap. O(1) vs O(n).

---

## Дополнения

### Точные пороги Java 8+

- **TREEIFY_THRESHOLD = 8** — если в bucket-е > 8 узлов и таблица ≥ 64 → treeify.
- **UNTREEIFY_THRESHOLD = 6** — при удалении, если в дереве ≤ 6 → обратно в LinkedList.
- **MIN_TREEIFY_CAPACITY = 64** — без этого размера treeify не происходит, вместо него — resize.
- **Default capacity = 16**, всегда **степень двойки**.
- **Default load factor = 0.75** — компромисс между памятью и временем.

### Hash-функция и распределение

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

XOR верхних 16 бит с нижними — нужно потому что индекс берётся через `(n-1) & hash`, а n обычно небольшое (низкие биты). Без перемешивания плохой `hashCode()` (например, тот, что возвращает большое число с одинаковыми низкими битами) даёт коллизии.

### LinkedHashMap для LRU кэша

```java
public class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    public LRUCache(int capacity) {
        super(16, 0.75f, true);   // accessOrder = true!
        this.capacity = capacity;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> e) {
        return size() > capacity;
    }
}
```

С `accessOrder=true` каждый `get()` перемещает элемент в конец списка. `removeEldestEntry` — кастомная логика когда выбрасывать.

**Не thread-safe**. Для concurrent LRU — Caffeine.

### IdentityHashMap

Уникальная мапа: ключи сравниваются через **`==`**, не `equals()`. Hash — `System.identityHashCode()`.

Применения:
- Графы объектов (отслеживание visited).
- Сериализация: разные объекты с одинаковым содержимым должны быть разными.

### Immutable Map (Java 9+)

```java
Map<String, Integer> m = Map.of("a", 1, "b", 2);          // до 10 пар
Map<String, Integer> big = Map.ofEntries(
    Map.entry("a", 1),
    Map.entry("b", 2));
Map<String, Integer> copy = Map.copyOf(otherMap);
```

Immutable, бросают `UnsupportedOperationException` на изменение. Нет порядка (специально randomized — чтобы не полагались).

### Что бывает на собеседовании ещё

- **«Можно ли использовать this как ключ?»** — да, используется `Object.hashCode()` и `Object.equals()` (по identity). Часто проблема — два логически одинаковых объекта не будут "равны".
- **«Что эффективнее: переопределить hashCode или сделать его быстрым?»** — оба важны. Быстрый, но плохо распределяющий → коллизии и медленный поиск.
- **«Как кэшировать hashCode?»** — поле + lazy init: `if (hash == 0) hash = compute();`. Так делает String.
- **«Что лучше для key: Integer или int?»** — Integer (HashMap не работает с примитивами). Для частых операций — рассмотрите специальные библиотеки (Eclipse Collections, fastutil) с примитивными мапами.

---

## Подводные камни

### 1. record + изменяемое поле = поломка

`record` генерирует hashCode на основе полей. Если в record положить **изменяемый объект** (например, `List`) и потом его поменять — hashCode тоже поменяется.

```java
record Box(List<Integer> items) {}
Box b = new Box(new ArrayList<>(List.of(1)));
map.put(b, "a");
b.items().add(2);     // мутируем!
map.get(b);            // null
```

### 2. equals по primary key — будь осторожен с пустым PK

Частая практика — equals/hashCode по `id` в Entity. Но что если объект ещё не сохранён и `id == null`?

```java
public int hashCode() { return Objects.hash(id); }
// При id=null hashCode всегда одинаковый.
// Несохранённые объекты все попадают в один bucket → деградация.
```

Совет: или equals по бизнес-ключу, или используйте `getClass().hashCode()` для несохранённых, или просто не кладите несохранённые в HashSet.

### 3. Наследование ломает симметрию equals

```java
class Point { int x, y; ... }
class ColoredPoint extends Point { String color; ... }

new Point(1,2).equals(new ColoredPoint(1,2,"red"));  // true (по x,y)
new ColoredPoint(1,2,"red").equals(new Point(1,2));  // false (color != ...)
// Симметрия нарушена!
```

Решения: или `getClass()` в equals (теряем полиморфизм), или композиция вместо наследования, или Effective Java item 10.

### 4. `Objects.hash()` — alloc на каждый вызов

`Objects.hash(a, b)` создаёт массив `Object[]` внутри. Если hashCode дёргается миллион раз — это аллокации. Для горячего кода пишите вручную:
```java
public int hashCode() {
    int h = 17;
    h = 31 * h + (name == null ? 0 : name.hashCode());
    h = 31 * h + age;
    return h;
}
```

### 5. Цикл put(k, v) в map → бесконечный цикл (до Java 8)

При rehashing в многопоточке могла образоваться циклическая связь в bucket → следующий get уходил в бесконечный цикл, 100% CPU. **Используйте ConcurrentHashMap**.

### 6. computeIfAbsent для HashMap не thread-safe

```java
Map<K, List<V>> map = new HashMap<>();
map.computeIfAbsent(k, x -> new ArrayList<>()).add(v);
// В многопотоке — UB.
// Для ConcurrentHashMap — атомарно и безопасно.
```

### 7. `keySet().remove()` модифицирует мапу

```java
map.keySet().remove(k);   // эквивалентно map.remove(k)
// Это **view**, а не копия. Изменения проксируются.
```

То же с `values()` и `entrySet()`.

### 8. HashMap iteration ≠ insertion order

```java
HashMap<Integer, String> m = new HashMap<>();
m.put(3,"a"); m.put(1,"b"); m.put(2,"c");
// Итерация может быть в любом порядке.
```
Если нужен порядок вставки — `LinkedHashMap`. Сортировка по ключу — `TreeMap`.

---

## Что рассказать на собеседовании — заготовка

> «HashMap — хэш-таблица, массив bucket-ов размером 16 по умолчанию. По ключу считается hashCode, перемешивается со сдвигом, и берётся `(n-1) & hash` — индекс. Коллизии разруливаются цепочкой узлов, а с Java 8 при > 8 элементов в bucket — деревом, чтобы худший случай был O(log n), а не O(n). При 75% заполнении делается resize в 2 раза с перераспределением. equals и hashCode переопределяю всегда вместе — иначе мапа сломается: одинаковые объекты в разных bucket или в одном bucket, но не находятся через equals. Для многопотока беру ConcurrentHashMap — он лочит на уровне bucket, чтение без блокировок, но не допускает null. Ключи всегда делаю иммутабельными — если hashCode изменится после put, мапа потеряет элемент.»

---

## Чек-лист

- [ ] Нарисовать на доске устройство HashMap (массив bucket-ов, цепочки, дерево)
- [ ] Объяснить, как работает put и get пошагово
- [ ] Сформулировать контракт equals/hashCode — все 5 правил equals
- [ ] Показать, что сломается, если переопределить только одно
- [ ] Объяснить, что такое treeify и при каких условиях
- [ ] Знать про load factor, threshold, resize
- [ ] Объяснить, чем ConcurrentHashMap отличается от HashMap и Hashtable
- [ ] Помнить, что HashMap допускает null ключ и значения, ConcurrentHashMap — нет
- [ ] Знать про WeakHashMap и LRU через LinkedHashMap
- [ ] Понимать, почему mutable ключи — это бомба
