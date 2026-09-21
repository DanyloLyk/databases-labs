# Лабораторна робота 1. Робота з СУБД PostgreSQL та основи SQL

## Загальна інформація

**Здобувач освіти:** Лукащук Данило Миколайович 
**Група:** ІПЗ-33
**Обраний рівень складності:** 3 (Високий рівень)

---

## Виконання завдань

### Дослідження структури бази даних

```sql
-- Запит для отримання списку таблиць
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;

```

**Результат:** Отримано перелік таблиць навчальної бази даних: categories, customers, employees, order_items, orders, products, regions, suppliers.

Скріншот

![ScreenShot](../screenshots/lab01/image5.png)

---

## Рівень 1

### 1.1. Отримати всі записи з таблиці customers

```sql
SELECT * FROM customers;

```

**Результат:** Виведено повний перелік усіх зареєстрованих клієнтів із контактними даними та типом контрагента.

Скріншот

![ScreenShot](../screenshots/lab01/image.png)

### 1.2. Вивести тільки назви товарів і їхні ціни з таблиці products

```sql
SELECT product_name, unit_price FROM products;

```

Скріншот

![ScreenShot](../screenshots/lab01/image1.png)

**Результат:** Отримано проекцію стовпців назви товару та його роздрібної вартості без зайвих технічних полів.

### 1.3. Показати контактні дані всіх співробітників

```sql
SELECT first_name, last_name, phone, email FROM employees;

```

Скріншот

![ScreenShot](../screenshots/lab01/image6.png)


