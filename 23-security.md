# 23. Безопасность

> Spring Security, JWT, OAuth2, OWASP Top 10 — это базовый минимум для middle. Не нужно становиться pentester-ом, но различать аутентификацию и авторизацию, объяснить разницу JWT и session, знать про SQL injection и XSS — обязательно.

---

## Аутентификация vs Авторизация

| | Аутентификация | Авторизация |
|---|----------------|--------------|
| Вопрос | "Кто ты?" | "Что тебе можно?" |
| Когда | Login | Каждый запрос |
| Результат | Identity (Principal) | Permission/Role |
| HTTP fail | **401** Unauthorized | **403** Forbidden |

---

## Spring Security

### Что это
Фреймворк для защиты Spring-приложений: authentication, authorization, защита от common attacks (CSRF, session fixation), интеграция с OAuth2, LDAP, JWT.

### SecurityFilterChain

С Spring Security 6 — основной способ конфигурации:
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain chain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())                            // для stateless API
            .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
            .build();
    }
}
```

### Filter Chain

Spring Security — это **цепочка Servlet Filter-ов**. Каждый отвечает за свою задачу:

```
HTTP Request
   ↓
SecurityContextPersistenceFilter   (загружает SecurityContext)
   ↓
UsernamePasswordAuthenticationFilter   (форма логина)
   ↓
BasicAuthenticationFilter / JWT-фильтр
   ↓
ExceptionTranslationFilter   (403/401)
   ↓
FilterSecurityInterceptor / AuthorizationFilter   (проверка прав)
   ↓
Controller
```

### SecurityContext, SecurityContextHolder

`SecurityContextHolder` — глобальный контейнер `SecurityContext` (через ThreadLocal по default). В нём — `Authentication` — кто текущий пользователь.

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String name = auth.getName();
Object principal = auth.getPrincipal();   // UserDetails
auth.getAuthorities();                     // роли
```

`@AuthenticationPrincipal` в контроллере:
```java
@GetMapping("/me")
public User me(@AuthenticationPrincipal UserDetails user) {...}
```

### UserDetails / UserDetailsService

```java
public interface UserDetailsService {
    UserDetails loadUserByUsername(String username);
}
```

Реализация — ваш сервис, загружающий пользователя из БД:
```java
@Service
class MyUserDetailsService implements UserDetailsService {
    public UserDetails loadUserByUsername(String username) {
        User u = repo.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException(username));
        return org.springframework.security.core.userdetails.User
            .withUsername(u.getUsername())
            .password(u.getHashedPassword())
            .roles(u.getRole())
            .build();
    }
}
```

### PasswordEncoder

**Никогда не храните пароли в plain**. **BCrypt** — стандарт:
```java
@Bean
PasswordEncoder encoder() { return new BCryptPasswordEncoder(12); }   // strength 12
```

Хеш стоит секунды (намеренно) — защита от brute-force.

Современные альтернативы: **Argon2** (победитель PHC), **Scrypt**. PBKDF2 — legacy.

### Method Security

```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) {...}

@PreAuthorize("#user.id == authentication.principal.id")
public void update(@P("user") User user) {...}

@PostAuthorize("returnObject.owner == authentication.name")
public Order get(Long id) {...}

@Secured("ROLE_ADMIN")   // legacy, проще
```

Включить:
```java
@EnableMethodSecurity   // Spring Security 6
```

---

## JWT (JSON Web Token)

### Структура

```
header.payload.signature
```

Где:
- **Header** (base64): `{"alg":"HS256","typ":"JWT"}`
- **Payload (claims)** (base64): `{"sub":"123","exp":1700000000,"roles":["USER"]}`
- **Signature**: HMAC-SHA256(base64(header)+"."+base64(payload), secret).

### Стандартные claims

- `iss` — issuer (издатель).
- `sub` — subject (пользователь).
- `aud` — audience (для кого).
- `exp` — expiration (unix time).
- `iat` — issued at.
- `nbf` — not before.
- `jti` — JWT ID.

### Аутентификация

1. Клиент: POST `/login` с credentials.
2. Сервер: проверил → выдал JWT с подписью.
3. Клиент: каждый запрос с `Authorization: Bearer <token>`.
4. Сервер: проверил подпись и `exp` → знает, кто пользователь, без обращения к БД/Redis.

### Плюсы JWT
- **Stateless** — сервер не хранит сессии. Горизонтальное масштабирование.
- Можно нести claims (роли, права).
- Самодостаточен.

