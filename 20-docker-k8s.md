# 20. Docker / Kubernetes

> На middle-собеседовании по Docker/K8s ждут понимания принципов и базовых команд, не админских deep dive. Главное — отличия контейнеров от VM, понимание Dockerfile (особенно multi-stage), Pod, Service, probes, ConfigMap/Secret.

---

## Docker

### Что такое контейнер

**Контейнер** — изолированный процесс, запущенный поверх ядра host OS с использованием Linux namespaces (PID, NET, MNT, IPC, UTS, USER) и cgroups для лимитов.

**В отличие от VM**:

| | VM | Container |
|---|-----|-----------|
| Изоляция | Полное ядро + ОС | Namespaces + cgroups |
| Размер | Гигабайты | Мегабайты |
| Запуск | Минуты | Секунды |
| Overhead | Большой | Минимальный |
| Изоляция уровень | Сильная (отдельное ядро) | Слабее (общее ядро) |

**Зачем нужно**:
- Reproducible окружение (то же на dev, staging, prod).
- Быстрое масштабирование.
- Изоляция зависимостей.
- Микросервисы и orchestration (Kubernetes).

### Dockerfile

```dockerfile
FROM eclipse-temurin:21-jdk AS builder
WORKDIR /app
COPY . .
RUN ./mvnw clean package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Основные инструкции**:
- `FROM` — базовый образ.
- `WORKDIR` — рабочая директория.
- `COPY` / `ADD` — копировать файлы. `ADD` ещё умеет распаковывать tar и качать по URL — используйте `COPY` чаще.
- `RUN` — выполнить команду на build (создаёт слой).
- `CMD` — default команда при запуске (overridable).
- `ENTRYPOINT` — основная команда (не overridable так просто).
- `ENV` — переменные окружения.
- `EXPOSE` — документировать порт (не открывает реально).
- `LABEL` — метаданные.
- `USER` — под каким пользователем запускать.
- `HEALTHCHECK` — проверка здоровья.
- `VOLUME` — точка монтирования.

### CMD vs ENTRYPOINT

```dockerfile
CMD ["java", "-jar", "app.jar"]              # docker run image другая_команда → перезапишет
ENTRYPOINT ["java", "-jar", "app.jar"]       # docker run image arg → arg добавится к ENTRYPOINT
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--debug"]                               # default аргументы; перезапишутся при docker run image другое
```

**Best practice**: `ENTRYPOINT` для команды, `CMD` для default аргументов.

### Multi-stage build

В одном Dockerfile несколько `FROM`. Каждый — отдельный stage. Можно копировать артефакты между stage-ами через `COPY --from=stage`.

**Зачем**:
- Финальный образ маленький — только runtime, без build-инструментов.
- Меньше образ → быстрее pull, меньше attack surface.

Пример выше уменьшит образ с ~600MB до ~250MB.

### Слои образа

Каждая инструкция Dockerfile создаёт **слой**. Слои кэшируются между сборками.

**Оптимизация кэша**:
```dockerfile
COPY pom.xml .
RUN mvn dependency:go-offline           # этот слой не пересоберётся, если pom.xml не менялся
COPY src ./src
RUN mvn package -o
```

vs

```dockerfile
COPY . .
RUN mvn package                         # любое изменение в src перезапустит mvn dependency
```

### Docker Compose

Запуск нескольких контейнеров одной командой через `docker-compose.yml`:
```yaml
services:
  app:
    build: .
    ports: ["8080:8080"]
    depends_on: [postgres]
    environment:
      DB_URL: jdbc:postgresql://postgres:5432/mydb
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
    volumes: ["pgdata:/var/lib/postgresql/data"]
volumes:
  pgdata:
