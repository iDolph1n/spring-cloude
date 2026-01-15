# Домашнее задание: Spring Cloud Config Server + Config Client

Проект состоит из двух Spring Boot приложений:

- **Config Server** — Spring Cloud Config Server, который получает конфигурации из Git-репозитория.
- **Config Client** — Spring Boot Web приложение, которое подключается к Config Server и отдаёт параметр конфигурации через HTTP.

Дополнительно реализовано получение конфигурации в зависимости от профиля (**dev** / **prod**).

---

## 1. Структура репозитория

> В рамках этого GitHub-репозитория хранится код **двух приложений**.  
> **Конфигурации** лежат в **отдельном Git-репозитории** (см. раздел ниже).

Пример структуры:

```
.
├── config-server/
│   ├── src/
│   └── ...
├── config-client/
│   ├── src/
│   └── ...
├── README.md
└── LICENSE
```

---

## 2. Отдельный репозиторий конфигураций (config-repo)

Создайте отдельный репозиторий (например `config-repo`) и добавьте туда конфиги для клиента.

### Имена файлов

Имя файлов должно совпадать со значением `spring.application.name` у клиента.

В этом проекте клиент использует:

- `spring.application.name=config-client`

Поэтому в `config-repo` должны быть файлы:

- `config-client.yml` — общие настройки
- `config-client-dev.yml` — настройки для профиля **dev**
- `config-client-prod.yml` — настройки для профиля **prod**

### Пример содержимого конфигов

`config-client.yml`
```yaml
app:
  value: "value from DEFAULT profile"
```

`config-client-dev.yml`
```yaml
app:
  value: "value from DEV profile"
```

`config-client-prod.yml`
```yaml
app:
  value: "value from PROD profile"
```

---

## 3. Настройка Config Server

В `config-server` подключение к репозиторию конфигураций задаётся в `application.yml`.

Пример (замените URL на ваш репозиторий конфигураций):

```yaml
server:
  port: 8888

spring:
  application:
    name: config-server
  cloud:
    config:
      server:
        git:
          uri: https://github.com/<YOUR_USERNAME>/config-repo.git
          default-label: main
```

> Если репозиторий конфигураций приватный, потребуется настроить доступ (SSH ключи / токен).  
> Для проверки задания удобно использовать публичный репозиторий конфигов.

---

## 4. Проверка Config Server через HTTP

После запуска Config Server (порт `8888`) можно проверить выдачу конфигураций.

### В браузере

- `http://localhost:8888/config-client/default`
- `http://localhost:8888/config-client/dev`
- `http://localhost:8888/config-client/prod`

### Через curl

```bash
curl http://localhost:8888/config-client/default
curl http://localhost:8888/config-client/dev
curl http://localhost:8888/config-client/prod
```

Ожидаемо: в ответе будет JSON/структура с конфигурацией (включая `app.value`) для выбранного профиля.

---

## 5. Настройка Config Client

Клиент подключается к Config Server через `spring.config.import`.

Пример `application.yml` клиента:

```yaml
server:
  port: 8080

spring:
  application:
    name: config-client
  config:
    import: optional:configserver:http://localhost:8888
```

---

## 6. Контроллер клиента

В `config-client` реализован контроллер, который возвращает параметр конфигурации `app.value`.

Эндпоинт:

- `GET /value`

Проверка:

```bash
curl http://localhost:8080/value
```

Ожидаемо: вернётся строка со значением `app.value`, полученным с Config Server.

---

## 7. Профили dev / prod (дополнительное задание)

Конфигурации для профилей лежат в `config-repo`:

- `config-client-dev.yml`
- `config-client-prod.yml`

### Запуск клиента с нужным профилем

**dev**
```bash
SPRING_PROFILES_ACTIVE=dev java -jar config-client.jar
```

или
```bash
java -jar config-client.jar --spring.profiles.active=dev
```

**prod**
```bash
SPRING_PROFILES_ACTIVE=prod java -jar config-client.jar
```

или
```bash
java -jar config-client.jar --spring.profiles.active=prod
```

### Ожидаемое поведение

- При профиле `dev` эндпоинт `GET /value` возвращает значение из `config-client-dev.yml`
- При профиле `prod` эндпоинт `GET /value` возвращает значение из `config-client-prod.yml`

---

## 8. Как запустить (IntelliJ IDEA Community)

1. Открыть проект в IntelliJ IDEA.
2. Запустить **Config Server** (модуль `config-server`).
3. Убедиться, что конфиги отдаются (см. раздел 4).
4. Запустить **Config Client** (модуль `config-client`).
5. Открыть:
   - `http://localhost:8080/value`

Для dev/prod окружений задайте переменную окружения:

- `SPRING_PROFILES_ACTIVE=dev` или `SPRING_PROFILES_ACTIVE=prod`

---

## 9. Как сдавать

1. Загрузить код в GitHub-репозиторий для домашнего задания.
2. На GitHub нажать **CODE** и скопировать ссылку на репозиторий.
3. Вставить ссылку в комментарий к домашней работе на **netology.ru** и отправить на проверку.

---

## Лицензия

MIT — см. файл [LICENSE](./LICENSE).