### Минусы JWT
- **Нельзя мгновенно отозвать** — токен живёт до `exp`. Решения:
  - Короткий `exp` (5-15 мин) + refresh token.
  - Blacklist отозванных (но это опять stateful).
- Token bloat — claims раздувают каждый запрос.
- Если утёк — действителен до exp.

### Access + Refresh

Стандартная схема:
- **Access token** — короткий (15 мин), для запросов.
- **Refresh token** — долгий (дни), хранится securely (HttpOnly cookie), используется для обновления access.

При истечении access — клиент идёт `POST /refresh` с refresh-токеном → получает новый access.

### Хранение

- **localStorage** — XSS-уязвимо.
- **HttpOnly Secure SameSite=Strict cookie** — лучше.

### Подпись

- **HS256** (symmetric) — один secret. Для одного приложения OK.
- **RS256** (asymmetric) — RSA. Издатель подписывает private key, валидаторы (другие сервисы) проверяют public key.

В микросервисах: **RS256** (или ES256, EdDSA) — каждый сервис может проверить токен публичным ключом, не зная private.

---

## OAuth2 и OpenID Connect

### Зачем

Пользователь хочет логиниться через Google. Ваше приложение **не должно** видеть пароль Google. OAuth2 — стандарт авторизации, который это решает.

### Роли

- **Resource Owner** — пользователь.
- **Client** — приложение, которое хочет доступ.
- **Authorization Server** — выдаёт токены (Google, Auth0, Keycloak).
- **Resource Server** — API, требует токен (Google Calendar API, ваш сервис).

### Поток Authorization Code (самый частый)

```
1. User → Client: "хочу войти"
2. Client → AS: redirect to login
3. User → AS: вводит креды
4. AS → Client: redirect с code
5. Client → AS: code + client_secret → access_token + refresh_token
6. Client → RS: запрос с access_token
7. RS → Client: данные
```

**PKCE** (Proof Key for Code Exchange) — расширение для SPA / mobile, где client_secret не безопасно хранить.

### OpenID Connect

**OAuth2** — авторизация (выдача access token).
**OIDC** — поверх OAuth2 добавляет аутентификацию (id_token = JWT с claims пользователя).

Если нужно "войти через X" → OIDC.
Если нужно "разрешить X доступ к моему календарю" → OAuth2.

### Spring Security OAuth2

```java
http.oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));
```

```yaml
spring.security.oauth2.resourceserver.jwt:
  issuer-uri: https://auth.example.com
  # автоматически загрузит JWKS для проверки
```

---

## CORS

**Same-Origin Policy**: браузер не даёт JS со страницы `https://app.com` слать запросы в `https://api.com` без явного разрешения.

**CORS** — механизм, позволяющий cross-origin запросы.

### Preflight

Перед "сложным" запросом (PUT/DELETE, custom headers) браузер шлёт `OPTIONS` (preflight):
```http
OPTIONS /api/users
Origin: https://app.com
Access-Control-Request-Method: PUT
```

Сервер отвечает:
```http
Access-Control-Allow-Origin: https://app.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
```

### Spring настройка

```java
@Bean
CorsConfigurationSource corsConfig() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://app.example.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
    config.setAllowedHeaders(List.of("*"));
    config.setAllowCredentials(true);
    UrlBasedCorsConfigurationSource src = new UrlBasedCorsConfigurationSource();
    src.registerCorsConfiguration("/**", config);
    return src;
}
```

В `SecurityFilterChain`:
```java
http.cors(Customizer.withDefaults());
```

**Не используйте `Access-Control-Allow-Origin: *` в проде** для API с credentials.

---

## CSRF (Cross-Site Request Forgery)

**Атака**: пользователь залогинен на `bank.com`. Атакующий заставляет браузер юзера сделать запрос на `bank.com/transfer` — cookie с auth-токеном пошлётся автоматически. Деньги ушли.

**Защита**: CSRF token. На каждый "опасный" запрос сервер требует уникальный токен из формы, который атакующий не может узнать.

**Когда не нужна защита**:
- **Stateless API с JWT в header**. Атакующий не может прочитать JWT из localStorage (XSS — другая угроза).
- API только для серверной интеграции (без cookie-based auth).

**Когда нужна**: cookie-based session auth.

В Spring Security 6: `csrf` по умолчанию включён. Для REST API часто отключают:
```java
http.csrf(csrf -> csrf.disable());
```

---

