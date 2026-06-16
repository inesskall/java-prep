# 29. Алгоритмы и структуры данных

> На middle-собеседовании по Java live coding обычно не требуют LeetCode hard. Спросят про Big O, сложности операций коллекций, базовые алгоритмы (binary search, sort), деревья/графы и популярные задачи: дубликаты, two-pointer, sliding window, LRU. Можно подготовиться к этому минимуму за выходные.

---

## Big O notation

Описывает, как растёт время/память при росте N — **верхняя граница** (worst case).

| Класс | Имя | Пример |
|-------|-----|--------|
| O(1) | Constant | HashMap get |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Linear scan, sum |
| O(n log n) | Linearithmic | MergeSort, QuickSort avg |
| O(n²) | Quadratic | Nested loops, bubble sort |
| O(2^n) | Exponential | Naive Fibonacci |
| O(n!) | Factorial | Permutations |

**Правила**:
- Откидываем константы: `O(2n) = O(n)`.
- Берём самый быстрорастущий член: `O(n² + n) = O(n²)`.

**Best / Average / Worst**:
- QuickSort: O(n log n) avg, **O(n²)** worst.
- HashMap: O(1) avg, O(n) или O(log n) worst при коллизиях.

---

## Сложности коллекций Java

| | Add end | Add start | Get | Search | Remove |
|---|---------|-----------|-----|--------|--------|
| ArrayList | O(1)* | O(n) | O(1) | O(n) | O(n) |
| LinkedList | O(1) | O(1) | O(n) | O(n) | O(n) |
| HashSet | O(1)* | — | — | O(1)* | O(1)* |
| TreeSet | O(log n) | — | — | O(log n) | O(log n) |
| HashMap | — | — | O(1)* | O(1)* | O(1)* |
| TreeMap | — | — | O(log n) | O(log n) | O(log n) |
| ArrayDeque | O(1)* | O(1) | O(1) | O(n) | O(n) |
| PriorityQueue | O(log n) | — | O(1) peek | O(n) | O(log n) poll |

`*` — амортизированно.

---

## Бинарный поиск

В **отсортированном** массиве, O(log n):

