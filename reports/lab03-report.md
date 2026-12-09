# Звіт з лабораторної роботи №3
## Модифікація даних та транзакції

**Здобувач освіти:** Лукащук Данило Миколайович  
**Група:** ІПЗ-32  
**Обраний рівень складності:** 3 (Високий рівень)  
**СУБД:** PostgreSQL 17 (`postgres:17-alpine` у Docker-контейнері)  
**База даних:** `library_lab3`

---

## 🎯 Мета роботи

Здобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій для забезпечення властивостей ACID та цілісності даних, навчитися працювати з обмеженнями цілісності, каскадними операціями, точками збереження `SAVEPOINT`, тригерами аудиту й версіонування, блокуваннями паралельного доступу та розмежуванням прав ролей.

---

## ⚙️ Виконання завдань. Етап 0. Підготовка робочого середовища

Для розгортання ізольованого середовища СУБД PostgreSQL 17 використано Docker Compose (`postgres:17-alpine` з пробросом порту `5432:5432` та постійним томом `pg_lab03_data`). Підключення до контейнера `pg_lab03` здійснювалося через утиліту командного рядка `psql`:

```sql
CREATE DATABASE library_lab3;
\c library_lab3
```

---

## 📘 Рівень 1. Базові операції модифікації даних та транзакції

### Крок 1. Створення структури бази даних з обмеженнями цілісності

