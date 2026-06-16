# 25. Сборка проекта (Maven / Gradle)

> Тема обычно поверхностная на собеседованиях, но базу спрашивают: lifecycle Maven, scope зависимостей, что такое транзитивные зависимости и конфликты версий, разница Maven vs Gradle, что такое BOM. Если не знаете — это легко срубаемая база.

---

## Maven

### Что это
Build-инструмент для Java. Декларативный (XML), convention over configuration: стандартная структура проекта, стандартные фазы.

### Структура проекта

```
my-app/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/           # исходники
│   │   ├── resources/      # конфиги, application.yml
│   │   └── webapp/         # для web-приложений (legacy)
│   └── test/
│       ├── java/           # тесты
│       └── resources/      # ресурсы для тестов
└── target/                  # build артефакты
```

### pom.xml — основные секции

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <!-- координаты артефакта -->
    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>      <!-- jar/war/pom/ear -->

    <!-- родитель -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
    </parent>

    <!-- свойства -->
    <properties>
        <java.version>21</java.version>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
    </properties>

    <!-- управление версиями (BOM) -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>2023.0.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- зависимости -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <!-- плагины -->
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### Жизненный цикл (lifecycle)

Maven имеет 3 lifecycle: **default**, **clean**, **site**.

**Default** — основной, состоит из фаз:
1. **validate** — проверка структуры.
2. **compile** — компиляция исходников.
3. **test** — запуск unit-тестов.
4. **package** — упаковка в jar/war.
5. **verify** — integration-тесты, статический анализ.
6. **install** — копирование артефакта в локальный репозиторий (`~/.m2/repository`).
7. **deploy** — загрузка в remote репозиторий.

Запуск фазы выполняет **все предыдущие**:
```sh
mvn package         # validate + compile + test + package
mvn install         # всё до install
mvn -DskipTests package    # пропустить тесты
mvn test -Dtest=OrderServiceTest    # один тест
```

**Clean** — `mvn clean` удаляет `target/`.

### Плагины

Maven сам по себе мало что делает — плагины делают работу. Каждая фаза lifecycle ассоциирована с плагином:
- `compile` → `maven-compiler-plugin`.
- `test` → `maven-surefire-plugin`.
- `package` → `maven-jar-plugin`.

Дополнительные:
- `spring-boot-maven-plugin` — создаёт executable jar.
- `jacoco-maven-plugin` — coverage.
- `maven-failsafe-plugin` — integration тесты.

### Scope зависимостей

| Scope | Compile | Test | Runtime | Передаётся транзитивно |
|-------|---------|------|---------|------------------------|
| **compile** (default) | ✓ | ✓ | ✓ | ✓ |
| **provided** | ✓ | ✓ | ✗ | ✗ |
| **runtime** | ✗ | ✓ | ✓ | ✓ |
| **test** | ✗ | ✓ | ✗ | ✗ |
| **system** | ✓ | ✓ | ✗ | ✗ (legacy, не использовать) |
| **import** | — | — | — | специальный (для BOM в dependencyManagement) |

**provided** — компилирую с ним, но контейнер предоставит в runtime. Пример: `servlet-api` для war (Tomcat даст). Spring Boot Starter Tomcat — embedded — `compile`.

**runtime** — нужен только в runtime, не в compile. Пример: JDBC-драйвер. Код использует JDBC API, а драйвер ищется в classpath.

**test** — JUnit, Mockito.

### Транзитивные зависимости

Если ваш проект зависит от A, A зависит от B → B автоматически приходит к вам.

```
my-app
  └── spring-boot-starter-web
        └── spring-web
              └── spring-core
```

Видеть транзитивные:
```sh
mvn dependency:tree
mvn dependency:tree -Dincludes=org.springframework
```

### Конфликты версий — dependency mediation

Если разные ветки тянут разные версии одной библиотеки:
```
A → log4j 2.18
B → log4j 2.20
```

Maven выбирает **ближайшую в дереве** (по глубине). Если глубина равна — **первая объявленная**.

Это часто причина багов: вам дала старую версию (CVE) или несовместимую.

**Принудительная версия** через `dependencyManagement`:
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-core</artifactId>
            <version>2.22.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**Exclude**:
```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>foo</artifactId>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### dependencyManagement

Не объявляет зависимость, а **фиксирует версию**. Дочерние модули могут добавлять `<dependency>` без `<version>` — возьмётся из management.

Удобно:
- В multi-module проекте — единая версия библиотеки во всех модулях.
- В parent POM — управление "сверху".

### BOM (Bill of Materials)

POM, в котором только `dependencyManagement` — набор согласованных версий.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

После import — все Spring Boot зависимости можно использовать без указания версии — берётся из BOM. Гарантирует совместимость.

Известные BOM-ы: Spring Boot, Spring Cloud, Netty, Jackson.

### Repositories

- **Local** — `~/.m2/repository`. Куда `install` кладёт, откуда читает.
- **Central** — Maven Central, основной.
- **Remote** — корпоративный (Nexus, Artifactory), приватные пакеты.

```xml
<repositories>
    <repository>
        <id>my-corp</id>
        <url>https://nexus.corp.com/repository/maven-public</url>
    </repository>