```java
int binarySearch(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;   // не lo+hi/2 — overflow на больших!
        if (a[mid] == target) return mid;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

Готовое: `Arrays.binarySearch(int[], int)`, `Collections.binarySearch(List, key)`.

---

## Сортировки

| Алгоритм | Best | Avg | Worst | Память | Стабильна |
|----------|------|-----|-------|--------|-----------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | да |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | да |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | нет |
| **QuickSort** | O(n log n) | O(n log n) | O(n²) | O(log n) | нет |
| **MergeSort** | O(n log n) | O(n log n) | O(n log n) | O(n) | да |
| **HeapSort** | O(n log n) | O(n log n) | O(n log n) | O(1) | нет |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(n+k) | да |
| Radix | O(nk) | O(nk) | O(nk) | O(n+k) | да |
| **TimSort** | O(n) | O(n log n) | O(n log n) | O(n) | да |

### QuickSort
Выбрать pivot, разделить на < pivot и > pivot, рекурсивно. **Хуже при отсортированном входе и плохом выборе pivot**.

### MergeSort
Разделить пополам, отсортировать рекурсивно, **merge** двух отсортированных. Гарантирует O(n log n), но требует O(n) памяти.

### HeapSort
Через бинарную кучу. Гарантия O(n log n), in-place, но cache-unfriendly.

### TimSort
Стабильная гибридная (Insertion + Merge). Использует предсортированные run-ы. **Используется в Java для объектов** (`Arrays.sort(Object[])`, `Collections.sort`).

### Java по умолчанию

- `Arrays.sort(int[])`, `Arrays.sort(long[])` — **Dual-Pivot Quicksort**. Быстрее для примитивов.
- `Arrays.sort(Object[])`, `List.sort` — **TimSort** (стабильная).
- `Arrays.parallelSort` — параллельная MergeSort на ForkJoin.

### Стабильная сортировка

Сохраняет относительный порядок равных элементов. Важно при сортировке по нескольким ключам:
```
Сначала: by name
Потом stable: by age
→ внутри возраста — по name.
```

---

## Деревья

### Терминология

- **Root** — корень.
- **Leaf** — лист (без детей).
- **Height** — глубина самого глубокого листа.
- **Balanced** — высота O(log n).

### Binary Tree
Каждый узел ≤ 2 детей.

### BST (Binary Search Tree)
`left < node < right`. Поиск/вставка/удаление O(h):
- Сбалансированное → O(log n).
- Перекошенное → O(n).

### AVL Tree
Самобалансирующееся BST. Различие высот left/right ≤ 1. Балансируется через rotations.

### Red-Black Tree
Тоже самобалансирующееся. Менее строгое (высота может различаться в 2 раза). На практике быстрее AVL для частых вставок/удалений.

Используется в `TreeMap`, `TreeSet`, и в `HashMap` для bucket-ов с > 8 элементов.

### B-Tree
Деревья с большим **branching factor**. Каждый узел содержит много ключей. Используется в **БД** (PostgreSQL, MySQL) и файловых системах. Минимизирует количество чтений с диска.

### Heap (куча)

**Min-heap**: parent ≤ children. **Max-heap**: parent ≥ children.

В Java: `PriorityQueue` — min-heap.

Операции:
- `peek` — O(1) (корень).
- `poll/insert` — O(log n).
- `heapify` массива — O(n).

### Обход дерева

**In-order** (LNR) — для BST даёт отсортированный порядок.
**Pre-order** (NLR) — корень, затем поддеревья (для копирования дерева).
**Post-order** (LRN) — поддеревья, затем корень (для удаления).
**Level-order (BFS)** — уровень за уровнем (через queue).

```java
void inOrder(Node n) {
    if (n == null) return;
    inOrder(n.left);
    visit(n);
    inOrder(n.right);
}
```

---

## Графы

### Представление

- **Adjacency matrix** — N×N matrix. O(V²) память. Хорошо для плотных графов.
- **Adjacency list** — `Map<Node, List<Node>>`. O(V+E) память. Хорошо для разреженных.

### BFS (Breadth-First Search)

Через очередь. Находит **кратчайший путь** (в нерасреденных рёбрах).

```java
void bfs(Node start) {
    Queue<Node> q = new ArrayDeque<>();
    Set<Node> visited = new HashSet<>();
    q.add(start); visited.add(start);
    while (!q.isEmpty()) {
        Node n = q.poll();
        for (Node next : n.neighbors) {
            if (visited.add(next)) q.add(next);
        }
    }
}
```

### DFS (Depth-First Search)

Рекурсивно или через стек. Для **обхода всего**, поиска циклов, топологической сортировки.

```java
void dfs(Node n, Set<Node> visited) {
    if (!visited.add(n)) return;
    for (Node next : n.neighbors) dfs(next, visited);
}
```

### Алгоритмы

- **Dijkstra** — кратчайший путь в графе с положительными весами. O((V+E) log V) с heap.
- **Bellman-Ford** — допускает отрицательные веса. O(VE).
- **Floyd-Warshall** — все пары вершин. O(V³).
- **Topological sort** — для DAG. Через DFS.
- **Union-Find (DSU)** — для cycles, connectivity. Почти O(1) operations.

---

## Рекурсия

Функция вызывает себя. Каждый вызов — frame в stack.

**Недостатки**:
- Stack overflow при глубокой рекурсии.
- Часто медленнее итеративного из-за overhead вызовов.

Java **не оптимизирует** tail call (в отличие от Scala). Tail-рекурсивные функции в Java лучше писать как loop.

```java
// Рекурсивно (риск StackOverflow для большой n):
int factorial(int n) { return n <= 1 ? 1 : n * factorial(n - 1); }

// Итеративно:
int factorial(int n) {
    int r = 1;
    for (int i = 2; i <= n; i++) r *= i;
    return r;
}
```

---

## Динамическое программирование (DP)

Решение задачи через **подзадачи** + кэширование результатов (memoization) или построение снизу вверх (bottom-up).

**Признаки задачи DP**:
- Оптимальная подструктура (optimum состоит из optimum подзадач).
- Перекрывающиеся подзадачи (одни и те же считаются много раз).

Пример — Фибоначчи:
```java
// Naive O(2^n):
int fib(int n) { return n <= 1 ? n : fib(n-1) + fib(n-2); }