```

`docker compose up -d` — запустить всё.

Хорошо для **dev** и простых стейджей. Для prod-multinode — Kubernetes.

---

## Kubernetes

### Что такое K8s

**Kubernetes** — оркестратор контейнеров: запускает, масштабирует, перезапускает контейнеры в кластере.

**Зачем нужно**:
- Self-healing (упал — перезапустит).
- Автоматическое масштабирование.
- Rolling updates без downtime.
- Service discovery.
- Load balancing.
- Управление секретами/конфигом.

### Pod

**Pod** — наименьшая единица деплоя в K8s. Один или больше контейнеров, делящих:
- Сеть (один IP).
- Volume-ы.
- IPC namespace.

Чаще всего — **один контейнер на pod**. Несколько — паттерн "sidecar" (например, контейнер приложения + контейнер логгера).

**Pod эфемерен** — может быть убит, перезапущен с новым IP. Нельзя на него ссылаться по IP — нужны Services.

### Node

**Node** — физическая или виртуальная машина в кластере. На ней работает **kubelet**, который запускает pod-ы.

Master nodes (control plane):
- **API server**.
- **etcd** — хранилище состояния.
- **Scheduler** — назначает pod-ы на nodes.
- **Controller manager** — следит за состоянием.

Worker nodes — запускают pods.

### Deployment

Описывает, как должны выглядеть N реплик одного pod.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: my-app }
spec:
  replicas: 3
  selector:
    matchLabels: { app: my-app }
  template:
    metadata: { labels: { app: my-app } }
    spec:
      containers:
        - name: app
          image: my-app:1.2.3
          ports: [{ containerPort: 8080 }]
```

K8s через **ReplicaSet** поддерживает 3 реплики: если pod упал, создаёт новый.

### ReplicaSet

Объект, поддерживающий заданное число реплик. Обычно не создаётся напрямую — управляется Deployment-ом.

### Service

**Service** — стабильное "лицо" для группы pod-ов. Pod IP меняется, Service IP — нет.

Типы:
- **ClusterIP** (default) — внутренний доступ внутри кластера.
- **NodePort** — открывает порт на каждой node.
- **LoadBalancer** — провайдер (AWS ELB, GCP LB) создаёт внешний балансер.
- **ExternalName** — DNS-alias для внешнего сервиса.

**Service Discovery** в K8s: внутри кластера сервис доступен по DNS:
```
my-app.namespace.svc.cluster.local
my-app                                # короткое имя в том же namespace
```

### Ingress

**Ingress** — HTTP/HTTPS-маршрутизация снаружи в кластер. Подобно reverse proxy.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /users
            backend:
              service: { name: user-service, port: { number: 80 } }
```

Требует Ingress Controller (nginx, traefik) в кластере.

### ConfigMap и Secret

**ConfigMap** — non-sensitive конфиг (env vars, properties).

**Secret** — sensitive (пароли, токены). По умолчанию **не шифруется** — лежит в etcd в base64. Для реального шифрования: **Sealed Secrets**, **External Secrets** (Vault).

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: app-config }
data:
  application.yaml: |
    spring.profiles.active: prod
```

Использование в Pod:
```yaml
envFrom:
  - configMapRef: { name: app-config }
volumeMounts:
  - name: secrets
    mountPath: /var/secrets
```

### Probes

**Liveness probe** — "жив ли контейнер?". Если fail — K8s **перезапускает** pod.
```yaml
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  initialDelaySeconds: 30
```

**Readiness probe** — "готов ли принимать трафик?". Если fail — pod **исключается из Service**, но не перезапускается.
```yaml
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
```

**Startup probe** (K8s 1.16+) — для медленно стартующих приложений, защищает от liveness до полной загрузки.

**Различие** liveness и readiness важно:
- App завис в deadlock → liveness fails → restart.
- App в данный момент перегружен → readiness fails → исключить из LB, но не убивать.

В Spring Boot 2.3+ есть готовые `/actuator/health/liveness` и `/readiness`.

### HorizontalPodAutoscaler (HPA)

Автоматически меняет число реплик по метрикам (CPU, memory, custom):
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

### Rolling update и стратегии

По умолчанию **RollingUpdate**:
- `maxSurge` — сколько дополнительных pod выше replicas создавать.
- `maxUnavailable` — сколько pod-ов можно одновременно убрать.