</repositories>
```

### SNAPSHOT vs Release

- `1.0.0` — релиз, immutable. Maven кэширует навсегда.
- `1.0.0-SNAPSHOT` — версия в разработке, mutable. Maven проверяет, не обновилась ли (по умолчанию раз в день).

В CI обычно: `mvn deploy` SNAPSHOT-ов на каждый коммит в dev-ветке, релиз — отдельным процессом.

### Multi-module проект

```
parent/
├── pom.xml             <!-- packaging=pom, <modules>...</modules> -->
├── module-a/
│   └── pom.xml
└── module-b/
    └── pom.xml         <!-- может зависеть от module-a -->
```

Реализуется через `<parent>` в дочерних и `<modules>` в родителе.

```sh
mvn install                  # билдит всё в правильном порядке
mvn -pl module-a -am install # только module-a и его зависимости
```

---

## Gradle

### Что это

Build-инструмент с DSL на Groovy или Kotlin (Kotlin DSL современнее). Гибче Maven, более мощный, но синтаксис не унифицирован.

### Структура

```
my-app/
├── build.gradle.kts    # или build.gradle для Groovy DSL
├── settings.gradle.kts
├── gradle/
│   └── wrapper/
├── gradlew             # Gradle Wrapper
├── gradlew.bat
└── src/...
```

### build.gradle.kts (Kotlin DSL)

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.2.0"
    id("io.spring.dependency-management") version "1.1.4"
}

group = "com.example"
version = "1.0.0-SNAPSHOT"

java {
    sourceCompatibility = JavaVersion.VERSION_21
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    runtimeOnly("org.postgresql:postgresql")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.test {
    useJUnitPlatform()
}
```

### Преимущества Gradle

- **Быстрее** — incremental build, build cache.
- **DSL** — программируемая логика прямо в build-файле.
- **Лучше с многомодульными** проектами.
- **Kotlin DSL** даёт type-safety и autocomplete.
- **Composite builds** — несколько проектов вместе.

### Минусы

- Сложнее новичкам.
- Версионная несовместимость иногда (Gradle X vs Plugin Y).
- Меньше "вертикальной" структуры — легко запутаться.

### Tasks

В Maven фазы фиксированы. В Gradle — гибкие task-и.

```kotlin
tasks.register("hello") {
    doLast {
        println("Hello!")
    }
}

tasks.named<Test>("test") {
    useJUnitPlatform()
    maxParallelForks = 4
}
```

Запуск:
```sh
./gradlew hello
./gradlew build
./gradlew test --tests "OrderServiceTest"
```

### Configurations (scope-аналоги)

- **implementation** — compile + runtime. Не пробрасывается потребителям (lib-у не видна транзитивно). Аналог Maven `compile`, но изоляция лучше.
- **api** — compile + runtime + видна потребителям.
- **runtimeOnly** — только runtime.
- **compileOnly** — только compile.
- **testImplementation** — для тестов.

`implementation` vs `api` — важно для библиотек. Используйте `implementation` по default — это даёт лучшую изоляцию и быстрее перекомпиляции.

### Gradle Wrapper

`gradlew` — скрипт, скачивающий нужную версию Gradle при запуске. Гарантирует, что все собирают одинаковой версией.

В git коммитятся `gradlew`, `gradlew.bat`, `gradle/wrapper/`. Команда:
```sh
./gradlew wrapper --gradle-version 8.5
```

### Build cache

`./gradlew --build-cache` — переиспользует артефакты между билдами (даже на разных машинах через remote cache).

---

## Разбор вопросов

### 568. Maven
См. выше.

### 569. Структура
См. выше.

### 570. pom.xml секции
См. выше.

### 571. Lifecycle
См. выше.

### 572. Плагин
См. выше.

### 573. Scope
См. выше.

### 574. provided vs compile
**provided** — в classpath на compile/test, в runtime нет (контейнер даст).
**compile** — везде.

Пример: `servlet-api` для war = provided. Lombok = provided (компилятор использует, в runtime не нужен).

### 575. Транзитивные зависимости
См. выше.

### 576. Конфликты версий
См. выше.

### 577. dependencyManagement
См. выше.

### 578. Repository
См. выше.

### 579. SNAPSHOT
См. выше.

### 580. Multi-module
См. выше.

### 581. Maven vs Gradle

| | Maven | Gradle |
|---|-------|--------|
| Конфигурация | XML | Groovy/Kotlin DSL |
| Гибкость | средняя | высокая |
| Скорость | средняя | быстрее (incremental, cache) |
| Кривая обучения | проще | сложнее |
| Ecosystem | огромный | большой |
| Multi-module | OK | лучше |

Maven для типовых Java/Spring проектов — отлично. Gradle — для крупных и где нужна гибкость (Android — стандарт).

### 582. Преимущества Gradle
См. выше.

### 583. build.gradle секции
См. выше.

### 584. Task

Единица работы в Gradle. Аналог Maven `goal` плагина, но первокласный объект.

### 585. Gradle Wrapper
См. выше.

### 586. Ускорение сборки

