# 30. Git и процессы разработки

> Git и процессы разработки — то, что middle делает каждый день. Знать команды — мало; ждут понимания merge vs rebase, какие ветки в Git flow, что такое code review, CI/CD pipeline, conventional commits. Хороший знак — рассказать про feature flag и blue-green.

---

## Базовые команды Git

### Daily commands

```sh
# Состояние
git status
git log --oneline --graph --decorate --all
git diff                          # unstaged
git diff --staged                 # staged
git diff main..feature            # между ветками

# Изменения
git add file.txt
git add -p                        # интерактивный (по hunk)
git commit -m "feat: add X"
git commit --amend                # изменить последний (если не запушил!)

# Ветки
git branch                        # список
git switch feature                # сменить
git switch -c feature             # создать и сменить (новое)
git checkout -b feature           # старое
git branch -d feature             # удалить
git branch -D feature             # принудительно

# Обновление с remote
git fetch                         # скачать, не мерджить
git pull                          # = fetch + merge (или rebase, если настроено)
git pull --rebase                 # = fetch + rebase

# Отправка
git push
git push -u origin feature        # первый push с tracking
git push --force-with-lease       # безопаснее force (если remote изменился — fail)
git push --force                  # опасно

# Восстановление
git restore file.txt              # отменить unstaged изменения
git restore --staged file.txt     # unstage
git revert <commit>               # новый коммит, отменяющий старый
git reset --soft HEAD~1           # откатить коммит, изменения staged
git reset --mixed HEAD~1          # откатить коммит, изменения unstaged (default)
git reset --hard HEAD~1           # ОПАСНО: откатить + удалить изменения
```

### Полезные

```sh
git stash                         # сохранить unstaged + staged
git stash pop                     # вернуть и удалить
git stash list

git cherry-pick <commit>          # применить конкретный коммит

git blame file.txt                # кто что изменил
git log --follow file.txt         # история файла включая переименования

git reflog                        # история переходов HEAD (даже после reset!)
```

---

## Merge vs Rebase

### Merge

Объединение веток с **сохранением истории**:
```
A---B---C---F---H (main)
        \     /
         D---E (feature)
```

После `git merge feature` в main создаётся **merge commit** H с двумя parent-ами.

Плюсы:
- Сохраняет всю историю.
- Безопасно (не переписывает).
- Easy to revert.

Минусы:
- "Spaghetti" график в логе.

### Rebase

Перемещение коммитов на новое место:
```
До:                          После rebase feature на main:
A---B---C---F (main)         A---B---C---F (main)
        \                              \
         D---E (feature)                D'---E' (feature)
```

`git switch feature && git rebase main` — переписывает D, E как новые коммиты D', E' поверх F.

Плюсы:
- Линейная история.
- Чище логи.

Минусы:
- **Переписывает историю** — нельзя rebase то, что уже запушено и используется другими.
- Может вызвать конфликты, которые надо решать на каждом перенесённом коммите.

### Когда что

- **Merge** для интеграции feature в main (через PR + squash или merge commit).
- **Rebase** для актуализации своей ветки относительно main.
- **Squash + merge** — частый компромисс: все коммиты feature → один в main.

> **Золотое правило rebase**: не rebase то, что уже видят другие. Если ветка shared — merge.

---

## Squash commit

Объединение нескольких коммитов в один. На PR-merge:
```
feat: WIP
fix typo
fix typo 2
review fixes
→ squash → feat: add user registration
```

В Git:
```sh
git rebase -i HEAD~5   # interactive rebase
# заменяете "pick" на "squash" или "s" — кроме первого
```

Squash на merge даёт **один чистый коммит** в main. История ветки feature локально остаётся для контекста.

---

## Git Flow

Классическая стратегия (2010, Vincent Driessen):

```
        ┌── hotfix/0.1.1 ──┐
        │                  │
main ───●──────────────────●─── release/1.0 ───●─── (tag v1.0)
                                                │
develop ───●───●───●───●───────────────────────●
            \   \   \                          /
             feature feature feature──────────/
```

Ветки:
- **main** — production-ready.
- **develop** — интеграция фич.
- **feature/X** — новая фича, от develop.
- **release/X** — подготовка релиза, от develop.
- **hotfix/X** — срочный фикс продакшна, от main.

**Плюсы**: чёткий процесс для продуктов с явными релизами.
**Минусы**: сложно. Не подходит для continuous deployment.