Без downtime: новые поды поднимаются, проходят readiness, потом старые удаляются.

**Recreate** — стратегия: убить все → создать новые. С downtime.

### StatefulSet

Для stateful приложений (БД, Kafka, Cassandra). Отличия от Deployment:
- Stable network identity: `pod-0`, `pod-1`, не случайный hash.
- Stable storage: каждый pod имеет свой PersistentVolume.
- Ordered deployment/scaling.

### DaemonSet

Запускает по одному pod на каждой node. Для агентов мониторинга, логов (fluentd), networking.

### Namespace

Логическое разделение кластера. По умолчанию — `default`. Часто: `dev`, `staging`, `prod` отдельные namespace, или по командам.

---

## Разбор вопросов

### 164-165. Контейнеризация и vs VM
См. выше.

### 166-168. Dockerfile, инструкции, CMD vs ENTRYPOINT
См. выше.

### 169. Multi-stage build
См. выше.

### 170. Docker Compose
См. выше.

### 171-172. K8s, Pod
См. выше.

### 173. Node
См. выше.

### 174-175. Service и типы
См. выше.

### 176. ReplicaSet
См. выше.

### 177-178. Масштабирование, HPA
См. выше.

### 179. ConfigMap vs Secret
ConfigMap — открытый текст для конфига.
Secret — base64-кодированный (не зашифрованный) для секретов. Для реального шифрования — Vault / Sealed Secrets.

### 180-182. Liveness, Readiness, healthchecks
См. выше.

### 183. Ingress
См. выше.

### 184. Namespace
См. выше.

### 185. Rolling update
См. выше.

### 186. StatefulSet
См. выше.

### 187. Мониторинг
- **Prometheus** — сборщик метрик.
- **Grafana** — визуализация.
- **kube-state-metrics** + **metrics-server** — данные о K8s.
- Logs: **ELK** / **Loki** / **Datadog**.
- Traces: **Jaeger** / **Tempo** / **OpenTelemetry**.

---

## Подводные камни

### 1. Контейнер запущен под root по умолчанию

Безопасность: запускайте под non-root:
```dockerfile
USER 1000:1000
```
Или в K8s через `securityContext.runAsNonRoot: true`.

### 2. `latest` тег — антипаттерн

`my-app:latest` — что это сейчас? Через неделю — что-то другое. **Версии явные** (`my-app:1.2.3`, или хэш коммита).

### 3. .dockerignore забыт

```
target/
.git/
.idea/
node_modules/
```

Без `.dockerignore` Docker отправит весь проект в build context — медленно, и build-cache portable хуже.

### 4. JVM в контейнере и memory

До Java 10 JVM не видела cgroup лимиты → брала память по host. С Java 10+ учитывает, но **Xmx должен быть < container limit** (есть metaspace, native heap, threads).

```dockerfile
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75.0"
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

`MaxRAMPercentage=75.0` — использовать 75% контейнерной памяти под heap.

### 5. PID 1 в контейнере

Java process как PID 1 не реагирует на SIGTERM "по-человечески" — нужен `tini` или JVM от Eclipse Temurin делает правильно. Без правильной обработки сигнала — контейнер не успеет graceful shutdown за `terminationGracePeriodSeconds` (30 сек по default).

### 6. Health check ≠ readiness

Spring Actuator `/actuator/health` — это часто **liveness**. Для **readiness** нужно проверять, что зависимости (БД, Kafka) тоже доступны. `/actuator/health/readiness` в Spring Boot 2.3+.

### 7. Logging в файл vs stdout

В контейнере — **stdout/stderr**. K8s сам собирает в `/var/log/pods` или в централизованный logging. Не пишите в файл внутри контейнера — потеряете при удалении pod.

### 8. ImagePullPolicy

- `Always` — каждый раз pull image.
- `IfNotPresent` (default) — только если нет локально.
- `Never` — никогда не pull.

Если используете `latest` тег и `IfNotPresent` — можете получить старый кэш.

### 9. ConfigMap не обновляет приложение автоматически

При изменении ConfigMap → pod-ы продолжают работать со старым (если ConfigMap смонтирован как env). Volume-mounted ConfigMap **может** обновиться (с задержкой). Spring Cloud Kubernetes даёт `@RefreshScope`.

### 10. Secret в env vars

Если положить Secret в env vars → они видны через `kubectl describe pod`, `ps`, env переменные процесса. Чувствительные секреты лучше монтировать как файлы.

### 11. Limit Range и Requests

```yaml
resources:
  requests: { cpu: 100m, memory: 256Mi }   # сколько pod требует
  limits:   { cpu: 500m, memory: 512Mi }   # сколько может максимум
