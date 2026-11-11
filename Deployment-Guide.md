markdown
# 🚀 Руководство по развертыванию приложения в продакшен-среде

## 🛠️ 1. Системные требования и необходимые сервисы
Для успешного запуска сервиса рекомендаций банка «Стар» в целевом окружении должны быть развернуты следующие компоненты:
1. **Среда выполнения:** Java Runtime Environment (JRE) / JDK версии **17** или выше.
2. **Система сборки:** Apache Maven 3.6+ (или использование встроенного в корень проекта скрипта `mvnw`).
3. **База данных транзакций:** Файл `transaction.mv.db` (должен физически лежать в корневой директории запуска jar-архива).
4. **База данных правил (Продакшен):** СУБД **PostgreSQL** (версии 14 и выше) с созданной пустой базой данных для хранения динамических правил и аналитики.

---

## ⚙️ 2. Конфигурация через Переменные Среды (Environment Variables)
В соответствии со стандартами production-разработки, конфигурация подключения к базам данных и интеграции с мессенджером выносится в переменные операционной системы. Spring Boot автоматически подставит их вместо значений по умолчанию в `application.properties`:

| Переменная среды (Environment Variable) | Соответствующее свойство в файле настроек | Описание переменной | Пример значения для продакшена |
| :--- | :--- | :--- | :--- |
| `SPRING_DATASOURCE_URL` | `spring.datasource.url` | URL подключения к основной БД PostgreSQL | `jdbc:postgresql://localhost:5432/starbank_prod` |
| `SPRING_DATASOURCE_USERNAME` | `spring.datasource.username` | Логин администратора базы данных PostgreSQL | `postgres` |
| `SPRING_DATASOURCE_PASSWORD` | `spring.datasource.password` | Пароль администратора базы данных PostgreSQL | `StrongProductionPassword123` |
| `STARBANK_TRANSACTIONS_DATASOURCE_URL` | `starbank.transactions.datasource.url` | Путь подключения к Read-Only файлу H2 | `jdbc:h2:file:./transaction;ACCESS_MODE_DATA=r` |
| `TELEGRAM_BOT_USERNAME` | `telegram.bot.username` | Имя зарегистрированного Telegram-бота | `StarBankOfficialProdBot` |
| `TELEGRAM_BOT_TOKEN` | `telegram.bot.token` | Секретный API токен бота от BotFather | `712345678:AAH-ProdTokenSecureKey` |

---

## 🛠️ 3. Инструкция по сборке JAR-архива
Для компиляции исходного кода, автоматической генерации метаданных `BuildInfo` из `pom.xml` и упаковки приложения выполните команду в корневом каталоге проекта:

* **Для Windows PowerShell:**
  ```powershell
  .\mvnw clean package
  ```
* **Для Linux / macOS:**
  ```bash
  chmod +x mvnw
  ./mvnw clean package
  ```
После успешного завершения сборки в консоли отобразится надпись `BUILD SUCCESS`, а готовый к работе исполняемый архив будет сохранен по пути: `target/recommendation-0.0.1-SNAPSHOT.jar`.

---

## 🚦 4. Команда запуска приложения в продакшене
Для запуска сервиса с передачей параметров через переменные среды выполните следующую команду в терминале операционной системы сервера:

```bash
java -jar target/recommendation-0.0.1-SNAPSHOT.jar
```
При запуске Liquibase автоматически отсканирует базу данных PostgreSQL, накатит н