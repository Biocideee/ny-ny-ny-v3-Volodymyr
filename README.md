# Система опитування експертів

Командний проєкт із баз даних (КПІ ім. Ігоря Сікорського, ФІОТ, 2025): система для організації та управління опитуваннями експертів. Репозиторій містить проєктну документацію, SQL-скрипт бази даних і REST API.

**[Документація проєкту](https://biocideee.github.io/ny-ny-ny-v3-Volodymyr/)**

**Технології:** Python, FastAPI, MySQL, SQL, PlantUML, mdBook

## Мій внесок

Проєкт виконували шестеро студентів. Це мій форк [командного репозиторію](https://github.com/NightcoreBomb/ny-ny-ny-v3). Мої частини роботи:

- **REST API** для користувачів та опитувань: [main.py](src/scripts/main.py)
- **SQL-скрипт** створення бази даних: [Lab6BD.sql](src/sql/Lab6BD.sql)
- **Реляційна схема:** [design.md](docs/design.md)
- **Тестування API:** [test.md](docs/test.md)
- **Запити зацікавлених осіб** (частина розділу): [stakeholders-needs.md](docs/stakeholders-needs.md)

Команда також підготувала ER-модель, сценарії використання й огляд аналогів. Склад команди вказано на [титульній сторінці](docs/README.md).

## База даних

11 таблиць, пов'язаних зовнішніми ключами:

- користувачі та ролі: `User`, `Role`, `UserRole`
- галузі експертизи: `ExpertiseCategory`, `UserExpertise`
- опитування: `Quiz`, `Question`, `Option`
- проходження та відповіді: `SurveySession`, `Answer`, `SelectedOption`

![Реляційна схема](docs/img/relational_diagram.png)

## API

| Метод | Адреса | Дія |
|---|---|---|
| GET | `/users` | Список користувачів |
| POST | `/users` | Створити користувача |
| PUT | `/users/{user_id}` | Змінити користувача |
| DELETE | `/users/{user_id}` | Видалити користувача |
| GET | `/quizzes` | Список опитувань |
| POST | `/quizzes` | Створити опитування |
| PUT | `/quizzes/{quiz_id}` | Змінити опитування |
| DELETE | `/quizzes/{quiz_id}` | Видалити опитування |

## Запуск

Потрібні Python 3 і MySQL.

1. Створити базу даних. Скрипт видаляє наявні таблиці з такими самими назвами в базі `mydb`.

   ```bash
   mysql -u root -p < src/sql/Lab6BD.sql
   ```

2. Встановити залежності:

   ```bash
   pip install fastapi uvicorn mysql-connector-python
   ```

3. Вказати пароль до MySQL у змінній середовища `DB_PASSWORD` і запустити сервер.

   Linux, macOS або Git Bash:

   ```bash
   cd src/scripts
   export DB_PASSWORD="ваш_пароль"
   uvicorn main:app --reload
   ```

   Windows (PowerShell):

   ```powershell
   cd src/scripts
   $env:DB_PASSWORD = "ваш_пароль"
   uvicorn main:app --reload
   ```

Інтерактивна документація API буде доступна за адресою `http://127.0.0.1:8000/docs`.

## Структура

- `docs/`: проєктна документація, з якої збирається сайт
- `src/sql/`: SQL-скрипт бази даних
- `src/scripts/`: REST API
- `guidelines/`: методичні матеріали курсу

Структура репозиторію створена за шаблоном курсу.