```

Без requests — scheduler ставит куда угодно. Без limits — pod может съесть всю node.

CPU limit → throttling (замедление). Memory limit → OOMKilled (kill).

### 12. Deployment vs StatefulSet для stateful

Не запускайте PostgreSQL/Kafka в Deployment без понимания. Pod может пересоздаться с новыми диском → потеря данных. Для state → StatefulSet с PersistentVolumeClaim.

### 13. Init Containers

Контейнеры, запускаемые перед main контейнером (миграции, ожидание зависимостей). Завершаются успешно → main запускается.

### 14. Affinity и Anti-Affinity

- **Node Affinity** — запускать pod на nodes с метками.
- **Pod Anti-Affinity** — НЕ ставить два pod-а одного приложения на одну node (HA).

---

## Что рассказать на собеседовании — заготовка

> «Контейнер — изолированный процесс через Linux namespaces и cgroups, делит ядро с host — поэтому быстрее и легче VM. В Dockerfile использую multi-stage build: в одном stage компилирую с JDK, в финальный кладу только jar и JRE — экономия размера и attack surface. ENTRYPOINT для команды, CMD для default-аргументов. Слои образа оптимизирую через порядок COPY: сначала pom.xml + mvn dependency:go-offline, потом src — изменения в коде не пересоберут зависимости. В K8s минимальная единица — pod, обычно один контейнер. Deployment управляет ReplicaSet-ом, тот поддерживает реплики. Pod IP меняется, поэтому стабильное лицо — Service: ClusterIP внутри, LoadBalancer / Ingress снаружи. ConfigMap и Secret — для конфигурации; Secret в base64, для реального шифрования — Sealed Secrets или Vault. Probes: liveness — `жив` (рестарт при fail), readiness — `готов принимать трафик` (исключение из LB). В Spring Boot 2.3+ это уже встроено. HPA масштабирует по CPU/memory/custom метрикам. JVM в контейнере: MaxRAMPercentage=75 потому что есть metaspace и native memory. Запускаю не под root, не пишу в файл — только stdout. Latest-теги в production не использую.»

---

## Чек-лист

### Docker
- [ ] Объяснить разницу контейнер vs VM
- [ ] Знать основные инструкции Dockerfile
- [ ] Различать CMD и ENTRYPOINT
- [ ] Понимать multi-stage build и его выгоду
- [ ] Знать, как оптимизировать кэш слоёв
- [ ] Помнить про .dockerignore
- [ ] Знать про non-root и `latest` антипаттерны

### Kubernetes
- [ ] Объяснить: Pod, Deployment, ReplicaSet, Service
- [ ] Различать ClusterIP, NodePort, LoadBalancer, Ingress
- [ ] Понимать разницу liveness и readiness probe
- [ ] Знать про ConfigMap и Secret
- [ ] Помнить, что Secret в base64, не шифрован
- [ ] Понимать HPA
- [ ] Знать про StatefulSet и DaemonSet
- [ ] Понимать rolling update
- [ ] Различать requests и limits
- [ ] Знать про init containers и affinity

### Java-специфика
- [ ] JVM в контейнере: MaxRAMPercentage
- [ ] Spring Boot Actuator endpoints для probes
- [ ] Graceful shutdown через SIGTERM