// Memoized O(n):
Map<Integer, Integer> memo = new HashMap<>();
int fib(int n) {
    if (n <= 1) return n;
    return memo.computeIfAbsent(n, k -> fib(k-1) + fib(k-2));
}

// Bottom-up O(n), O(1) memory:
int fib(int n) {
    if (n <= 1) return n;
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) { int t = a + b; a = b; b = t; }
    return b;
}
```

Классические DP задачи: knapsack, LCS (longest common subsequence), edit distance, coin change.

---

## Популярные техники / задачи

### Two pointers

```java
// Two sum в отсортированном массиве:
int lo = 0, hi = a.length - 1;
while (lo < hi) {
    int s = a[lo] + a[hi];
    if (s == target) return new int[]{lo, hi};
    if (s < target) lo++; else hi--;
}
```

### Sliding window

```java
// Максимальная сумма подмассива длины k:
int sum = 0;
for (int i = 0; i < k; i++) sum += a[i];
int max = sum;
for (int i = k; i < a.length; i++) {
    sum += a[i] - a[i - k];   // окно сдвинулось
    max = Math.max(max, sum);
}
```

### Hash для O(n) поиска

```java
// Two sum (неотсортированный):
Map<Integer, Integer> seen = new HashMap<>();
for (int i = 0; i < a.length; i++) {
    Integer j = seen.get(target - a[i]);
    if (j != null) return new int[]{j, i};
    seen.put(a[i], i);
}
```

### Дубликаты

```java
boolean hasDup(int[] a) {
    Set<Integer> seen = new HashSet<>();
    for (int x : a) if (!seen.add(x)) return true;
    return false;
}
```

### Пересечение массивов

```java
int[] intersect(int[] a, int[] b) {
    Set<Integer> set = new HashSet<>();
    for (int x : a) set.add(x);
    return Arrays.stream(b).filter(set::contains).toArray();
}
```

### Палиндром

```java
boolean isPalindrome(String s) {
    int lo = 0, hi = s.length() - 1;
    while (lo < hi) if (s.charAt(lo++) != s.charAt(hi--)) return false;
    return true;
}
```

### Анаграмма

```java
boolean isAnagram(String a, String b) {
    if (a.length() != b.length()) return false;
    int[] cnt = new int[26];
    for (int i = 0; i < a.length(); i++) {
        cnt[a.charAt(i) - 'a']++;
        cnt[b.charAt(i) - 'a']--;
    }
    for (int c : cnt) if (c != 0) return false;
    return true;
}
```

### FizzBuzz

```java
for (int i = 1; i <= 100; i++) {
    String s = "";
    if (i % 3 == 0) s += "Fizz";
    if (i % 5 == 0) s += "Buzz";
    System.out.println(s.isEmpty() ? i : s);
}
```

### LRU Cache

```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    public LRUCache(int capacity) {
        super(capacity, 0.75f, true);   // accessOrder = true
        this.capacity = capacity;
    }
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

`accessOrder = true` — LinkedHashMap переставляет элемент в конец на каждый `get`.

---

## Хэш-таблица — детали

См. файл [03](03-hashmap-equals-hashcode.md).

**Сложность**:
- Avg: O(1).
- Worst: O(n) (до Java 8) или O(log n) (Java 8+ через treeify).

---

## Разбор вопросов

### 673-674. Big O, сложности коллекций
См. выше.

### 675. Сравнение классов
См. таблицу.

### 676. Бинарный поиск
См. выше.

### 677-680. Сортировки, разница QuickSort и MergeSort, default в Java
См. выше.

### 681-682. Деревья, обход
См. выше.

### 683-684. Графы, BFS vs DFS
См. выше.

### 685. Рекурсия и недостатки
См. выше.

### 686. DP
См. выше.

### 687-688. Дубликаты, пересечение
См. выше.

### 689. Хэш-таблица
См. выше.

### 690. LRU
См. выше.

### 691. Two-pointer, sliding window
См. выше.

### 692. Типовые задачи
См. выше.

---

## Подводные камни

### 1. Overflow в `(lo + hi) / 2`

При больших lo+hi → int overflow. Используйте `lo + (hi - lo) / 2`.

### 2. `==` vs `equals` для Integer в задачах

```java
Integer a = 128, b = 128;
a == b;   // false! (вне кэша -128..127)
a.equals(b);   // true
```

В задачах с autoboxing — `equals`.

