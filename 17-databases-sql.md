# 17. Базы данных / SQL / PostgreSQL

> SQL middle обязан писать. JOIN всех видов, WHERE vs HAVING, оконные функции, EXPLAIN. По PostgreSQL — MVCC и VACUUM. Если в проекте Postgres — ловят, что вы понимаете snapshot isolation и не путаете обновлённые строки с реально удалёнными.

---

## Индексы

### Зачем
Без индекса БД делает **Sequential Scan** — линейное чтение всех строк. С индексом — O(log n) поиск.

### B-tree
Самый частый индекс. **Сбалансированное дерево**, листья содержат отсортированные значения и ссылки на строки.

```
            [50]
           /     \
       [25]       [75]
       / \         / \
    [10] [40]  [60] [90]
```

Поддерживает:
- `= ` (равенство).
- `< `, `<=`, `>`, `>=`, `BETWEEN`.
- `IN (...)`.
- Prefix-search для строк: `LIKE 'abc%'`.
- `ORDER BY` (если порядок совпадает).

**Не поддерживает**:
- `LIKE '%abc'` (без префикса).
- Функции от колонки: `WHERE LOWER(name) = ?` (индекс на `name` бесполезен — нужен **функциональный индекс**).
- Подгрузка отрицания: `WHERE x != ?` обычно не использует индекс.

### Другие виды
- **Hash** — только `=`, не для range. В PostgreSQL появился в production-ready виде с PG10.
- **GIN** (Generalized Inverted Index) — для полнотекстового поиска, JSONB, массивов.
- **GiST** — геометрия, полнотекст, range types.
- **BRIN** — для огромных таблиц с упорядоченными данными (timestamps).

### Составной индекс
Индекс на нескольких колонках:
```sql
CREATE INDEX idx_user_city ON users(country, city);
```

**Правило left-most prefix**: индекс используется, если в условии указаны **первые N колонок** в порядке:
- ✓ `WHERE country = ?`
- ✓ `WHERE country = ? AND city = ?`
- ✗ `WHERE city = ?` (без country — индекс не поможет)

### Покрывающий индекс (covering index)
Содержит **все нужные колонки** в индексе → запрос не идёт в таблицу (Index Only Scan):
```sql
CREATE INDEX idx_user_lookup ON users(email) INCLUDE (name, age);   -- PostgreSQL 11+
```

### Когда стоит создавать индекс
- На колонке часто `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`.
- Селективность высокая (много уникальных значений).

### Когда НЕ стоит
- Маленькие таблицы (< 10K строк) — seq scan быстрее.
- Колонка изменяется очень часто (индекс надо обновлять).
- Низкая селективность (например, boolean — только 2 значения, индекс почти бесполезен).

### Недостатки индексов
- **Замедляют INSERT/UPDATE/DELETE** — индекс надо поддерживать.
- **Занимают место** на диске.
- **На write-heavy таблицах** избыток индексов ощутимо снижает throughput.

### Кардинальность
Количество **уникальных значений** в колонке. Высокая кардинальность → индекс полезнее.

```sql
SELECT COUNT(DISTINCT email), COUNT(*) FROM users;
```

---

## JOIN

### Типы

```
       T1     T2
       ┌─┐   ┌─┐
       │A│   │D│
       │B│   │A│
       │C│   │B│
       └─┘   └─┘
```

| Тип | Результат |
|-----|-----------|
| **INNER JOIN** | Только matching: {A, B} |
| **LEFT [OUTER] JOIN** | Все из T1 + matching: {A, B, C (без T2)} |
| **RIGHT [OUTER] JOIN** | Все из T2 + matching: {A, B, D (без T1)} |
| **FULL [OUTER] JOIN** | Все из обоих: {A, B, C, D} |
| **CROSS JOIN** | Декартово произведение: T1.size × T2.size |

### JOIN vs подзапрос

```sql
-- JOIN
SELECT u.name FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.status = 'PAID';

-- Подзапрос
SELECT name FROM users
WHERE id IN (SELECT user_id FROM orders WHERE status = 'PAID');
```

В Postgres / MySQL современный планировщик **обычно выдаёт одинаковый план**. Иногда подзапрос с `EXISTS` оптимальнее, чем `JOIN + DISTINCT`.

### Коррелированный подзапрос

Подзапрос, который **зависит от внешнего запроса**:
```sql
SELECT name FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id AND o.status = 'PAID');
```

Часто эффективен. Альтернатива — JOIN + DISTINCT, что бывает дороже.

---

## WHERE vs HAVING vs GROUP BY

```sql
SELECT country, COUNT(*) AS cnt
FROM users
WHERE age > 18         -- фильтрует СТРОКИ до группировки
GROUP BY country
HAVING COUNT(*) > 100  -- фильтрует ГРУППЫ после агрегации
ORDER BY cnt DESC;
```

- **WHERE** — на отдельные строки, до агрегации.
- **HAVING** — на группы, после агрегации, может использовать агрегатные функции.