---

## GitHub Flow

Простая, для частых деплоев:

```
main ───●───●───●───●───●───●───●
         \   \   \   \
          feature feature
```

Ветки:
- **main** — всегда деплоябельная.
- **feature/X** — от main, через PR обратно в main, после CI/CD сразу деплой.

**Идея**: feature маленькая, живёт недолго, мерджится быстро.

**Современный стандарт** для большинства SaaS-проектов.

### Trunk-Based Development

Ещё более радикально: все пушат в main. Фичи скрыты за **feature flag**. Не более 24-48 часов от ветки до main.

---

## Pull Request / Merge Request

Запрос на влитие feature в main. Это **место code review**.

В PR:
- **Краткое описание**: что и зачем.
- **Скриншоты** для UI.
- **Test plan**: как тестировать.
- **Связанный тикет** (Jira-XX).
- **Маленький размер** (< 400 строк изменений идеально).

**Hard rules**:
- CI должен пройти.
- Минимум 1-2 approve от ревьюера.
- Все комментарии обсуждены/исправлены.

---

## Code review

### На что смотреть

1. **Корректность** — решает ли задачу, нет ли багов.
2. **Тесты** — есть ли, покрывают ли edge cases.
3. **Читабельность** — поймёт ли коллега через год.
4. **Архитектура** — не нарушает ли принципы проекта.
5. **Производительность** — нет ли N+1, лишних аллокаций.
6. **Безопасность** — SQL injection, XSS, утечки токенов.
7. **Контракты API** — backward compatibility.

### Как ревьюить

- **Конкретно**: "this loop iterates N times → O(N²)" а не "плохо".
- **Не атаковать автора**: "the code does X" а не "you did X".
- **Различать must-fix и nit**: "[nit]" / "[blocking]".
- **Альтернативы** — не только "плохо", но "лучше так".
- Малые PR ревьюить быстро (< 1 рабочий день).

### Как принимать ревью

- Не защищаться.
- Объяснить, если ревьюер не понял контекст.
- Соглашаться на обоснованное.

---

## Merge conflict

Когда Git не может автоматически объединить:

```
<<<<<<< HEAD
your changes
=======
their changes
>>>>>>> branch-name
```

Решение:
1. Открыть файл, выбрать/совместить нужное.
2. Удалить маркеры.
3. `git add` файл.
4. `git commit` (если merge) или `git rebase --continue` (если rebase).

`git rebase --abort` / `git merge --abort` — отказаться.

---

## Cherry-pick

Применить конкретный коммит на текущей ветке:
```sh
git cherry-pick abc123
```

Когда:
- Hotfix в main, нужно затащить и в release.
- Полезный коммит из чужой ветки.

Не злоупотреблять — создаёт **дублирующие** коммиты с разными хэшами.

---

## Stash

Временно отложить незакоммиченные изменения:
```sh
git stash                          # сохранить
git stash save "WIP refactor"      # с сообщением
git stash list
git stash pop                      # вернуть последний
git stash apply stash@{0}          # вернуть конкретный, не удалять
git stash drop stash@{0}
git stash branch new-branch        # создать ветку из stash
```

Используется когда: "надо переключиться на главную, посмотреть тикет".

---

## Conventional Commits

Стандарт сообщений:
```
<type>(<scope>): <subject>

<body>

<footer>
```

Типы:
- `feat:` — новая фича.
- `fix:` — баг.
- `docs:` — документация.
- `style:` — форматирование, без логики.
- `refactor:` — без изменения поведения.
- `perf:` — производительность.
- `test:` — тесты.
- `chore:` — служебное (зависимости, конфиги).
- `ci:` — CI/CD.
- `revert:` — отмена.

Примеры:
```
feat(auth): add OAuth2 login

fix(payment): handle null amount

refactor: extract OrderValidator
```

Польза:
- Автогенерация CHANGELOG.
- Semantic versioning (`feat:` = minor, `fix:` = patch, `BREAKING CHANGE:` = major).
- Понятная история.

---

## Clean Code (Robert Martin)

### Принципы