**Maven**:
- `-T 4` — параллельные модули.
- `-o` — offline (без скачивания).
- Maven Daemon (mvnd) — экспериментальный.

**Gradle**:
- Build cache (`--build-cache`).
- Configuration cache (`--configuration-cache`).
- Параллельность (`org.gradle.parallel=true`).
- Daemon (включён по умолчанию).
- Incremental builds.

### 587. BOM
См. выше.

---

## Подводные камни

### 1. `mvn clean install` каждый раз

Не нужно `clean` на каждом билде — incremental быстрее. `clean` только когда что-то сломалось.

### 2. Версия Java в pom

```xml
<maven.compiler.source>21</maven.compiler.source>
<maven.compiler.target>21</maven.compiler.target>
```
Или (Spring Boot parent):
```xml
<java.version>21</java.version>
```

Без этого собирается на стандартной (часто 1.5).

### 3. `mvn dependency:tree` — must

При проблеме с библиотекой — первое, что смотрят. Часто видно: "ага, у меня log4j 2.10 пришёл от B, а нужен 2.20".

### 4. Lombok scope

`provided` для Maven, `compileOnly` для Gradle. Lombok нужен компилятору, не в runtime.

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <scope>provided</scope>
</dependency>
```

### 5. Annotation processor

Для MapStruct / Lombok нужен `<annotationProcessorPaths>`:
```xml
<plugin>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

Без этого Lombok / MapStruct не работают в IDE / build.

### 6. Spring Boot Maven plugin repackage

`spring-boot-maven-plugin` создаёт `fat jar` с встроенным Tomcat. Без него `mvn package` создаст обычный jar, который не запустится через `java -jar`.

### 7. Skip tests vs skip compile tests

- `-DskipTests` — компилирует тесты, не запускает.
- `-Dmaven.test.skip=true` — не компилирует тесты.

Часто хотят первое.

### 8. Maven Central GAV конфликты

`groupId:artifactId:version` (GAV) — уникальный ID. Иногда библиотека ребрендировалась → старый и новый артефакты в classpath → конфликты.

Пример: `javax.servlet:servlet-api` vs `jakarta.servlet:jakarta.servlet-api`. Различные namespace, но обе предоставляют API.

### 9. Gradle implementation vs api

```kotlin
api("commons-lang3:commons-lang3")          // потребители видят, могут использовать
implementation("commons-lang3:commons-lang3") // потребители не видят
```

`implementation` снижает coupling и ускоряет инкрементальную перекомпиляцию.

### 10. Профили (profiles)

```xml
<profiles>
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>...</properties>
    </profile>
    <profile>
        <id>prod</id>
        ...
    </profile>
</profiles>
```

`mvn package -Pprod`. Удобно для env-specific конфигов.

### 11. Reproducible builds

Один и тот же исходник → один и тот же jar (хэш). Требуется фиксирование timestamps:
```xml
<properties>
    <project.build.outputTimestamp>2025-01-01T00:00:00Z</project.build.outputTimestamp>
</properties>
```

Важно для security audit.

---

## Что рассказать на собеседовании — заготовка

> «Maven — XML, convention over configuration. Стандартный lifecycle: validate, compile, test, package, verify, install, deploy — каждая фаза выполняет предыдущие. Зависимости имеют scope: compile (везде), provided (компилятор + тест, runtime даст контейнер — например Lombok, servlet-api для war), runtime (только в runtime — JDBC-драйвер), test (только тесты). Транзитивные приходят автоматически, конфликты Maven разруливает по ближайшей в дереве — на этом часто горят. dependencyManagement фиксирует версию для всех модулей; BOM — это POM с одним dependencyManagement, важный для согласованности (Spring Boot dependencies). SNAPSHOT — переменная версия для dev, релиз — immutable. Multi-module через parent. Gradle быстрее за счёт incremental, build cache и daemon, DSL мощнее — но крутая learning curve; для Android — стандарт. В Gradle implementation vs api влияет на инкрементальность и изоляцию. Wrapper фиксирует версию Gradle на проекте. mvn dependency:tree — главный инструмент при конфликтах.»

---

## Чек-лист

### Maven
- [ ] Знать структуру pom.xml
- [ ] Перечислить фазы default lifecycle
- [ ] Различать scope: compile, provided, runtime, test
- [ ] Объяснить transitive dependencies и dependency mediation
- [ ] Знать про exclusion и dependencyManagement
- [ ] Понимать, что такое BOM и import scope
- [ ] Различать SNAPSHOT и release
- [ ] Знать про multi-module
- [ ] Уметь использовать mvn dependency:tree

### Gradle
- [ ] Различать implementation, api, runtimeOnly
- [ ] Знать про Gradle Wrapper
- [ ] Понимать преимущества: build cache, daemon, incremental
- [ ] Знать про tasks как первокласный объект
- [ ] Помнить про Kotlin DSL

### Общее
- [ ] Сравнить Maven и Gradle
- [ ] Уметь сказать, чем provided отличается от compile
- [ ] Знать про aннотационные процессоры (Lombok, MapStruct)
- [ ] Уметь профилировать и решать конфликты зависимостей