Порядок выполнения SQL (логический):
1. **FROM** (JOIN-ы)
2. **WHERE**
3. **GROUP BY**
4. **HAVING**
5. **SELECT**
6. **DISTINCT**
7. **ORDER BY**
8. **LIMIT/OFFSET**

Поэтому **алиасы из SELECT не видны в WHERE** (SELECT ещё не выполнился):
```sql
SELECT name AS n FROM users WHERE n = 'x';   -- ❌
SELECT name AS n FROM users WHERE name = 'x';   -- ✓
SELECT name AS n FROM users ORDER BY n;   -- ✓ (ORDER BY после SELECT)
```

---

## Оконные функции (Window Functions)

Считают по **окну** (набору строк), но **не сворачивают** результат — каждая строка остаётся.

```sql
SELECT name, salary, dept,
       ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn,
       RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS dr,
       AVG(salary) OVER (PARTITION BY dept) AS avg_dept_salary,
       LAG(salary, 1) OVER (PARTITION BY dept ORDER BY hired) AS prev_salary
FROM employees;
```

### ROW_NUMBER / RANK / DENSE_RANK

Различаются при равенстве:
```
salary:  5000  5000  3000  3000  3000
ROW_NUMBER: 1    2    3    4    5
RANK:       1    1    3    3    3   ← пропускает 2, 4, 5
DENSE_RANK: 1    1    2    2    2   ← не пропускает
```

### Типичные задачи
- **Топ-N в категории**: `WHERE rn <= 3` для топ-3 в каждом dept.
- **Кумулятивная сумма**:
  ```sql
  SUM(amount) OVER (ORDER BY date ROWS UNBOUNDED PRECEDING)
  ```
- **Скользящее среднее**:
  ```sql
  AVG(price) OVER (ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
  ```

---

## PostgreSQL — MVCC, VACUUM, ANALYZE

### MVCC (Multi-Version Concurrency Control)

В PostgreSQL **каждая строка** имеет:
- `xmin` — id транзакции, создавшей строку.
- `xmax` — id транзакции, удалившей/обновившей строку.

Когда `UPDATE`:
- Старая строка не удаляется — её `xmax` ставится текущей транзакцией.
- Создаётся **новая** строка с актуальными данными и `xmin = текущая`.
- Транзакции с старыми snapshot-ами видят старую версию.

Когда `DELETE`:
- Просто ставится `xmax` — строка не уходит сразу.

**Следствия**:
- Читатели не блокируют писателей и наоборот.
- Таблица **раздувается** — занимает место под старыми (dead tuples) версиями.
- Нужна периодическая очистка — VACUUM.

### VACUUM

- **VACUUM** — помечает dead tuples как свободное место (но не возвращает место ОС).
- **VACUUM FULL** — реально пересобирает таблицу, возвращая место. **Блокирует таблицу полностью**.
- **autovacuum** — фоновый процесс, делает обычный VACUUM по триггерам (10% таблицы изменилось и т.п.).

Без VACUUM:
- Раздувание таблиц и индексов.
- **Transaction ID wraparound** — XID 32-битное, может зациклиться, что приведёт к катастрофе (без VACUUM PG может остановить запросы для самосохранения).

### ANALYZE

Собирает **статистику** о распределении данных в таблицах (гистограммы, NDV). Без актуальной статистики планировщик делает плохие планы.

`autovacuum` обычно делает и VACUUM, и ANALYZE. После массовой загрузки данных полезно вручную `ANALYZE table_name;`.

---

## EXPLAIN

Покажет план запроса:
```sql
EXPLAIN SELECT * FROM users WHERE email = 'a@b.com';
EXPLAIN ANALYZE SELECT ...;   -- реально выполнит и покажет время
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) SELECT ...;
```

Главные операции, которые увидите:
- **Seq Scan** — полный проход таблицы. Плохо на больших таблицах.
- **Index Scan** — обращение к индексу.
- **Index Only Scan** — индекс покрывает все нужные колонки.
- **Bitmap Heap Scan + Bitmap Index Scan** — много row-ов из индекса.
- **Nested Loop / Hash Join / Merge Join** — типы JOIN-ов.
- **Sort**, **Hash**, **Aggregate**.

Ключевые числа:
- **cost** — оценка стоимости (юниты планировщика).
- **rows** — оценка количества строк.
- **actual time** (с ANALYZE) — реальное время.

### Как оптимизировать
1. **Прочесть план** — найти Seq Scan на больших таблицах.
2. **Создать индекс** на нужные колонки.
3. **Переписать JOIN-ы** — иногда подзапрос лучше.
4. **VACUUM ANALYZE** — обновить статистику.
5. **Проверить параметры**: `work_mem`, `shared_buffers`.
6. **Реструктурировать данные**: партиционирование.

---

## Подводные камни

### 1. NULL в условиях

```sql
WHERE name = NULL   -- ❌ всегда false
WHERE name IS NULL  -- ✓
WHERE name != 'a'   -- НЕ включает строки с NULL!
WHERE name != 'a' OR name IS NULL   -- если хотите включить
```

`NULL` в SQL — это unknown. Сравнения с unknown дают unknown (≠ true).

