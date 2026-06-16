# 28. Сетевые основы

> На Java middle сети спрашивают поверхностно, но что-то спросят. TCP vs UDP, HTTP/2 vs 3, что такое TLS handshake, WebSocket, gRPC. Если в проекте есть gRPC / WebSocket — пытать будут глубже.

---

## Модель OSI

7 уровней. Снизу вверх:

| # | Уровень | Что | Примеры |
|---|---------|-----|---------|
| 7 | Application | Приложение | HTTP, FTP, DNS, SMTP |
| 6 | Presentation | Представление данных | TLS (формально), JSON, XML |
| 5 | Session | Сессии | (TLS handshake тоже сюда относят) |
| 4 | Transport | Передача между процессами | TCP, UDP |
| 3 | Network | Маршрутизация | IP, ICMP |
| 2 | Data Link | Между устройствами в сети | Ethernet, MAC, ARP |
| 1 | Physical | Физическая среда | Wi-Fi, кабель |

**TCP/IP модель** (более практичная, 4 слоя): Link / Internet / Transport / Application.

---

## TCP vs UDP

| | TCP | UDP |
|---|-----|-----|
| Connection | Connection-oriented (handshake) | Connectionless |
| Reliability | Гарантия доставки + порядок | Best-effort |
| Speed | Медленнее (acks, retransmit) | Быстрее |
| Overhead | Высокий (header 20+ байт, state) | Низкий (header 8 байт) |
| Flow control | Да | Нет |
| Congestion control | Да | Нет |
| Use case | HTTP, SMTP, SSH | DNS, video streaming, gaming |

### TCP three-way handshake

```
Client                Server
  SYN seq=x   ───────▶
              ◀─────── SYN-ACK seq=y, ack=x+1
  ACK ack=y+1 ───────▶
                       (соединение установлено)
```

После — обмен данных. Завершение через FIN/ACK (4-way).

### TCP механизмы

- **Sliding window** — flow control: получатель сообщает, сколько байт он готов принять.
- **Congestion control** — slow start, congestion avoidance, fast retransmit. Сначала шлёт мало, постепенно увеличивает; при потере — снижает.
- **Retransmission** — если ACK не пришёл за RTO — повторная отправка.

### UDP

Нет state, нет гарантий. Используется когда:
- Сами реализуете надёжность (QUIC, application protocol).
- Потеря допустима (стрим видео).
- Низкая задержка важнее.
- Multicast / broadcast.

---

## Порт и сокет

**Порт** — 16-битное число (0-65535), идентифицирует процесс/сервис на хосте.
- 0-1023 — well-known (HTTP 80, HTTPS 443, SSH 22).
- 1024-49151 — registered.
- 49152-65535 — ephemeral (для исходящих соединений).

**Сокет** — пара `(IP, port)`. Соединение — пара сокетов `(client_socket, server_socket)`.

---

## HTTP

### HTTP/1.1

- Текстовый протокол.
- Persistent connections (Keep-Alive) — не открывать TCP на каждый запрос.
- Pipelining — отправить несколько запросов не дожидаясь ответов (плохо поддерживается).
- **Head-of-line blocking** — медленный запрос блокирует последующие в той же TCP-сессии.
- Браузер обходит через **несколько TCP-соединений** на один хост (6-8).

### HTTP/2 (2015)

- **Бинарный**, не текстовый.
- **Мультиплексирование** — много стримов в одном TCP-соединении.
- **Header compression** (HPACK).
- **Server push** — сервер может прислать ресурс до запроса.
- **Prioritization** — стримы имеют приоритет.

**TCP head-of-line blocking** остаётся: потеря пакета в TCP всё ещё блокирует.

### HTTP/3 (2022)

- Работает на **QUIC** (поверх UDP), не TCP.
- **Решает HOL blocking** на TCP-уровне — каждый stream независим.
- **0-RTT handshake** — если уже подключались, новое соединение без задержек.
- **Connection migration** — переезд с Wi-Fi на 4G не рвёт соединение.

QUIC включает TLS 1.3 как обязательный.

### Мультиплексирование

В HTTP/2: один TCP-сокет → много параллельных стримов (запрос+ответ — пара). Решает HTTP/1.1 проблему "много соединений".

### Keep-Alive

В HTTP/1.1 по default. Соединение остаётся открытым после ответа — следующий запрос не делает TCP handshake.

В HTTP/2 — единственный режим (всегда long-lived).

---

## TLS / SSL / HTTPS

### Что это

**TLS (Transport Layer Security)** — шифрование между клиентом и сервером поверх TCP. SSL — предшественник, deprecated. HTTPS = HTTP + TLS.

Цели TLS:
- **Confidentiality** — данные зашифрованы.
- **Integrity** — нельзя подменить.
- **Authenticity** — сервер — тот, кто заявляет (через сертификат).

### TLS handshake (упрощённо, TLS 1.3)