Створено чотири базові таблиці інформаційної системи бібліотеки (`authors`, `books`, `readers`, `lendings`) із використанням обмежень `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL` та `CHECK` (перевірка року народження, року видання, невід'ємності примірників, коректності дат видачі та повернення):

```sql
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    birth_year INTEGER CHECK (birth_year >= 1000 AND birth_year <= EXTRACT(YEAR FROM CURRENT_DATE)),
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    isbn VARCHAR(17) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    author_id INTEGER NOT NULL,
    publication_year INTEGER CHECK (publication_year >= 1450),
    genre VARCHAR(50),
    total_copies INTEGER DEFAULT 1 CHECK (total_copies >= 0),
    available_copies INTEGER DEFAULT 1 CHECK (available_copies >= 0),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES authors(author_id) ON DELETE RESTRICT,
    CHECK (available_copies <= total_copies)
);

CREATE TABLE readers (
    reader_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    library_card_number VARCHAR(20) UNIQUE NOT NULL,
    registration_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Blocked', 'Inactive'))
);

CREATE TABLE lendings (
    lending_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    lending_date DATE DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    return_date DATE,
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON DELETE RESTRICT,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE RESTRICT,
    CHECK (due_date > lending_date),
    CHECK (return_date IS NULL OR return_date >= lending_date)
);
```

Перевірку створених таблиць та структури обмежень таблиці `books` виконано командами `\dt` і `\d books`.

![Створення структури таблиць та перевірка обмежень у books](../screenshots/lab03/image1.png)

---

### Крок 2. Наповнення таблиць початковими даними (`INSERT`)

Виконано множинну вставку даних про українських письменників, їхні твори та зареєстрованих читачів:

```sql
INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES
    ('Тарас', 'Шевченко', 1814, 'Україна'),
    ('Іван', 'Франко', 1856, 'Україна'),
    ('Леся', 'Українка', 1871, 'Україна'),
    ('Михайло', 'Коцюбинський', 1864, 'Україна'),
    ('Панас', 'Мирний', 1849, 'Україна');

INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES
    ('978-966-03-4561-2', 'Кобзар', 1, 1840, 'Поезія', 10, 8),
    ('978-966-03-4562-9', 'Захар Беркут', 2, 1883, 'Історична проза', 5, 4),
    ('978-966-03-4563-6', 'Лісова пісня', 3, 1911, 'Драма', 7, 7),
    ('978-966-03-4564-3', 'Тіні забутих предків', 4, 1911, 'Повість', 6, 5),
    ('978-966-03-4565-0', 'Хіба ревуть воли, як ясла повні', 5, 1880, 'Повість', 4, 4);

INSERT INTO readers (first_name, last_name, email, phone, library_card_number)
VALUES
    ('Олена', 'Петренко', 'olena.petrenko@email.com', '+380501234567', 'LIB-2024-001'),
    ('Андрій', 'Коваленко', 'andrii.kovalenko@email.com', '+380502345678', 'LIB-2024-002'),
    ('Марія', 'Сидоренко', 'maria.sydorenko@email.com', '+380503456789', 'LIB-2024-003'),
    ('Іван', 'Мельник', 'ivan.melnyk@email.com', '+380504567890', 'LIB-2024-004');

SELECT book_id, title, available_copies, total_copies FROM books;
```

![Результат наповнення таблиці books початковими записами](../screenshots/lab03/image2.png)

---

### Крок 3–4. Безпечне оновлення (`UPDATE`) та транзакція з `COMMIT`

Перед модифікацією виконано попередню перевірку запису через `SELECT` та оновлення доступних примірників із суворою умовою `WHERE book_id = 1 AND available_copies > 0` та поверненням результату через `RETURNING`. Після цього операцію реєстрації видачі книги в таблиці `lendings` та зменшення кількості примірників у `books` об'єднано в єдину атомарну транзакцію:

```sql
-- Попереднє безпечне оновлення
SELECT book_id, title, available_copies FROM books WHERE book_id = 1;

UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0
RETURNING book_id, title, available_copies;

-- Транзакція видачі книги читачу
BEGIN;

INSERT INTO lendings (book_id, reader_id, due_date)
VALUES (1, 1, CURRENT_DATE + INTERVAL '14 days');

UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;

SELECT * FROM lendings WHERE lending_id = LASTVAL();
SELECT book_id, title, available_copies FROM books WHERE book_id = 1;

COMMIT;
```

**Результат:** створено запис про видачу `lending_id = 1` (термін повернення на 14 днів вперед), а кількість доступних примірників книги «Кобзар» узгоджено зменшилася до `6`.

![Виконання транзакції видачі книги з фіксацією через COMMIT](../screenshots/lab03/image3.png)

---

### Крок 5. Демонстрація механізму `ROLLBACK` при порушенні цілісності

Протестовано реакцію СУБД на спробу видалити автора з `author_id = 1` (Тарас Шевченко), на якого посилаються записи у таблиці `books` із правилом `ON DELETE RESTRICT`:

```sql
BEGIN;

DELETE FROM authors WHERE author_id = 1;

ROLLBACK;

SELECT * FROM authors WHERE author_id = 1;
```

**Результат:** PostgreSQL заблокував видалення з помилкою порушення зовнішнього ключа (`violates foreign key constraint "books_author_id_fkey"`), перевів транзакцію у стан перерваної (`=!#`), а команда `ROLLBACK` коректно відкотила її без втрати даних.

![Помилка зовнішнього ключа та відкат транзакції за допомогою ROLLBACK](../screenshots/lab03/image4.png)

---

### Крок 6. Безпечне видалення записів (`DELETE` з попередньою перевіркою)

Для перевірки безпечного видалення додано тестового неактивного читача, відфільтровано записи за статусом `'Inactive'` та відсутністю неповернутих книг (`return_date IS NULL`), після чого виконано видалення з конструкцією `RETURNING`:

```sql
INSERT INTO readers (first_name, last_name, email, phone, library_card_number, status)
VALUES ('Тест', 'Неактивний', 'inactive.test@email.com', '+380509999999', 'LIB-2024-999', 'Inactive');

SELECT * FROM readers
WHERE status = 'Inactive' AND reader_id NOT IN (
    SELECT DISTINCT reader_id FROM lendings WHERE return_date IS NULL
);

DELETE FROM readers
WHERE status = 'Inactive' AND reader_id NOT IN (
    SELECT DISTINCT reader_id FROM lendings WHERE return_date IS NULL
)
RETURNING reader_id, first_name, last_name, status;
```

![Попередня перевірка та безпечне видалення неактивного читача](../screenshots/lab03/image5.png)

---

## 📗 Рівень 2. Розширені транзакції, SAVEPOINT, тригери та блокування

### Крок 1–2. Таблиці бронювань та аудиту, складна транзакція повернення книги

Створено таблицю бронювань `reservations` (з каскадним видаленням `ON DELETE CASCADE`) та таблицю журналу змін `audit_log` зі збереженням стану рядків у форматі `JSONB`. Реалізовано складну транзакцію повернення книги, яка в межах одного блоку оновлює дату повернення в `lendings`, збільшує кількість примірників у `books` та переводить найстаріше активне бронювання у статус `'Fulfilled'`:

```sql
CREATE TABLE reservations (
    reservation_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL,
    reader_id INTEGER NOT NULL,
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expiration_date TIMESTAMP NOT NULL,
    status VARCHAR(20) DEFAULT 'Active' CHECK (status IN ('Active', 'Fulfilled', 'Cancelled', 'Expired')),
    FOREIGN KEY (book_id) REFERENCES books(book_id) ON DELETE CASCADE,
    FOREIGN KEY (reader_id) REFERENCES readers(reader_id) ON DELETE CASCADE
);

CREATE TABLE audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    record_id INTEGER NOT NULL,
    old_data JSONB,
    new_data JSONB,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    changed_by VARCHAR(100) DEFAULT CURRENT_USER
);

INSERT INTO reservations (book_id, reader_id, expiration_date)
VALUES (1, 2, CURRENT_TIMESTAMP + INTERVAL '7 days');

BEGIN;

UPDATE lendings
SET return_date = CURRENT_DATE
WHERE lending_id = 1 AND return_date IS NULL;

UPDATE books
SET available_copies = available_copies + 1
WHERE book_id = (SELECT book_id FROM lendings WHERE lending_id = 1);

UPDATE reservations
SET status = 'Fulfilled'
WHERE reservation_id = (
    SELECT reservation_id
    FROM reservations
    WHERE book_id = (SELECT book_id FROM lendings WHERE lending_id = 1)
        AND status = 'Active'
    ORDER BY reservation_date
    LIMIT 1
);

COMMIT;
```

---

### Крок 3. Частковий відкат транзакції за допомогою `SAVEPOINT`

Продемонстровано гнучке управління транзакцією при додаванні нового автора (Ольга Кобилянська) та її книги «Земля». Замість `LASTVAL()` використано `currval('authors_author_id_seq')`, оскільки після вставки в `books` функція `LASTVAL()` перемикається на послідовність `books_book_id_seq`. При спробі вставити дублікат ISBN виникла очікувана помилка унікальності `books_isbn_key`, після чого виконано частковий відкат `ROLLBACK TO SAVEPOINT after_author` і повторну вставку з коректним ISBN:

```sql
BEGIN;

INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES ('Ольга', 'Кобилянська', 1863, 'Україна');

SAVEPOINT after_author;

INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-03-4566-7', 'Земля', currval('authors_author_id_seq'), 1902, 'Роман', 3, 3);

SAVEPOINT after_book;

-- Дублікат ISBN (очікувана помилка)
INSERT INTO books (isbn, title, author_id, publication_year, genre)
VALUES ('978-966-03-4566-7', 'Інша книга', currval('authors_author_id_seq'), 1905, 'Роман');

ROLLBACK TO SAVEPOINT after_author;

INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-03-4567-4', 'Земля', currval('authors_author_id_seq'), 1902, 'Роман', 3, 3);

COMMIT;

SELECT a.author_id, a.first_name, a.last_name, b.book_id, b.isbn, b.title
FROM authors a
JOIN books b ON a.author_id = b.author_id
WHERE a.last_name = 'Кобилянська';
```

![Використання SAVEPOINT та ROLLBACK TO SAVEPOINT при дублікаті ISBN](../screenshots/lab03/image6.png)

---

### Крок 4. Каскадні операції (`ON DELETE CASCADE`)

Створено тестового автора, тестову книгу (`book_id = 13`) та пов'язане бронювання (`reservation_id = 2`). Після видалення запису з таблиці `books` залежний запис у таблиці `reservations` автоматично видалився завдяки правилу `ON DELETE CASCADE`:

```sql
BEGIN;

INSERT INTO authors (first_name, last_name, birth_year, country)
VALUES ('Тестовий', 'Автор', 1900, 'Україна');

INSERT INTO books (isbn, title, author_id, publication_year, genre, total_copies, available_copies)
VALUES ('978-966-00-0000-0', 'Тестова книга', currval('authors_author_id_seq'), 2000, 'Тест', 1, 0);

INSERT INTO reservations (book_id, reader_id, expiration_date)
VALUES (currval('books_book_id_seq'), 1, CURRENT_TIMESTAMP + INTERVAL '7 days');

COMMIT;

SELECT b.book_id, b.title, r.reservation_id
FROM books b
LEFT JOIN reservations r ON b.book_id = r.book_id
WHERE b.isbn = '978-966-00-0000-0';

DELETE FROM books WHERE isbn = '978-966-00-0000-0';

SELECT * FROM reservations WHERE book_id NOT IN (SELECT book_id FROM books);
```

![Демонстрація каскадного видалення бронювань при видаленні книги](../screenshots/lab03/image7.png)

---

### Крок 5. Тригери для автоматичного аудиту змін

Реалізовано тригерну функцію `log_books_changes()` та тригер `books_audit_trigger` (`AFTER INSERT OR UPDATE OR DELETE ON books`), які фіксують кожну зміну таблиці `books` у `audit_log` у форматі `JSONB`:

```sql
CREATE OR REPLACE FUNCTION log_books_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_data)
        VALUES ('books', 'INSERT', NEW.book_id, row_to_json(NEW)::jsonb);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data, new_data)
        VALUES ('books', 'UPDATE', NEW.book_id, row_to_json(OLD)::jsonb, row_to_json(NEW)::jsonb);
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_data)
        VALUES ('books', 'DELETE', OLD.book_id, row_to_json(OLD)::jsonb);
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER books_audit_trigger
AFTER INSERT OR UPDATE OR DELETE ON books
FOR EACH ROW
EXECUTE FUNCTION log_books_changes();

UPDATE books SET available_copies = available_copies + 1 WHERE book_id = 1;

SELECT log_id, operation, record_id,
      new_data->>'title' AS title,
      old_data->>'available_copies' AS old_copies,
      new_data->>'available_copies' AS new_copies,
      changed_at
FROM audit_log
WHERE table_name = 'books'
ORDER BY changed_at DESC;
```

![Робота тригера аудиту змін у таблиці books](../screenshots/lab03/image8.png)

---

### Крок 6. Песимістичне блокування записів (`SELECT ... FOR UPDATE`)

У двох паралельних сесіях `psql` продемонстровано роботу рядкового блокування `FOR UPDATE`. Перша транзакція захопила рядок `book_id = 1` (коли `available_copies = 8`), утримувала блокування протягом 8 секунд (`pg_sleep(8)`), зменшила значення до `7` і зафіксувала зміни. Друга транзакція автоматично очікувала звільнення блокування, прочитала актуальне значення `7` і зменшила його до `6` без виникнення аномалії втраченого оновлення (*Lost Update*):

```sql
-- Сесія 1
BEGIN;
SELECT book_id, title, available_copies FROM books WHERE book_id = 1 FOR UPDATE;
SELECT pg_sleep(8);
UPDATE books SET available_copies = available_copies - 1 WHERE book_id = 1;
COMMIT;

-- Сесія 2 (паралельно)
BEGIN;
SELECT book_id, title, available_copies FROM books WHERE book_id = 1 FOR UPDATE;
UPDATE books SET available_copies = available_copies - 1 WHERE book_id = 1;
COMMIT;
```

![Паралельне виконання двох транзакцій із блокуванням рядка FOR UPDATE](../screenshots/lab03/image9.png)

---

## 📙 Рівень 3. Версіонування, відкладені операції, ролі, бекапи та звітність

### Крок 1–3. Система версіонування, відкладені операції та збережена функція бізнес-логіки

1. **Версіонування (`books_versions`):** створено таблицю історичних станів книг із полями `valid_from` / `valid_to`, тригер `book_versioning_trigger` та функцію `get_book_version(p_book_id, p_date)` для отримання стану запису на довільний момент часу.
2. **Відкладені операції (`scheduled_operations`):** створено чергу запланованих завдань із JSON-параметрами та функцію `execute_scheduled_operations()`, яка обробляє завдання з терміном `scheduled_for <= CURRENT_TIMESTAMP` та перехоплює помилки у блок `EXCEPTION`.
3. **Складна бізнес-логіка (`extend_lending`):** створено функцію продовження терміну видачі, яка перевіряє існування видачі, статус читача (`Blocked`), наявність прострочених книг (`due_date < CURRENT_DATE AND return_date IS NULL`) і лише після цього продовжує `due_date`.

```sql
-- Виконання запланованої операції блокування читача
INSERT INTO scheduled_operations (operation_type, target_table, operation_data, scheduled_for)
VALUES (
    'BLOCK_READER',
    'readers',
    '{"reader_id": 4}'::jsonb,
    CURRENT_TIMESTAMP - INTERVAL '1 minute'
);

SELECT execute_scheduled_operations() AS executed_count;

-- Продовження терміну видачі на 14 днів
SELECT * FROM extend_lending(1, 14);
```

![Створення та запуск відкладених операцій у scheduled_operations](../screenshots/lab03/image10.png)

![Робота збереженої функції бізнес-логіки extend_lending](../screenshots/lab03/image11.png)

---

### Крок 4. Система ролей та розмежування прав доступу

Створено групові ролі `librarian_read` (лише читання), `librarian_write` (модифікація книг, видач, бронювань і запис у таблиці тригерів `books_versions`, `audit_log`) та `library_admin` (повні привілеї), а також користувачів `librarian1`, `librarian2` і `admin1`:

```sql
CREATE ROLE librarian_read;
CREATE ROLE librarian_write;
CREATE ROLE library_admin;

GRANT SELECT ON ALL TABLES IN SCHEMA public TO librarian_read;
GRANT SELECT, INSERT, UPDATE ON books, lendings, reservations TO librarian_write;
GRANT SELECT, INSERT, UPDATE ON books_versions, audit_log TO librarian_write;
GRANT DELETE ON reservations TO librarian_write;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO librarian_write;

GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO library_admin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO library_admin;

CREATE USER librarian1 WITH PASSWORD 'secure_password1';
CREATE USER librarian2 WITH PASSWORD 'secure_password2';
CREATE USER admin1 WITH PASSWORD 'admin_password';

GRANT librarian_read TO librarian1;
GRANT librarian_write TO librarian2;
GRANT library_admin TO admin1;
```

Під час тестування виявлено важливу особливість PostgreSQL: оскільки тригери аудиту та версіонування виконуються з правами користувача, який викликав DML-операцію, ролі `librarian_write` необхідно явно надати привілеї `INSERT`/`UPDATE` на службові таблиці `books_versions` та `audit_log`. Після донадання прав перевірка через `SET ROLE` підтвердила коректне розмежування: `librarian1` має доступ лише до `SELECT`, а `librarian2` успішно оновлює `books`, але отримує відмову при спробі видалити запис із `authors`.

![Налаштування групових ролей та виявлення залежності тригерів від прав доступу](../screenshots/lab03/image12.png)

![Фінальна перевірка розмежування прав доступу для librarian1 та librarian2](../screenshots/lab03/image12_2.png)

---

### Крок 5. Контрольні точки та відновлення даних (`create_backup_point` / `restore_from_backup`)

Реалізовано таблицю знімків `backup_points`, функцію створення повного JSONB-знімка критичних таблиць `create_backup_point()` та функцію відновлення `restore_from_backup()`, яка в межах транзакції очищує таблиці з урахуванням каскадів, завантажує дані через `jsonb_populate_record` у правильному порядку зовнішніх ключів і синхронізує послідовності `SERIAL`:

```sql
SELECT create_backup_point('Before major update', 'Snapshot before test');
SELECT backup_id, backup_name, backup_timestamp FROM backup_points;
```

![Створення контрольної точки резервного копіювання у backup_points](../screenshots/lab03/image13.png)

---

### Крок 6. Представлення та аналітичний звіт історії змін

Створено представлення `books_change_history` для людиночитабельного відображення змін кількості примірників та функцію `get_changes_report(p_start_date, p_end_date)` для агрегації статистики `INSERT` / `UPDATE` / `DELETE` за днями:

```sql
SELECT * FROM books_change_history LIMIT 10;
SELECT * FROM get_changes_report(CURRENT_DATE - INTERVAL '30 days');
```

![Перегляд історії змін через представлення books_change_history та звіт get_changes_report](../screenshots/lab03/image14.png)

---

## ❓ Відповіді на контрольні запитання

1. **У чому полягає різниця між операторами `INSERT`, `UPDATE` та `DELETE`? Які обмеження необхідно враховувати при їх використанні?**
   * `INSERT` додає нові рядки до таблиці; необхідно враховувати обмеження `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `CHECK` та наявність батьківських ключів для `FOREIGN KEY`.
   * `UPDATE` змінює значення полів у вже існуючих рядках; при цьому знову перевіряються всі обмеження цілісності (`CHECK`, `UNIQUE`, `FOREIGN KEY`) та спрацьовують відповідні `UPDATE`-тригери.
   * `DELETE` видаляє рядки з таблиці; необхідно враховувати правила посилальної цілісності (`ON DELETE RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`) у дочірніх таблицях.

2. **Чому використання умови `WHERE` є критично важливим в операціях `UPDATE` та `DELETE`? Які наслідки можуть бути від її пропуску?**
   * Без умови `WHERE` оператори `UPDATE` та `DELETE` застосовуються до **всіх без винятку рядків таблиці**. Пропуск `WHERE` призводить до масового перезапису даних однаковими значеннями або повного видалення вмісту таблиці (і залежних таблиць при `ON DELETE CASCADE`).

3. **Що таке транзакція та які властивості ACID вона забезпечує? Поясніть кожну властивість на конкретному прикладі.**
   * Транзакція — це неподільна логічна одиниця роботи з БД.
   * **Atomicity (Атомарність):** усі операції виконуються разом або жодна (при видачі книги або створюється запис у `lendings` і зменшується `available_copies`, або при збої відкочуються обидві зміни).
   * **Consistency (Консистентність):** транзакція переводить БД з одного валідного стану в інший без порушення правил (`available_copies` не може стати від'ємним або перевищити `total_copies`).
   * **Isolation (Ізольованість):** паралельні транзакції не спотворюють проміжні результати одна одної (двоє бібліотекарів не видадуть останній примірник книги одночасно двом різним читачам).
   * **Durability (Довговічність):** після успішного `COMMIT` зміни зберігаються на диску навіть у разі збою живлення або перезапуску сервера.

4. **Яка різниця між командами `COMMIT` та `ROLLBACK`? У яких ситуаціях використовується кожна з них?**
   * `COMMIT` остаточно фіксує всі зміни поточної транзакції в базі даних і робить їх видимими іншим транзакціям. Використовується після успішного завершення всіх кроків бізнес-операції.
   * `ROLLBACK` скасовує всі незафіксовані зміни поточної транзакції та повертає БД до стану на момент `BEGIN`. Використовується при виникненні помилок, порушенні обмежень або примусовому скасуванні операції.

5. **Що таке точки збереження `SAVEPOINT` і як вони дозволяють керувати транзакціями більш гнучко порівняно з простим `ROLLBACK`?**
   * `SAVEPOINT` створює проміжну мітку всередині транзакції. Команда `ROLLBACK TO SAVEPOINT <ім'я>` скасовує лише операції, виконані після цієї мітки, зберігаючи попередні успішні кроки та залишаючи транзакцію активною для подальшої роботи (на відміну від звичайного `ROLLBACK`, який скасовує і закриває всю транзакцію).

6. **Які типи обмежень цілісності ви знаєте? Як кожен з них допомагає підтримувати коректність даних у базі?**
   * `PRIMARY KEY` — унікально ідентифікує кожен запис і забороняє `NULL`.
   * `FOREIGN KEY` — гарантує посилальну цілісність між батьківською та дочірньою таблицями.
   * `UNIQUE` — запобігає дублюванню значень (наприклад, ISBN книги або номер читацького квитка).
   * `NOT NULL` — гарантує обов'язкову заповненість критичних полів.
   * `CHECK` — перевіряє дотримання логічних умов на рівні значень стовпців (наприклад, `available_copies <= total_copies`).

7. **Що таке каскадні операції та які варіанти їх поведінки існують при видаленні або оновленні батьківських записів?**
   * Це автоматичні дії СУБД над дочірніми записами при зміні/видаленні батьківського ключа:
     * `CASCADE` — автоматично видаляє або оновлює залежні рядки;
     * `RESTRICT` / `NO ACTION` — забороняє видалення/оновлення батьківського запису за наявності дочірніх;
     * `SET NULL` — записує `NULL` у зовнішній ключ дочірніх рядків;
     * `SET DEFAULT` — встановлює значення за замовчуванням у зовнішній ключ.

8. **Яку роль відіграють тригери в забезпеченні цілісності даних та автоматизації операцій? Наведіть приклади їх практичного застосування.**
   * Тригери автоматично виконують задану логіку до (`BEFORE`) або після (`AFTER`) операцій `INSERT`, `UPDATE`, `DELETE` незалежно від того, який застосунок підключився до БД. Практичні приклади: автоматичне логування змін в `audit_log`, ведення історії версій записів (`books_versions`), складна валідація бізнес-правил та автоматичний перерахунок залишків.

9. **Чому необхідно використовувати блокування записів при паралельному доступі? Які проблеми можуть виникнути без них?**
   * Без блокувань паралельні транзакції можуть одночасно прочитати одне й те саме старе значення і перезаписати зміни одна одної. Виникають такі проблеми, як **втрачене оновлення (*Lost Update*)**, некоректні залишки товарів/книг або стан гонитви (*Race Condition*). Рядкове блокування `SELECT ... FOR UPDATE` серіалізує доступ до конкретного рядка до завершення транзакції.

10. **Як рівні ізоляції транзакцій впливають на можливі аномалії при паралельному виконанні операцій? Який рівень слід обирати для різних сценаріїв?**
    * `READ UNCOMMITTED` — допускає брудне читання (у PostgreSQL працює як `READ COMMITTED`).
    * `READ COMMITTED` (за замовчуванням у PostgreSQL) — виключає *Dirty Read*, але допускає неповторюване читання та фантоми; оптимальний для більшості стандартних CRUD-операцій.
    * `REPEATABLE READ` — виключає *Dirty Read*, *Non-Repeatable Read* та фантоми (у PostgreSQL); підходить для формування узгоджених фінансових та аналітичних звітів.
    * `SERIALIZABLE` — повна ізоляція, еквівалентна послідовному виконанню; застосовується для критичних фінансових або облікових транзакцій зі складною взаємозалежністю даних (потребує обробки помилок серіалізації з повторним запуском транзакції).

---

## ✅ Висновки

У ході виконання лабораторної роботи №3 було розгорнуто СУБД PostgreSQL 17 у Docker-контейнері та спроєктовано реляційну базу даних бібліотеки `library_lab3` з повним набором обмежень цілісності (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`). Реалізовано всі три рівні завдань: від базових безпечних операцій `INSERT`, `UPDATE`, `DELETE` і простих транзакцій з `COMMIT` / `ROLLBACK` до складних транзакцій із `SAVEPOINT`, каскадним видаленням, автоматичним аудитом і версіонуванням через тригери, рядковим блокуванням `FOR UPDATE`, чергою відкладених операцій, збереженими процедурами бізнес-логіки, рольовим розмежуванням прав та системою контрольних точок відновлення.

**Самооцінка:** 5 (Відмінно)

**Обґрунтування:** Виконано завдання всіх трьох рівнів складності з урахуванням бізнес-логіки роботи бібліотеки, реалізовано безпечні операції модифікації даних, транзакції з `COMMIT`, `ROLLBACK` та точками збереження `SAVEPOINT`, каскадні зв'язки, тригери аудиту та версіонування записів, блокування при паралельному доступі (`FOR UPDATE`), відкладені операції, збережені процедури, розмежування прав доступу між ролями та механізм відновлення з контрольних точок; прокоментовано ключові частини SQL-коду та додано скріншоти виконання кожного етапу роботи.