**Результат:** Згенеровано контактний довідник персоналу (ім'я, прізвище, номер телефону, email).

### 1.4. Знайти всіх клієнтів з міста Київ

```sql
SELECT * FROM customers WHERE city = 'Київ';

```

**Результат:** Відфільтровано вибірку клієнтів, де значення міста суворо відповідає "Київ".

Скріншот

![ScreenShot](../screenshots/lab01/image7.png)

### 1.5. Вивести товари, які коштують більше 25000 грн

```sql
SELECT * FROM products WHERE unit_price > 25000;

```

**Результат:** Отримано перелік преміальних товарів із вартістю понад 25 000 грн.

Скріншот

![ScreenShot](../screenshots/lab01/image8.png)

### 1.6. Показати всі замовлення зі статусом 'delivered'

```sql
SELECT * FROM orders WHERE order_status = 'delivered';

```

**Результат:** Відображено успішно виконані та доставлені замовлення.

Скріншот

![ScreenShot](../screenshots/lab01/image9.png)

### 1.7. Знайти співробітників відділу продажів

```sql
SELECT * FROM employees WHERE title ILIKE '%продаж%';

```

**Результат:** Знайдено співробітників, у назві посади яких зустрічається корінь "продаж".

Скріншот

![ScreenShot](../screenshots/lab01/image10.png)

### 1.8. Відсортувати товари за зростанням ціни

```sql
SELECT * FROM products ORDER BY unit_price ASC;

```

**Результат:** Каталог товарів впорядковано від найдешевшого до найдорожчого.

Скріншот

![ScreenShot](../screenshots/lab01/image2.png)

### 1.9. Показати клієнтів в алфавітному порядку за ім'ям

```sql
SELECT * FROM customers ORDER BY contact_name ASC;

```

**Результат:** Список клієнтів відсортовано за абеткою згідно з контактною особою.

Скріншот

![ScreenShot](../screenshots/lab01/image3.png)

### 1.10. Вивести замовлення від найновіших до найстаріших

```sql
SELECT * FROM orders ORDER BY order_date DESC;

```

**Результат:** Хронологічний реєстр замовлень у зворотному порядку дат створення.

Скріншот

![ScreenShot](../screenshots/lab01/image4.png)

### 1.11. Показати перші 10 найдорожчих товарів

```sql
SELECT * FROM products ORDER BY unit_price DESC LIMIT 10;

```

**Результат:** Топ-10 позицій асортименту з найвищою ціною.

Скріншот

![ScreenShot](../screenshots/lab01/image11.png)

### 1.12. Вивести 5 останніх замовлень за датою

```sql
SELECT * FROM orders ORDER BY order_date DESC LIMIT 5;

```

**Результат:** 5 найсвіжіших операцій у системі.

Скріншот

![ScreenShot](../screenshots/lab01/image12.png)

### 1.13. Отримати перших 8 клієнтів в алфавітному порядку

```sql
SELECT * FROM customers ORDER BY contact_name ASC LIMIT 8;

```

**Результат:** Початковий зріз із 8 записів клієнтів в алфавітному впорядкуванні.

Скріншот

![ScreenShot](../screenshots/lab01/image13.png)

---

## Рівень 2

### 2.1. Клієнти, чиї імена починаються на "Іван"

```sql
SELECT * FROM customers WHERE contact_name ILIKE 'Іван%';

```

**Результат:** Знайдено записи контактних осіб з іменем Іван.

Скріншот

![ScreenShot](../screenshots/lab01/image14.png)

### 2.2. Товари зі словом "phone" або "телефон"

```sql
SELECT * FROM products 
WHERE product_name ILIKE '%phone%' OR product_name ILIKE '%телефон%';

```

**Результат:** Вибірка мобільних пристроїв за ключовими входженнями слів двома мовами.

Скріншот

![ScreenShot](../screenshots/lab01/image15.png)

### 2.3. Власні запити з LIKE (пошук за зразками)

```sql
-- 1) Працівники з прізвищем на 'ко' (пошук за закінченням)
SELECT 'Прізвище (%ко)' AS search, first_name || ' ' || last_name AS result
FROM employees 
WHERE last_name ILIKE '%ко'

UNION ALL

-- 2) Клієнти з доменом Gmail (пошук за входженням домену)
SELECT 'Пошта (%@gmail.com)' AS search, contact_name || ' (' || email || ')'
FROM customers 
WHERE email ILIKE '%@gmail.com'

UNION ALL

-- 3) Товари бренду Samsung (пошук входження по всій назві)
SELECT 'Бренд (%Samsung%)' AS search, product_name || ' — ' || unit_price || ' грн'
FROM products 
WHERE product_name ILIKE '%Samsung%';

```

**Результат:** За допомогою конструкції `UNION ALL` в єдиній результуючій вибірці продемонстровано роботу оператора `ILIKE` для різних шаблонів пошуку: закінчення рядка (`%ко`), поштового домену (`%@gmail.com`) та входження підрядка в назву товару (`%Samsung%`).

Скріншот

![ScreenShot](../screenshots/lab01/image16.png)

### 2.4. Товари дорожчі за 15000 грн і дешевші за 50000 грн

```sql
SELECT product_id, product_name, unit_price, units_in_stock 
FROM products 
WHERE unit_price > 15000 AND unit_price < 50000;
```

**Результат:** Відібрано асортимент середнього сегмента із суворими межами вартості.

Скріншот

![ScreenShot](../screenshots/lab01/image17.png)

### 2.5. Клієнти з Києва або Львова (юридичні особи)

```sql
SELECT customer_id, company_name, contact_name, city, customer_type 
FROM customers 
WHERE (city = 'Київ' OR city = 'Львів') AND customer_type = 'company';
```

**Результат:** Компанії-клієнти, локалізовані у двох ключових бізнес-регіонах.

Скріншот

![ScreenShot](../screenshots/lab01/image18.png)

### 2.6. Власні запити з логічними операторами AND, OR, NOT

```sql
-- 1) Активні товари в наявності
SELECT 'Активні в наявності' AS query_type, product_name AS main_info, units_in_stock::text AS secondary_info 
FROM products 
WHERE units_in_stock > 0 AND NOT discontinued

UNION ALL

-- 2) Замовлення в процесі або відвантажені (виключаючи скасовані)
SELECT 'Замовлення в роботі', order_id::text, order_status 
FROM orders 
WHERE (order_status = 'processing' OR order_status = 'shipped') AND NOT order_status = 'cancelled'

UNION ALL

-- 3) Фізичні особи за межами столиці
SELECT 'Фізособи поза Києвом', contact_name, city 
FROM customers 
WHERE customer_type = 'individual' AND city != 'Київ'

UNION ALL

-- 4) Працівники топ-менеджменту або дирекції
SELECT 'Керівництво', CONCAT(first_name, ' ', last_name), title 
FROM employees 
WHERE reports_to IS NULL OR title ILIKE '%директор%';
```

**Результат:** Продемонстровано коректне поєднання логічного І, логічного АБО та інверсії NOT з консолідацією результатів через UNION ALL.

Скріншот

![ScreenShot](../screenshots/lab01/image19.png)

### 2.7. Оператори IN, BETWEEN, IS NULL

```sql
-- Клієнти з міст Київ, Харків, Одеса, Дніпро
SELECT 'Клієнти міст-хабів' AS filter_type, contact_name AS name, city AS detail 
FROM customers 
WHERE city IN ('Київ', 'Харків', 'Одеса', 'Дніпро')

UNION ALL

-- Товари в діапазоні 10000 - 30000 грн
SELECT 'Товари в діапазоні цін', product_name, unit_price::text 
FROM products 
WHERE unit_price BETWEEN 10000 AND 30000;
```

**Результат:** Реалізовано фільтрацію за переліком допустимих значень та замкненим числовим діапазоном.

Скріншот

![ScreenShot](../screenshots/lab01/image20.png)

### 2.8. Власні запити для IN, BETWEEN, IS NULL / IS NOT NULL

```sql
-- 2 запити для IN
(
  SELECT 'IN (статуси замовлень)' AS test_case, order_id::text AS item_identifier, order_status AS property_value 
  FROM orders 
  WHERE order_status IN ('shipped', 'delivered')
  LIMIT 3
)

UNION ALL

(
  SELECT 'IN (категорії техніки)', product_name, category_id::text 
  FROM products 
  WHERE category_id IN (1, 2)
  LIMIT 3
)

UNION ALL

-- 2 запити для BETWEEN

(
  SELECT 'BETWEEN (період весни)', order_id::text, order_date::text 
  FROM orders 
  WHERE order_date BETWEEN '2024-04-01' AND '2024-06-30'
  LIMIT 3
)

UNION ALL

(
  SELECT 'BETWEEN (залишки 5..25)', product_name, units_in_stock::text 
  FROM products 
  WHERE units_in_stock BETWEEN 5 AND 25
  LIMIT 3
)

UNION ALL

-- 2 запити для IS NULL / IS NOT NULL
(
  SELECT 'IS NULL (ще не відвантажені)', order_id::text, 'Дата відвантаження відсутня' 
  FROM orders 
  WHERE shipped_date IS NULL
  LIMIT 3
)

UNION ALL

(
  SELECT 'IS NOT NULL (клієнти з телефонами)', contact_name, phone 
  FROM customers 
  WHERE phone IS NOT NULL
  LIMIT 3
);
```

**Результат:** Продемонстровано роботу з множинами, часовими діапазонами та перевіркою значень на NULL в єдиному результуючому наборі.

Скріншот

![ScreenShot](../screenshots/lab01/image21.png)

### 2.9. Комбінування умов (5 самостійних запитів)

```sql
-- 1) Флагмани смартфонів у діапазоні бюджету (LIKE + BETWEEN)
SELECT '1. Флагмани за ціною' AS scenario, product_name AS target_name, unit_price::text AS target_value 
FROM products 
WHERE (product_name ILIKE '%iPhone%' OR product_name ILIKE '%Galaxy%') 
  AND unit_price BETWEEN 20000 AND 60000

UNION ALL

-- 2) Корпоративні клієнти регіонів без посади контакта (IN + AND + IS NULL)
SELECT '2. Компанії без посади особи', company_name, city 
FROM customers 
WHERE city IN ('Київ', 'Дніпро', 'Львів') 
  AND customer_type = 'company' 
  AND contact_title IS NULL

UNION ALL

-- 3) Замовлення періоду літа зі статусом у черзі чи обробці (BETWEEN + IN)
SELECT '3. Замовлення літа в черзі', order_id::text, CONCAT(order_date, ' [', order_status, ']') 
FROM orders 
WHERE order_date BETWEEN '2024-06-01' AND '2024-08-31' 
  AND order_status IN ('pending', 'processing')

UNION ALL

-- 4) Дрібні аксесуари/кабелі з низькою ціною або залишком (LIKE + OR + <)
SELECT '4. Дрібні залишки аксесуарів', product_name, CONCAT('Ціна: ', unit_price, '; Залишок: ', units_in_stock) 
FROM products 
WHERE (product_name ILIKE '%кабель%' OR product_name ILIKE '%клавіатура%') 
  AND (unit_price < 1000 OR units_in_stock < 20)

UNION ALL

-- 5) B2B контрагенти на поштах Gmail (ILIKE + IN + AND)
SELECT '5. Корпоративна пошта (.ua)' AS scenario, contact_name AS target_name, email AS target_value 
FROM customers 
WHERE email ILIKE '%.ua' 
  AND city IN ('Київ', 'Харків', 'Дніпро') 
  AND customer_type = 'company'
```

**Результат:** Об'єднано різні типи складної фільтрації за допомогою UNION ALL для одночасного порівняння критеріїв.

Скріншот

![ScreenShot](../screenshots/lab01/image22.png)

### 2.10. Складне сортування та пагінація

```sql
SELECT product_id, product_name, category_id, unit_price, units_in_stock 
FROM products 
ORDER BY category_id ASC, unit_price DESC 
LIMIT 10 OFFSET 10;
```

**Результат:** Сформовано багаторівневе сортування записів за категорією та зменшенням вартості з реалізацією сторінкової пагінації (сторінка №2).

Скріншот

![ScreenShot](../screenshots/lab01/image23.png)

---

## Рівень 3

### 3.1. Складні комбінації LIKE з логічними операторами

```sql
-- Базовий зріз: Товари брендів Samsung або Apple без кабелів
(
  SELECT 'Базовий: Apple/Samsung без кабелів' AS rule_group, product_name AS entity 
  FROM products 
  WHERE (product_name ILIKE '%Samsung%' OR product_name ILIKE '%Apple%') 
    AND product_name NOT ILIKE '%кабель%'
  LIMIT 3
)

UNION ALL

-- 1) Комп'ютери Apple та геймінгу без адаптерів/кабелів
(
  SELECT '1. ПК та лептопи без шнурів', product_name 
  FROM products 
  WHERE (product_name ILIKE '%MacBook%' OR product_name ILIKE '%ROG%') 
    AND product_name NOT ILIKE '%кабель%'
  LIMIT 3
)

UNION ALL

-- 2) Корпоративні скриньки (виключаючи загальнодоступні домени gmail/ukr.net)
(
  SELECT '2. Корпоративні домени пошти', CONCAT(contact_name, ' (', email, ')') 
  FROM customers 
  WHERE email NOT ILIKE '%@gmail.com%' 
    AND email NOT ILIKE '%@ukr.net%' 
    AND email ILIKE '%@%.%'
  LIMIT 3
)

UNION ALL

-- 3) Кваліфіковані спеціалісти без керівних посад
(
  SELECT '3. Спеціалісти без директорів', CONCAT(first_name, ' ', last_name, ' - ', title) 
  FROM employees 
  WHERE (title ILIKE '%менеджер%' OR title ILIKE '%спеціаліст%') 
    AND title NOT ILIKE '%директор%'
  LIMIT 3
)

UNION ALL

-- 4) Преміальна лінійка моделей Pro/Ultra/Plus без бюджетних згадок
(
  SELECT '4. Флагманські модифікації', product_name 
  FROM products 
  WHERE (product_name ILIKE '%Pro%' OR product_name ILIKE '%Plus%') 
    AND product_name NOT ILIKE '%Redmi%'
  LIMIT 3
);
```

**Результат:** Забезпечено текстове позиціонування записів за допомогою ILIKE та логічних виключень, об'єднаних у єдиний реєстр.

Скріншот

![ScreenShot](../screenshots/lab01/image24.png)

### 3.2. Вкладені логічні умови (дужки)

```sql
-- 1) Базовий запит: дорожчі 20000 (кат. 1 або 2) АБО дешевші 5000 грн
(
  SELECT 'Товари за категоріями і ціною' AS logic_block, product_name AS subject, unit_price::text AS value 
  FROM products 
  WHERE (unit_price > 20000 AND (category_id = 1 OR category_id = 2)) OR unit_price < 5000
  LIMIT 3
)

UNION ALL

-- 2) Таргетинг: компанії великих міст або приватні клієнти інших регіонів
(
  SELECT 'Сегментація клієнтів', contact_name, CONCAT(city, ' / ', customer_type) 
  FROM customers 
  WHERE (city IN ('Київ', 'Львів') AND customer_type = 'company') 
     OR (city NOT IN ('Київ', 'Львів') AND customer_type = 'individual')
  LIMIT 3
)

UNION ALL

-- 3) Проблемна або активна логістика замовлень
(
  SELECT 'Логістичний контроль', order_id::text, CONCAT('Статус: ', order_status, '; Дата: ', order_date) 
  FROM orders 
  WHERE (order_status = 'processing' AND order_date >= '2024-08-01') 
     OR (order_status = 'pending' AND shipped_date IS NULL)
  LIMIT 3
)

UNION ALL

-- 4) Складські крайнощі: дорогий дефіцит або великий надлишок
(
  SELECT 'Складські крайнощі', product_name, CONCAT('Залишок: ', units_in_stock, '; Ціна: ', unit_price) 
  FROM products 
  WHERE (units_in_stock < 5 AND unit_price > 30000) 
     OR (units_in_stock > 30 AND unit_price < 20000)
  LIMIT 3
);
```

**Результат:** Забезпечено пріоритезацію умов за допомогою круглих дужок із консолідованим зведенням через UNION ALL.

Скріншот

![ScreenShot](../screenshots/lab01/image25.png)

### 3.3. Комплексні аналітичні запити

```sql
-- 1) Звіт активних товарів з комбінованими фільтрами
SELECT 'Акційні флагмани' AS report_type, product_name AS item_title, unit_price AS amount, units_in_stock AS stock_count 
FROM products 
WHERE NOT discontinued 
  AND units_in_stock >= 5 
  AND unit_price BETWEEN 15000 AND 60000 
  AND (product_name ILIKE '%Samsung%' OR product_name ILIKE '%Apple%') 
  AND product_name NOT ILIKE '%кабель%'

UNION ALL

-- 2) Клієнтська база B2B для розсилки (наявність телефону та пошти за межами столиці)
SELECT 'B2B Контрагенти регіонів', company_name, 0.00, customer_id 
FROM customers 
WHERE customer_type = 'company' 
  AND email IS NOT NULL 
  AND phone IS NOT NULL 
  AND city NOT IN ('Київ') 
  AND contact_name NOT ILIKE '%тест%';
```

**Результат:** Сформовано багатофакторні зрізи для складського та клієнтського менеджменту в одному уніфікованому запиті.

Скріншот

![ScreenShot](../screenshots/lab01/image26.png)

### 3.4. Дослідження даних та пошук закономірностей

```sql
-- Цінові сегменти товарів
(
  SELECT 'Ціна: Бюджет (<5000)' AS cluster_name, product_name AS item_name, unit_price::text AS value_metric 
  FROM products 
  WHERE unit_price < 5000
  LIMIT 3
)

UNION ALL

(
  SELECT 'Ціна: Мідл (5000-25000)', product_name, unit_price::text 
  FROM products 
  WHERE unit_price BETWEEN 5000 AND 25000
  LIMIT 3
)

UNION ALL

(
  SELECT 'Ціна: Преміум (>25000)', product_name, unit_price::text 
  FROM products 
  WHERE unit_price > 25000
  LIMIT 3
)

UNION ALL

-- Географічні кластери клієнтів
(
  SELECT 'Регіон: Столиця', contact_name, city 
  FROM customers 
  WHERE city = 'Київ'
  LIMIT 3
)

UNION ALL

(
  SELECT 'Регіон: Західний хаб', contact_name, city 
  FROM customers 
  WHERE city IN ('Львів', 'Івано-Франківськ')
  LIMIT 3
)

UNION ALL

(
  SELECT 'Регіон: Схід та Південь', contact_name, city 
  FROM customers 
  WHERE city IN ('Харків', 'Одеса', 'Дніпро', 'Запоріжжя')
  LIMIT 3
)

UNION ALL

-- Часові когорти замовлень
(
  SELECT 'Період: 1 квартал 2024', order_id::text, order_date::text 
  FROM orders 
  WHERE order_date BETWEEN '2024-01-01' AND '2024-03-31'
  LIMIT 3
)

UNION ALL

(
  SELECT 'Період: 2 квартал 2024', order_id::text, order_date::text 
  FROM orders 
  WHERE order_date BETWEEN '2024-04-01' AND '2024-06-30'
  LIMIT 3
)

UNION ALL

(
  SELECT 'Період: Замовлення після 15 числа', order_id::text, order_date::text 
  FROM orders 
  WHERE EXTRACT(DAY FROM order_date) >= 15
  LIMIT 3
);
```

**Результат:** Проведено структурне дослідження даних за ціновими, географічними та календарними ознаками через об'єднання підвибірок.

Скріншоти

![ScreenShot](../screenshots/lab01/image27_1.png)
![ScreenShot](../screenshots/lab01/image27_2.png)

### 3.5. Креативні запити розширеної бізнес-логіки

```sql
-- 1) Розрахунок капіталізації залишків та вартості з ПДВ
SELECT product_name, unit_price, units_in_stock, (unit_price * units_in_stock) AS total_value, ROUND(unit_price * 1.20, 2) AS price_with_vat
FROM products 
WHERE units_in_stock > 0 
ORDER BY total_value DESC 
LIMIT 10;
```

```sql
-- 2) Автоматична сегментація прайсу через вираз CASE
SELECT product_name, unit_price,
  CASE 
    WHEN unit_price < 5000 THEN 'Бюджет'
    WHEN unit_price BETWEEN 5000 AND 25000 THEN 'Стандарт'
    WHEN unit_price BETWEEN 25001 AND 50000 THEN 'Преміум'
    ELSE 'Люкс'
  END AS segment
FROM products 
ORDER BY unit_price DESC;
```

```sql
-- 3) Аудит тривалості доставки замовлень (доставка тривала 3 або більше днів)
SELECT order_id, order_date, shipped_date, (shipped_date - order_date) AS delivery_days
FROM orders 
WHERE shipped_date IS NOT NULL AND (shipped_date - order_date) >= 3;
```

```sql
-- 4) Ідентифікація мобільного оператора клієнта за кодом номера
SELECT contact_name, phone,
  CASE 
    WHEN phone LIKE '+38067%' OR phone LIKE '+38068%' OR phone LIKE '+38096%' OR phone LIKE '+38097%' OR phone LIKE '+38098%' THEN 'Kyivstar'
    WHEN phone LIKE '+38050%' OR phone LIKE '+38066%' OR phone LIKE '+38095%' OR phone LIKE '+38099%' THEN 'Vodafone'
    WHEN phone LIKE '+38063%' OR phone LIKE '+38073%' OR phone LIKE '+38093%' THEN 'lifecell'
    ELSE 'Міський / Фіксований'
  END AS telecom_operator
FROM customers 
WHERE phone IS NOT NULL;
```

```sql
-- 5) Оцінка стану складських залишків щодо вартості
SELECT product_name, unit_price, units_in_stock,
  CASE 
    WHEN units_in_stock = 0 THEN 'Немає на складі'
    WHEN units_in_stock < 8 AND unit_price > 25000 THEN 'Критичний дорогий дефіцит'
    WHEN units_in_stock > 30 THEN 'Надлишковий запас'
    ELSE 'Оптимальний залишок'
  END AS stock_state
FROM products 
ORDER BY units_in_stock DESC;
```

**Результат:** Продемонстровано застосування математичних обчислень у SELECT, конструкцій `CASE ... WHEN` та операцій з датами для поглибленої аналітики магазину «ТехноМарт».

Скріншоти

![ScreenShot](../screenshots/lab01/image28_1.png)

![ScreenShot](../screenshots/lab01/image28_2.png)

![ScreenShot](../screenshots/lab01/image28_3.png)

![ScreenShot](../screenshots/lab01/image28_4.png)

![ScreenShot](../screenshots/lab01/image28_5.png)

---

## Висновки

Під час виконання лабораторної роботи було всебічно опановано практичні аспекти роботи з реляційними базами даних у СУБД **PostgreSQL** за допомогою хмарної платформи **Supabase**. Основний фокус зосереджено на декларативній підмножині **DQL (Data Query Language)**, зокрема глибокому вивченні конструкції `SELECT` та алгоритмічного порядку виконання її складових частин (`FROM` $\rightarrow$ `WHERE` $\rightarrow$ `SELECT` $\rightarrow$ `ORDER BY` $\rightarrow$ `LIMIT`).

У ході дослідження навчальної бази даних інтернет-магазину «ТехноМарт» виконано наступні ключові завдання:

* **Базова вибірка та проекція:** відпрацьовано вилучення окремих атрибутів, фільтрацію дублікатів та оптимізацію мережевого навантаження шляхом відмови від надлишкового `SELECT *`.


* **Багатофакторна фільтрація:** реалізовано прості й комбіновані предикати з операторами порівняння, перевірки діапазонів (`BETWEEN`), входження в множину (`IN`) та коректної тризначної логіки обробки невизначених значень (`IS NULL` / `IS NOT NULL`). Окрему увагу приділено пріоритетам операторів `AND`/`OR` із застосуванням дужок для контролю булевої логіки.


* **Пошук за патернами:** продемонстровано відмінності між операторами `LIKE` та регістронезалежним `ILIKE`, реалізовано шаблони за допомогою вайлдкардів `%` та `_`.


* **Керування потоком результатів:** налаштовано багаторівневе сортування (`ORDER BY` за декількома стовпцями з різними напрямками `ASC`/`DESC`), а також розраховано коректне зміщення рядків (`OFFSET`) у поєднанні з обмеженням кількості (`LIMIT`) для забезпечення детермінованої сторінкової пагінації.


* **Аналітика та трансформація даних:** успішно інтегровано вертикальне склеювання підвибірок через `UNION ALL` з індивідуальними лімітами, а також впроваджено конструкції `CASE ... WHEN` для обчислення динамічних бізнес-метрик, капіталізації товарних залишків, розрахунку податкових нарахувань (ПДВ) та аудиту логістичних інтервалів.

Отримані практичні навички формують фундаментальну базу для подальшого вивчення реляційної алгебри, оптимізації індексів, проектування нормалізованих схем та розробки багатотабличних запитів із застосуванням операцій `JOIN`.

**Самооцінка:** 5 (Відмінно)

**Обґрунтування:** Повністю та бездоганно виконано програму всіх трьох рівнів складності (включно з аналітичними та нестандартними самостійними запитами Рівня 3). Запити оптимізовані, повністю відповідають схемі даних «ТехноМарт», прокоментовані з точки зору бізнес-логіки та підтверджені наочними скріншотами виконання в середовищі Supabase.