```
Client                                       Server
  ClientHello (supported ciphers, key share) →
                                              ← ServerHello (chosen cipher, key share)
                                              ← Certificate
                                              ← Finished
  Finished →
  (применили ключ, обмен зашифрованными данными)
```

Ключи устанавливаются через **Diffie-Hellman** — никто, прослушивающий трафик, не сможет вычислить ключ.

**TLS 1.3** (2018) — 1 round trip (1-RTT), быстрее предыдущих, удалены небезопасные cipher-ы.

**0-RTT** — для повторных соединений: клиент может слать данные сразу. Защита от replay-атак ограничена.

### Сертификаты

Подписанные публичные ключи. CA (Certificate Authority) — доверенный издатель.

- Сервер показывает сертификат.
- Клиент проверяет цепочку до root CA.
- Использует public key из сертификата для DH.

**mTLS (mutual TLS)** — клиент тоже показывает сертификат. Часто между сервисами в zero-trust сетях.

---

## DNS

**Domain Name System** — переводит `example.com` в `93.184.216.34`.

Поток:
1. Браузер: cache → есть → ок.
2. ОС: cache + hosts → есть → ок.
3. **Recursive resolver** (ISP / 8.8.8.8): cache → если нет.
4. **Root server** → дать **TLD server** (.com).
5. TLD server → дать **authoritative server** для example.com.
6. Authoritative server → IP.

Записи:
- **A** — IPv4.
- **AAAA** — IPv6.
- **CNAME** — alias.
- **MX** — почтовый сервер.
- **TXT** — текст (часто для DKIM, SPF).

---

## Proxy и Load Balancer

### Forward proxy

Клиент → proxy → интернет. Скрывает клиента. Корпоративный прокси, VPN.

### Reverse proxy

Клиент → reverse proxy → backend. Скрывает backend. **NGINX**, **HAProxy**, **Traefik**.

Задачи:
- Load balancing.
- TLS termination (расшифровка тут, дальше HTTP).
- Caching.
- Compression.
- Rate limiting.
- Security headers.

### Load Balancing алгоритмы

- **Round-robin** — по очереди.
- **Least connections** — где меньше активных.
- **IP hash** — клиент всегда к тому же backend (sticky).
- **Weighted** — мощные сервера получают больше.

### NAT

**Network Address Translation** — несколько внутренних адресов выглядят снаружи как один. Роутер дома, AWS NAT Gateway.

### CDN

**Content Delivery Network** — сеть кэширующих серверов по всему миру. Cloudflare, Akamai, CloudFront.

Преимущества:
- Близко к пользователю → быстрая загрузка.
- Снимает нагрузку с origin-сервера.
- DDoS-защита (распределяет нагрузку).

---

## WebSocket

**Bidirectional, full-duplex** соединение поверх HTTP. После handshake (HTTP Upgrade) — TCP-сокет с собственным фреймингом.

```
Client  → HTTP GET / Upgrade: websocket → Server
Server  ← 101 Switching Protocols       ← (теперь WebSocket)
```

После — обмен фреймами в обе стороны.

### vs HTTP polling / long polling

- **Polling** — клиент шлёт запрос каждые N секунд.
- **Long polling** — клиент шлёт запрос, сервер держит, пока есть данные.
- **WebSocket** — постоянное соединение, обе стороны могут пушить.

WebSocket — для реального времени: чат, биржа, multiplayer-игры.

### vs Server-Sent Events (SSE)

SSE — сервер пушит, клиент только слушает. Проще WebSocket. Hat tip для **реактивных стримов** с сервера (notifications, status updates).

---

## gRPC

**Remote Procedure Call** от Google. Работает поверх HTTP/2 + Protobuf.

```proto
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc StreamUsers (Empty) returns (stream User);
}
```

Типы RPC:
- **Unary** — запрос-ответ.
- **Server streaming** — один запрос, поток ответов.
- **Client streaming** — поток запросов, один ответ.
- **Bidirectional streaming** — оба стримят.

### gRPC vs REST

| | gRPC | REST |
|---|------|------|
| Транспорт | HTTP/2 | HTTP/1.1+ |
| Формат | Protobuf | JSON |
| Скорость | быстрее (binary, multiplexing) | медленнее |
| Schema | строгая (proto-файлы) | слабая (OpenAPI optional) |
| Browser | требует gRPC-Web | нативно |
| Streaming | bidi | один поток |
| Use case | inter-service | public API, browser |

---

## Разбор вопросов

### 653. OSI
См. выше.

### 654-655. TCP vs UDP, handshake
См. выше.

### 656. Порт и сокет
См. выше.

### 657-659. HTTP/1.1 vs 2 vs 3, мультиплексирование
См. выше.

### 660. Keep-Alive
См. выше.

### 661-662. gRPC, Protobuf
См. выше.

### 663-664. WebSocket vs polling
См. выше.

### 665. DNS
См. выше.

### 666-667. SSL/TLS, handshake
См. выше.

### 668-669. Proxy, forward/reverse
См. выше.

### 670. NAT
См. выше.