- **DRY** (Don't Repeat Yourself) — не дублируйте знания. Но не путайте с "не дублируйте код" — иногда два места похожи случайно.
- **KISS** (Keep It Simple, Stupid) — простота важнее "ума".
- **YAGNI** (You Aren't Gonna Need It) — не пишите код "на будущее".
- **Boy Scout Rule** — оставляйте код чище, чем нашли.

### Хорошие имена

```java
int d;              // bad
int days;           // better
int daysElapsed;    // best
```

- Существительные для классов/переменных, глаголы для методов.
- Не использовать сокращения без необходимости.
- Длинное имя лучше непонятного.

### Маленькие функции

- Один уровень абстракции.
- Делает одну вещь.
- Идеально 5-15 строк.

### Code smells

- **Long method** — >50 строк, разделить.
- **Long parameter list** — >4 параметров, объединить в объект.
- **Duplicate code** — рефакторинг.
- **Large class** — God object.
- **Feature envy** — метод A использует данные B больше своих → перенести в B.
- **Magic numbers / strings** — константы.
- **Dead code** — удалить.
- **Comments explaining bad code** — переименовать вместо комментариев.

---

## Technical Debt

**Технический долг** — накопленные компромиссы в коде/архитектуре, которые замедляют будущую разработку.

Виды:
- **Intentional** — сознательно "сделать быстро, починим потом".
- **Unintentional** — узнали лучшую практику позже.
- **Rotting** — со временем код устаревает.

Управление:
- Регулярно выделять время на рефакторинг.
- TODO / FIXME с описанием и тикетом.
- Не путать "не идеально" с "технический долг" — долг подразумевает реальную проблему.

---

## CI / CD

### CI (Continuous Integration)

Каждое изменение → автоматический build + test. Раннее обнаружение проблем.

### CD (Continuous Delivery / Deployment)

- **Delivery** — деплой готов в один клик, но запуск ручной.
- **Deployment** — каждый успешный билд автоматически в prod.

### Pipeline этапы

```
commit → build → test → lint → security scan → docker build → deploy staging → integration tests → deploy prod
```

- **Build** — компиляция.
- **Unit tests** — быстрые.
- **Lint** — `checkstyle`, `spotbugs`, `pmd`.
- **Security** — `OWASP Dependency-Check`, `Snyk`, `Trivy` (Docker images).
- **Integration tests** — с TestContainers.
- **Build artifact** — Docker image, jar в Nexus.
- **Deploy staging** — автоматически.
- **E2E tests** — на staging.
- **Deploy prod** — manual или автоматически.

### Инструменты

- **Jenkins** — legacy, мощный, on-premise.
- **GitLab CI** — встроено в GitLab.
- **GitHub Actions** — встроено в GitHub. Современно.
- **CircleCI, TravisCI** — облако.
- **TeamCity** (JetBrains).
- **ArgoCD** — GitOps для Kubernetes.

### GitHub Actions пример

```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: 21, distribution: temurin, cache: maven }
      - run: ./mvnw verify
      - uses: codecov/codecov-action@v4
```

---

## Feature Flag

Включение/выключение функционала **без деплоя**. Управление через config / DB / специальный сервис (LaunchDarkly, Unleash, Flipt).

```java
if (featureFlag.isEnabled("new-checkout", user)) {
    newCheckout();
} else {
    oldCheckout();
}
```

Применения:
- **Trunk-based** — фича в main, скрыта за флагом, включается когда готова.
- **Canary** — включить флаг для 5% пользователей, мониторить.
- **A/B testing**.
- **Kill switch** — мгновенно отключить багующую фичу.

Цена: больше веток в коде, надо чистить старые флаги.

---

## Deployment strategies

### Blue-Green

Две одинаковые среды: **blue** (текущая prod) и **green** (новая версия). Деплой в green, тесты, **переключение** маршрутизатора. Старая — rollback в один клик.

Плюсы: zero-downtime, instant rollback.
Минусы: двойные ресурсы.

### Canary

Новая версия запускается на **малой части** трафика (5%). Если метрики ок — постепенно увеличивают до 100%.

Плюсы: ограничение blast-радиуса.
Минусы: сложно мониторить, нужна метрика "хорошо" / "плохо".

### Rolling

K8s default. Постепенно заменяет старые pod-ы новыми.

---

## Разбор вопросов

### 713. Daily команды
См. выше.

### 714-715. Merge vs rebase
См. выше.

### 716. Squash
См. выше.

### 717. Git Flow ветки
См. выше.

### 718. GitHub Flow vs Git Flow
См. выше.

### 719-720. PR, code review
См. выше.

### 721. Merge conflict
См. выше.

### 722. Cherry-pick
См. выше.

### 723. Stash
См. выше.

### 724-726. Clean Code, code smells, технический долг
См. выше.

### 727-729. CI/CD, этапы, инструменты
См. выше.

### 730. Feature flag
См. выше.

### 731. Blue-green, canary
См. выше.

### 732. Conventional commits
См. выше.

---

## Подводные камни

### 1. `git push --force` в shared ветку

Перетирает чужую работу. **Используйте `--force-with-lease`** — fail если remote изменился с момента pull.

### 2. `git reset --hard` без сохранения

Удалит unstaged. Всегда `git stash` или `git diff > backup.patch` сначала.

### 3. Rebase на shared ветке

Переписывает историю. Если кто-то pulled старую ветку — конфликты при следующем pull.

### 4. `pull` без понимания

`git pull` = fetch + merge (или rebase в зависимости от config). Без понимания — наделает мерж-коммитов в feature. Привычка `git fetch && git rebase origin/main` (для feature) предпочтительнее.

### 5. Большие PR

Ревью на 1000 строк → "LGTM" без чтения. Маленькие PR (< 400 строк) — лучше для качества.

### 6. Commit в main напрямую

В большинстве настроенных репозиториев main защищён. Если можно — лучше всё равно через PR.

### 7. Конфликты при rebase

При rebase 10 коммитов конфликты могут быть на каждом. Иногда проще merge или `git rerere` (запоминает разрешения).

### 8. `.gitignore` забыт

`*.log`, `.env`, `target/`, `node_modules/`, IDE-файлы (`.idea/`).

### 9. Секреты в git

Запушили `application.yml` с паролем → даже если удалить позже, история сохранится. Решение: **немедленно ротировать секрет** + `git filter-repo` или `BFG` для удаления из истории. Это сложно — лучше не допускать.

### 10. CI без caching

CI без кэша зависимостей — медленный. `cache: maven` в setup-java, `actions/cache` для node_modules.

### 11. CD без rollback

Деплой работает только в одну сторону → паника при баге. Всегда планируйте rollback (blue-green, canary, git revert + redeploy).

### 12. Feature flag без cleanup

Флаги накапливаются: 50 if-ов "if v2 enabled" → unreadable. Регулярная чистка после полного rollout.

---

## Что рассказать на собеседовании — заготовка

> «Daily Git — branch, commit, push/pull, log, diff. Merge сохраняет историю с merge-коммитом, rebase переписывает коммиты на новое место — линейная история, но shared ветки rebase'ить нельзя (правило: не rebase то, что видят другие). Squash merge — один чистый коммит в main, в нём compact-ная история фичи. Git Flow — главный/develop/feature/release/hotfix, для редких релизов. GitHub Flow проще — main всегда деплоябельная, ветки короткие; современный стандарт. Conventional Commits для генерации CHANGELOG и semver. На code review смотрю: корректность, тесты, читабельность, архитектуру, производительность (нет N+1), безопасность. Маленькие PR ревью качественнее. CI/CD: build, test, lint, security scan (Trivy для Docker, Snyk для зависимостей), build artifact, deploy staging, e2e, deploy prod. GitHub Actions для облака, Jenkins для on-premise, ArgoCD для GitOps в K8s. Feature flag отделяет release от deploy — фичу можно мерджить в main скрытой, включать когда готово; trunk-based development, A/B, kill switch. Деплой стратегии: blue-green (zero downtime, мгновенный rollback), canary (постепенный rollout с мониторингом), rolling (default в K8s). Главные грабли: force push в shared, reset --hard без бэкапа, секреты в git (надо ротировать, не просто удалять — история остаётся).»

---

## Чек-лист

- [ ] Знать base команды Git ежедневной работы
- [ ] Объяснить разницу merge и rebase
- [ ] Помнить золотое правило rebase
- [ ] Знать про squash commit и его пользу
- [ ] Различать Git Flow и GitHub Flow
- [ ] Понимать суть PR / code review
- [ ] Уметь разрешать merge conflicts
- [ ] Знать про cherry-pick и stash
- [ ] Помнить про conventional commits
- [ ] Знать про clean code принципы (DRY/KISS/YAGNI)
- [ ] Различать стадии CI/CD pipeline
- [ ] Знать минимум 3 инструмента CI/CD
- [ ] Понимать feature flag и зачем
- [ ] Различать blue-green, canary, rolling
- [ ] Помнить про опасности force push, секретов в git
- [ ] Знать про code smells (long method, feature envy и др.)