## OWASP Top 10 (2021)

Самые опасные веб-уязвимости.

1. **Broken Access Control** — пользователь может то, что не должен (например, читать чужой `/api/users/{id}`).
2. **Cryptographic Failures** — пароли в plain, weak hash, отсутствие TLS.
3. **Injection** — SQL, NoSQL, OS command, LDAP. Главное — **prepared statements** (JDBC/JPA автоматически).
4. **Insecure Design** — архитектурные дыры (нет rate limit, нет MFA).
5. **Security Misconfiguration** — дефолтные пароли, debug endpoints в проде.
6. **Vulnerable Components** — устаревшие библиотеки с CVE. Решение: `Dependabot`, `OWASP Dependency-Check`, **Snyk**.
7. **Identification and Authentication Failures** — слабые пароли, нет lock-out, session fixation.
8. **Software and Data Integrity Failures** — подмена кода/данных в supply chain.
9. **Security Logging and Monitoring Failures** — без логов атаки не заметят.
10. **Server-Side Request Forgery (SSRF)** — приложение шлёт запрос по URL из юзер-инпута → атакующий заставляет ходить во внутренние сервисы.

---

## SQL Injection

```java
"SELECT * FROM users WHERE name = '" + name + "'";   // ❌
// name = "' OR '1'='1" → "SELECT * FROM users WHERE name = '' OR '1'='1'"
```

**Защита**: **PreparedStatement** / параметризованные запросы. БД отделяет SQL от данных.

```java
"SELECT * FROM users WHERE name = ?";   // ✓
// или JPA:
em.createQuery("SELECT u FROM User u WHERE u.name = :name").setParameter("name", name);
```

JPA Repository тоже безопасен:
```java
@Query("SELECT u FROM User u WHERE u.name = :name")
User find(@Param("name") String name);
```

**Опасность** — native queries со склейкой:
```java
@Query(value = "SELECT * FROM users WHERE name = '" + ... + "'", nativeQuery = true)   // ❌
```

---

## XSS (Cross-Site Scripting)

**Атака**: на сайте можно ввести HTML/JS, и он выполнится в браузере других пользователей.

```html
<input> Vasya  <!-- если ввели <script>alert(1)</script> -->
```

**Защита**:
- **Escape** при выводе. JSP/Thymeleaf по умолчанию делают это. JSON-ответ → Jackson сериализует — не XSS.
- **Content Security Policy (CSP)** header — браузер не запустит inline JS.
- **HttpOnly cookie** — JS не прочитает.

Если выводите HTML — используйте **OWASP Java HTML Sanitizer**.

---

## Хранение секретов

**Не в коде** (git):
- `.env` файлы (не коммитить в git).
- **Vault** (HashiCorp), **AWS Secrets Manager**, **Google Secret Manager**.
- **Kubernetes Secrets** (но они в base64 — не реальное шифрование).
- **Sealed Secrets** (Bitnami) — зашифрованные secrets, которые можно коммитить.
- **External Secrets Operator** — синхронизация из Vault в K8s.

В Spring Boot:
```java
@Value("${db.password}") String password;
```
Из env var: `DB_PASSWORD=...`.

---

## Разбор вопросов

### 607-610. Spring Security, SecurityFilterChain, Filter Chain
См. выше.

### 611-613. SecurityContext, UserDetails, custom auth
См. выше.

### 614-615. PasswordEncoder, BCrypt vs Argon2
См. выше.

### 616-619. JWT, refresh tokens
См. выше.

### 620-622. OAuth2, OIDC
См. выше.

### 623-624. CORS
См. выше.

### 625-626. CSRF
См. выше.

Для stateless API с Bearer JWT в header — CSRF не нужна, потому что cookie с токеном не шлётся автоматически.

### 627-628. @PreAuthorize, role-based vs permission-based

**Role-based** — права через роли (`ROLE_ADMIN`).
**Permission-based** — права через разрешения (`USER_DELETE`, `ORDER_VIEW`). Более гибко.

```java
@PreAuthorize("hasAuthority('USER_DELETE')")
```

### 629-632. OWASP, SQL injection, XSS, секреты
См. выше.

---

## Подводные камни

### 1. PasswordEncoder в DI

Если не задать `@Bean PasswordEncoder` — Spring Security 6 использует `DelegatingPasswordEncoder` с префиксом `{bcrypt}`. Без префикса в БД — `IllegalArgumentException`.

### 2. CSRF + REST API