### 671. Load balancing алгоритмы
См. выше.

### 672. CDN
См. выше.

---

## Подводные камни

### 1. localhost — IPv6 first?

В некоторых системах `localhost` резолвится в `::1` (IPv6). Если сервис слушает только IPv4 — не подключитесь. Используйте `127.0.0.1` или настройте dual-stack.

### 2. TCP TIME_WAIT

После закрытия соединения порт в `TIME_WAIT` ~1-4 минуты (защита от старых пакетов). При большой нагрузке (HTTP клиент → API) можно исчерпать ephemeral ports.

Решения:
- Connection pooling (keep-alive).
- `SO_REUSEADDR`.

### 3. Cтабильное HTTP/2 в Java

`HttpURLConnection` (Java legacy) — только HTTP/1.1. С Java 11 — встроенный `HttpClient` с HTTP/2:
```java
HttpClient.newBuilder().version(HttpClient.Version.HTTP_2).build();
```

### 4. TLS версия

TLS 1.0, 1.1 — deprecated, отключены в современных JDK. Используйте 1.2+ (1.3 рекомендован).

### 5. Self-signed certs в тестах

В тестах можно отключить проверку:
```java
TrustManager[] trustAll = new TrustManager[] { new X509TrustManager() { ... } };
```

В **продакшне** — никогда. Используйте Vault, ACME, корпоративный PKI.

### 6. WebSocket за reverse proxy

NGINX / cloud LB по default не поддерживают WebSocket — надо явно разрешить Upgrade:
```nginx
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

### 7. gRPC и browser

Браузер не умеет gRPC напрямую (нужны HTTP/2 trailers). Решения:
- **gRPC-Web** — прокси-промежуточник.
- REST endpoint на ту же логику.

### 8. DNS caching в JVM

JVM кэширует DNS. По default — навсегда. При смене IP сервиса — не увидите. Управление:
```
-Dnetworkaddress.cache.ttl=60
```
В контейнерах часто опускают до 30 сек.

### 9. HTTP/2 cleartext (h2c)

HTTP/2 формально работает без TLS (`h2c`), но **браузеры этого не делают** — всегда требуют TLS. Между сервисами — можно h2c.

### 10. MTU и фрагментация

Максимальный размер пакета (типично 1500 байт). Большие → фрагментация → потеря производительности. Иногда настраивают **jumbo frames** (9000) в data centers.

### 11. SO_LINGER

При закрытии socket — что делать с буферами. Обычно не трогают, но в perf-нагруженных приложениях могут настраивать.

### 12. Connection: close vs Keep-Alive

Заголовок `Connection: close` в HTTP/1.1 — TCP закроется после ответа. Используется для отказа от keep-alive (плохо для производительности).

---

## Что рассказать на собеседовании — заготовка

> «TCP — connection-oriented с гарантией доставки и порядка через three-way handshake (SYN/SYN-ACK/ACK), sliding window для flow control, congestion control. UDP — без state, без гарантий, быстрый — для DNS, видео, гейминга. HTTP/1.1 имел head-of-line blocking на уровне HTTP — решено в HTTP/2 мультиплексированием стримов в одном TCP-соединении, бинарным форматом, header compression. Но HOL blocking на уровне TCP остался — HTTP/3 на QUIC поверх UDP решает это, каждый stream независим, плюс 0-RTT и connection migration. TLS 1.3 — 1-RTT handshake, обмен ключами через Diffie-Hellman, сертификат для аутентификации сервера. mTLS — обе стороны. WebSocket — full-duplex поверх HTTP Upgrade, для real-time. SSE — проще, только сервер → клиент. gRPC — RPC поверх HTTP/2 + Protobuf, поддерживает 4 типа: unary, server/client streaming, bidi. Faster и контракт строгий — для inter-service. REST для public API и browser. Reverse proxy (NGINX) — TLS termination, load balancing, caching. CDN — близко к юзеру, снимает с origin. Гочи Java: HttpURLConnection не умеет HTTP/2, нужно HttpClient (Java 11+). JVM кэширует DNS — выставлю TTL=60 в контейнере.»

---

## Чек-лист

- [ ] Знать модель OSI и уровни (хотя бы 4 основных)
- [ ] Различать TCP и UDP, объяснить three-way handshake
- [ ] Знать, что делает sliding window и congestion control
- [ ] Объяснить разницу HTTP/1.1, /2 и /3
- [ ] Понимать HTTP head-of-line blocking и где решён
- [ ] Знать TLS handshake (упрощённо)
- [ ] Различать TLS 1.2 и 1.3
- [ ] Понимать mTLS
- [ ] Объяснить DNS resolution flow
- [ ] Различать forward и reverse proxy
- [ ] Знать алгоритмы load balancing
- [ ] Объяснить WebSocket vs SSE vs polling
- [ ] Знать о gRPC, его типах RPC и связи с HTTP/2
- [ ] Помнить про DNS caching в JVM
- [ ] Знать про SO_LINGER, TIME_WAIT для perf