### 3. ArrayList vs Array

```java
int[] a = ...;     // примитивы, быстро
ArrayList<Integer> l = ...;   // boxing
```

Для performance задач — массивы быстрее.

### 4. PriorityQueue для max-heap

`PriorityQueue` — **min-heap** по default. Для max:
```java
PriorityQueue<Integer> max = new PriorityQueue<>(Comparator.reverseOrder());
```

### 5. `Stack` vs `ArrayDeque`

`Stack` — legacy, synchronized. **Используйте `ArrayDeque`**:
```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.pop();
```

### 6. Modifying list во время for-each

```java
for (Integer x : list) {
    if (x < 0) list.remove(x);   // ConcurrentModificationException
}
```

Используйте Iterator.remove() или removeIf.

### 7. String.split в перформанс-критичных

Использует regex. `StringTokenizer` или ручной split быстрее.

### 8. `Math.abs(Integer.MIN_VALUE)` = Integer.MIN_VALUE

Из-за overflow `Math.abs(-2147483648)` возвращает то же отрицательное число. В алгоритмах с расстояниями — учитывайте.

### 9. `BigInteger` / `BigDecimal` дороги

Используйте только если нужна точность. Для денег — `BigDecimal`, не `double`.

### 10. `HashMap` capacity

При известном размере — `new HashMap<>(expectedSize / 0.75 + 1)` чтобы избежать resize-ов.

### 11. Stream vs цикл по перформансу

Stream **обычно медленнее** обычного цикла из-за boxing и аллокаций. Для cold path — ок. Для hot path — цикл.

### 12. Память деревьев

Каждый узел `TreeNode` в Java ≈ 48 байт (заголовок + 4 поля). HashMap node ≈ 48 байт. Это важно для in-memory cache.

---

## Что рассказать на собеседовании — заготовка

> «Big O — верхняя граница роста времени/памяти, отбрасываю константы и оставляю самый быстрорастущий член. Знаю сложности коллекций: ArrayList — get O(1), add конец O(1) амортизированно, в начало O(n); LinkedList — обратное; HashMap get/put O(1) avg, O(log n) worst с Java 8 (treeify в bucket с > 8 элементов); TreeMap O(log n) — red-black tree. Бинарный поиск работает на отсортированном, O(log n) — важно не переполнить mid через lo+hi/2, использую lo + (hi-lo)/2. Сортировки: Java на примитивах — Dual-Pivot Quicksort (не стабильный), на объектах — TimSort (стабильная, гибрид Merge + Insertion). QuickSort O(n log n) avg, но O(n²) worst при плохом pivot; MergeSort гарантия O(n log n), требует O(n) памяти. BFS через очередь — кратчайший путь в невзвешенном; DFS рекурсивно или стек — обход, циклы, топологическая сортировка. Графы: adjacency matrix для плотных, adjacency list для разреженных. Динамическое программирование — подзадачи + memoization, признаки: оптимальная подструктура и перекрытие. Типовые техники: two pointers для отсортированного массива, sliding window для подотрезков, HashMap для O(n) поиска. LRU Cache на LinkedHashMap с accessOrder=true. PriorityQueue в Java — min-heap, для max — Comparator.reverseOrder(). Из ловушек — Integer == для значений вне -128..127 false, Stack legacy synchronized — беру ArrayDeque, BigDecimal для денег, не double.»

---

## Чек-лист

- [ ] Объяснить Big O и привести 5 классов
- [ ] Знать сложности ArrayList, LinkedList, HashMap, TreeMap
- [ ] Помнить, что HashMap worst O(log n) с Java 8 (treeify)
- [ ] Написать бинарный поиск без overflow
- [ ] Знать, какая сортировка используется в Java по default
- [ ] Различать стабильную и нестабильную сортировку
- [ ] Помнить QuickSort O(n²) worst case
- [ ] Различать BFS и DFS, знать их применение
- [ ] Знать про BST, AVL, Red-Black, B-tree
- [ ] Понимать heap и PriorityQueue
- [ ] Объяснить DP с примером (Фибоначчи / coin change)
- [ ] Знать two-pointer и sliding window
- [ ] Помнить LRU на LinkedHashMap
- [ ] Знать про антипаттерны Stack и default PriorityQueue
- [ ] Помнить про Integer == и boxing-ловушки