```java
http.csrf(csrf -> csrf.disable())   // часто
```

Но если есть cookie-based session — оставляйте включённым.

### 3. JWT без exp

JWT без `exp` — действует вечно. Уязвимо.

### 4. JWT secret в коде

`"my-secret-key"` в `application.yml` коммитнут в git → утечка. Используйте env / Vault.

### 5. Длинные роли

`hasRole("ADMIN")` ищет authority `ROLE_ADMIN` (префикс добавляется автоматически).
`hasAuthority("ADMIN")` — без префикса. Путать легко.

### 6. SecurityContext не виден в async

`SecurityContextHolder` хранится в ThreadLocal. В новом потоке (CompletableFuture, @Async) — пуст.

Решение:
```java
SecurityContextHolder.setStrategyName(SecurityContextHolder.MODE_INHERITABLETHREADLOCAL);
// или передавать контекст вручную, или DelegatingSecurityContextRunnable
```

### 7. CORS и credentials

При `Access-Control-Allow-Credentials: true`:
- `Access-Control-Allow-Origin: *` запрещено браузером.
- Должен быть конкретный origin.

### 8. Public ключ JWT — JWKS

Не зашивайте RSA public key в код. AS публикует `/.well-known/jwks.json`, ваш сервис скачивает (с кэшем). Так ключи можно ротировать.

### 9. CSRF и SameSite

С `SameSite=Strict` cookies CSRF почти невозможен (cookie не отправится с другого сайта). Современные браузеры по default ставят `Lax`. Это **не заменяет** CSRF token, но снижает риски.

### 10. Логирование секретов

```java
log.info("Token: {}", token);   // ❌ — токен в логах
log.info("User logged in");     // ✓
```

То же с паролями, API-ключами, PII.

### 11. SSRF

```java
String url = request.getParameter("url");
restTemplate.getForObject(url, String.class);   // ❌ — внутренний URL может пройти
```

Атакующий шлёт `url=http://169.254.169.254/...` (AWS metadata service) → получает credentials. Защита: whitelist хостов, запрет приватных сетей.

### 12. Open Redirect

```java
return "redirect:" + request.getParameter("url");   // ❌ — атакующий шлёт ссылку на свой сайт
```

Phishing вектор. Whitelist.

---

## Что рассказать на собеседовании — заготовка

> «Аутентификация — кто ты, авторизация — что тебе можно. Spring Security — это цепочка Servlet Filter-ов, кастомизирую через SecurityFilterChain. Пароли никогда в plain — BCrypt с strength 10-12, или Argon2 в новых проектах. JWT для stateless API: подпись HS256 для моно, RS256 в микросервисах (resource servers проверяют public key, без обращения к AS). Access + refresh: access короткий (15 мин), refresh в HttpOnly Secure cookie. JWT нельзя мгновенно отозвать — компенсирую коротким TTL. OAuth2 — авторизация, OIDC поверх него — аутентификация ("login with Google"). CSRF защита не нужна для stateless API с Bearer JWT в header (cookie не шлётся автоматически). CORS — preflight OPTIONS, разрешаю явный origin, не `*` если есть credentials. От SQL injection защищают prepared statements / JPA параметры. OWASP Top 10 знаю: broken access control, crypto failures, injection, insecure design, misconfiguration, vulnerable components. Секреты не в коде — Vault / Secret Manager / env. Логи без секретов, токенов, PII.»

---

## Чек-лист

- [ ] Различать аутентификацию и авторизацию, 401 vs 403
- [ ] Знать SecurityFilterChain и его место в Spring Security
- [ ] Уметь сконфигурировать UserDetailsService и PasswordEncoder
- [ ] Знать структуру JWT (header.payload.signature)
- [ ] Объяснить access + refresh tokens
- [ ] Понимать разницу HS256 и RS256
- [ ] Различать OAuth2 и OIDC
- [ ] Знать поток Authorization Code и зачем PKCE
- [ ] Объяснить CORS и preflight
- [ ] Понимать, когда нужна CSRF защита, а когда нет
- [ ] Знать минимум 5 пунктов OWASP Top 10
- [ ] Уметь защититься от SQL injection (PreparedStatement)
- [ ] Помнить про защиту от XSS (escape, CSP)
- [ ] Знать про SSRF и open redirect
- [ ] Помнить про секреты вне git (Vault, env, Sealed Secrets)
- [ ] Знать про @PreAuthorize и method security
- [ ] Понимать проблему SecurityContext в async и решение