### 2. `COUNT(*)` vs `COUNT(col)` vs `COUNT(DISTINCT col)`

```sql
COUNT(*) -- считает все строки
COUNT(col) -- считает строки, где col NOT NULL
COUNT(DISTINCT col) -- уникальные не-null значения
```

### 3. `LIMIT` без `ORDER BY` — не гарантия порядка

```sql
SELECT * FROM users LIMIT 10;   -- какие 10? любые
SELECT * FROM users ORDER BY id LIMIT 10;   -- первые по id
```

### 4. Пагинация через `OFFSET` — медленная при больших offset

`OFFSET 1000000 LIMIT 10` — БД прочитает миллион строк и отбросит. Лучше **keyset pagination**:
```sql
SELECT * FROM users WHERE id > :last_id ORDER BY id LIMIT 10;
```

### 5. `EXISTS` vs `IN` для NULL

```sql
-- Если подзапрос вернёт NULL, IN может удивить:
WHERE x NOT IN (SELECT y FROM ...)
```
Если хоть один NULL в подзапросе — `NOT IN` всегда false. Используйте `NOT EXISTS`.

### 6. JOIN без ON = CROSS JOIN

```sql
SELECT * FROM a, b;   -- декартово!
SELECT * FROM a JOIN b ON a.id = b.a_id;   -- правильно
```

### 7. Корреляция и индекс

Корреляция данных в таблице с упорядоченностью индекса (`pg_stats.correlation`) влияет на стоимость Index Scan. Низкая корреляция → бенефит индекса меньше → планировщик может выбрать Seq Scan.

### 8. `UPDATE ... WHERE ...` без подходящего индекса = lock table

Без индекса PG может локнуть много строк / сделать full scan под локом. Медленный UPDATE = долгие локи = долгие ожидания других.

### 9. `pg_dump` и тайминги

`pg_dump` использует REPEATABLE READ → его транзакция держится, autovacuum не может почистить таблицы за время дампа → раздувание.

### 10. Долгие транзакции = bloat

Старые транзакции с открытыми snapshot-ами не дают autovacuum чистить → таблицы раздуваются. Не держите транзакции часами.

### 11. `text` vs `varchar(n)` в PostgreSQL

Производительно — **одинаковы**. `varchar(n)` только добавляет проверку длины. Не оптимизация. В PG предпочитайте `text`.

### 12. JSON / JSONB

- `json` — хранится как текст.
- `jsonb` — бинарный формат, поддерживает индексы (GIN), быстрее запросы.

Почти всегда — **jsonb**.

### 13. Транзакции и DDL

В Postgres DDL (`CREATE TABLE`, `ALTER`) внутри транзакции. В MySQL — нет (DDL коммитит).

### 14. `SELECT ... FOR UPDATE` без транзакции

Лок снимается сразу. Должен быть внутри транзакции.

### 15. Hot updates и HOT-индексы

PG может делать "HOT" обновления, не задевая индексы, если изменяются только не-индексированные поля. Это быстрее. Если все колонки в индексах — HOT невозможен.

---

## Что рассказать на собеседовании — заготовка

> «Индексы — B-tree по умолчанию. Помогают на = и range, не работают на LIKE без префикса и на функции от колонки (нужен функциональный индекс). Составной индекс работает по left-most prefix. На write-heavy таблицах избыток индексов — тормоз. JOIN-ы: INNER — только matching, LEFT — все слева плюс matching, FULL — всё. WHERE — до GROUP BY, HAVING — после. Оконные функции типа ROW_NUMBER, RANK, LAG, SUM OVER позволяют считать без сворачивания строк — топ-N в категории, кумулятивная сумма, скользящее среднее. PostgreSQL — MVCC: UPDATE не меняет строку, а создаёт новую с xmin = текущая транзакция, старая помечается xmax. Поэтому таблицы раздуваются — autovacuum чистит dead tuples, ANALYZE обновляет статистику для планировщика. EXPLAIN ANALYZE показывает реальный план: Seq Scan на больших таблицах — флаг, либо нужен индекс, либо переписать запрос. Пагинация через OFFSET плоха при больших offset — лучше keyset pagination через WHERE id > :last_id.»

---

## Чек-лист

- [ ] Объяснить, что такое B-tree и как он ищет
- [ ] Помнить правило left-most prefix для составного индекса
- [ ] Знать, когда не стоит создавать индекс
- [ ] Назвать 4 типа JOIN и нарисовать на пальцах
- [ ] Различать WHERE и HAVING, помнить логический порядок SQL
- [ ] Знать минимум 3 оконные функции и их применение
- [ ] Объяснить MVCC и почему нужен VACUUM
- [ ] Знать разницу VACUUM и VACUUM FULL
- [ ] Уметь читать EXPLAIN ANALYZE
- [ ] Помнить про NULL и IS NULL / IS NOT NULL
- [ ] Знать про keyset pagination
- [ ] Различать jsonb и json в PostgreSQL
- [ ] Уметь оптимизировать медленный запрос (5 шагов)
