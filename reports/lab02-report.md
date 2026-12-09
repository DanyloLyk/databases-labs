# Лабораторна робота №2. Створення складних SQL-запитів

## Загальна інформація

**Здобувач освіти:** Лукащук Данило Миколайович  
**Група:** ІПЗ-32  
**Обраний рівень складності:** 3 (Високий рівень)  
**СУБД та середовище виконання:** PostgreSQL 15+ (хмарна платформа Supabase)  
**Навчальна база даних:** Інтернет-магазин електроніки «ТехноМарт» (`technomart`)

---

## Виконання завдань

### Рівень 1

#### 1. З'єднання таблиць

**Завдання 1.1:** `INNER JOIN` — список товарів з категоріями та постачальниками

```sql
SELECT 
    p.product_id AS "ID",
    p.product_name AS "Найменування товару",
    c.category_name AS "Категорія",
    s.company_name AS "Постачальник",
    s.city AS "Місто постачальника",
    p.unit_price AS "Ціна за од. (грн)",
    p.units_in_stock AS "Залишок (шт)",
    -- Розрахунок повної капіталізації складського залишку по позиції
    (p.unit_price * p.units_in_stock) AS "Вартість партії (грн)"
FROM products p
-- З'єднуємо довідники категорій та постачальників за зовнішніми ключами
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
-- Відсіюємо товари, зняті з виробництва
WHERE p.discontinued = FALSE
ORDER BY c.category_name ASC, p.unit_price DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image1.png)

**Пояснення та бізнес-логіка:** Запит об'єднує три нормалізовані таблиці (`products`, `categories`, `suppliers`) за первинними та зовнішніми ключами (`category_id`, `supplier_id`) за допомогою внутрішнього з'єднання `INNER JOIN`. У вибірку потрапляють лише товари, де є відповідність в обох довідниках та які ще не зняті з виробництва (`discontinued = FALSE`). З точки зору бізнес-логіки це актуальний прайс-лист для відділу продажів і закупівель із розрахунком повної вартості складської партії кожної позиції.

---

**Завдання 1.2:** `LEFT JOIN` — клієнти з кількістю замовлень

```sql
SELECT 
    c.customer_id AS "ID клієнта",
    c.contact_name AS "Контактна особа",
    -- Для фізосіб company_name дорівнює NULL, замінюємо на зрозумілу мітку
    COALESCE(c.company_name, 'Приватний клієнт (B2C)') AS "Компанія / Сегмент",
    COALESCE(r.region_name, 'Регіон не вказано') AS "Область",
    -- Рахуємо саме o.order_id, щоб для клієнтів без замовлень отримати 0, а не 1
    COUNT(o.order_id) AS "Кількість замовлень",
    COALESCE(SUM(o.freight), 0.00) AS "Витрати на доставку (грн)",
    -- Сегментація клієнтів за рівнем купівельної активності
    CASE 
        WHEN COUNT(o.order_id) = 0 THEN 'Потребує реактивації'
        WHEN COUNT(o.order_id) >= 3 THEN 'Постійний клієнт'
        ELSE 'Базова активність'
    END AS "Статус лояльності"
FROM customers c
-- LEFT JOIN зберігає всіх клієнтів, навіть якщо у них ще немає записів в orders
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id = r.region_id
GROUP BY c.customer_id, c.contact_name, c.company_name, r.region_name
ORDER BY "Кількість замовлень" DESC, c.contact_name ASC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image2.png)

**Пояснення та різниця між `INNER JOIN` і `LEFT JOIN`:** Якби тут використати `INNER JOIN` між `customers` та `orders`, клієнти, які ще не оформили жодного замовлення, зникли б із результату. Натомість `LEFT JOIN` гарантовано зберігає **всі** записи з лівої таблиці (`customers`), підставляючи `NULL` у поля таблиці `orders` там, де замовлень немає. Підрахунок `COUNT(o.order_id)` ігнорує `NULL` та повертає `0`, а `COALESCE` замінює невизначені значення на зрозумілі мітки та нулі. Для бізнесу це готовий зріз для виявлення «сплячих» клієнтів та запуску реактиваційних кампаній.

---

**Завдання 1.3:** Множинне з'єднання — детальна інформація про замовлення

```sql
SELECT 
    o.order_id AS "№ Замовлення",
    o.order_date AS "Дата",
    o.order_status AS "Статус",
    cu.contact_name AS "Покупець",
    CONCAT(e.first_name, ' ', e.last_name) AS "Менеджер",
    cat.category_name AS "Категорія",
    p.product_name AS "Товар",
    oi.quantity AS "К-сть",
    oi.unit_price AS "Ціна (грн)",
    ROUND(oi.discount * 100, 0) AS "Знижка (%)",
    -- Фінальна вартість позиції з урахуванням відсоткової знижки
    ROUND(oi.quantity * oi.unit_price * (1 - oi.discount), 2) AS "Сума позиції (грн)"
FROM orders o
-- Поетапно приєднуємо клієнта, менеджера, позиції чеку, товари та їхні категорії
INNER JOIN customers cu ON o.customer_id = cu.customer_id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id
INNER JOIN categories cat ON p.category_id = cat.category_id
ORDER BY o.order_date DESC, o.order_id DESC, "Сума позиції (грн)" DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image3.png)

**Аналіз складності та послідовність з'єднань:** Послідовність з'єднань починається від таблиці фактів `orders` до клієнтів (`customers`), співробітників (`employees`), товарних позицій (`order_items`), самих товарів (`products`) та їхніх категорій (`categories`). Це дозволяє відтворити повну фінансову накладну по кожній позиції чеку з урахуванням знижки. Алгоритмічна складність запиту становить $O(K \log K)$, де $K$ — кількість рядків у деталізації `order_items` (за рахунок з'єднань за індексованими ключами та фінального сортування `ORDER BY`).

---

#### 2. Агрегатні функції

**Завдання 2.1:** Статистика товарів за категоріями

```sql
SELECT 
    c.category_name AS "Категорія",
    COUNT(p.product_id) AS "Кількість моделей",
    -- Використовуємо COALESCE, щоб для порожніх категорій виводився 0 замість NULL
    COALESCE(SUM(p.units_in_stock), 0) AS "Залишок на складі (шт)",
    ROUND(COALESCE(AVG(p.unit_price), 0), 2) AS "Середня ціна (грн)",
    COALESCE(MIN(p.unit_price), 0) AS "Мін. ціна (грн)",
    COALESCE(MAX(p.unit_price), 0) AS "Макс. ціна (грн)",
    COALESCE(SUM(p.unit_price * p.units_in_stock), 0) AS "Капіталізація складу (грн)"
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY "Капіталізація складу (грн)" DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image4.png)

**Пояснення та бізнес-логіка:** Запит обчислює базові статистичні показники (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) у розрізі кожної категорії товарів. Використання `LEFT JOIN` разом із `COALESCE` дозволяє коректно відобразити категорії без товарів із нульовими показниками. Бізнес-цінність запиту полягає в оцінці цінового розкиду, наявних залишків та загальної суми заморожених на складі коштів по кожному товарному напряму.

---

**Завдання 2.2:** Продажі за регіонами з використанням `HAVING`

```sql
SELECT 
    r.region_name AS "Регіон доставки",
    -- COUNT(DISTINCT ...) запобігає дублюванню замовлень із кількома товарами в чеку
    COUNT(DISTINCT o.order_id) AS "Доставлених замовлень",
    SUM(oi.quantity) AS "Продано одиниць (шт)",
    ROUND(SUM(oi.quantity * oi.unit_price * (1 - oi.discount)), 2) AS "Чиста виручка (грн)",
    ROUND(AVG(oi.quantity * oi.unit_price * (1 - oi.discount)), 2) AS "Середній чек позиції (грн)"
FROM orders o
INNER JOIN regions r ON o.ship_region_id = r.region_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
-- WHERE фільтрує окремі рядки ДО етапу групування (беремо лише виконані замовлення)
WHERE o.order_status = 'delivered'
GROUP BY r.region_id, r.region_name
-- HAVING фільтрує вже сформовані групи за агрегованою сумою продажів
HAVING SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) > 30000
ORDER BY "Чиста виручка (грн)" DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image5.png)

**Пояснення та бізнес-логіка:** Умова `WHERE o.order_status = 'delivered'` відсікає скасовані та незвершені замовлення *до* групування, а `HAVING SUM(...) > 30000` відбирає лише ті регіони, де чиста виручка перевищує 30 000 грн *після* агрегації. Конструкція `COUNT(DISTINCT o.order_id)` гарантує точний підрахунок замовлень, навіть якщо в одному замовленні було кілька товарних позицій. Це допомагає бізнесу визначити пріоритетні регіони для логістики та розвитку.

---

**Завдання 2.3:** Постачальники з кількістю товарів більше 2

```sql
SELECT 
    s.company_name AS "Компанія-постачальник",
    s.contact_name AS "Контактна особа",
    s.city AS "Місто",
    COUNT(p.product_id) AS "Найменувань товару",
    SUM(p.units_in_stock) AS "Загальний запас (шт)",
    ROUND(AVG(p.unit_price), 2) AS "Середня ціна товару (грн)"
FROM suppliers s
INNER JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name, s.contact_name, s.city
-- Відбираємо тільки тих постачальників, які забезпечують більше 2 позицій каталогу
HAVING COUNT(p.product_id) > 2
ORDER BY "Найменувань товару" DESC, "Середня ціна товару (грн)" DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image6.png)

**Пояснення та бізнес-логіка:** Запит групує товари за постачальниками та застосовує `HAVING COUNT(p.product_id) > 2` для виділення ключових партнерів, які постачають 3 і більше найменувань продукції. З бізнес-погляду це дозволяє відділу закупівель сфокусуватися на стратегічних постачальниках при узгодженні оптових знижок та умов постачання.

---

#### 3. Базові підзапити

**Завдання 3.1:** Товари з ціною вище середньої по категорії

```sql
SELECT 
    c.category_name AS "Категорія",
    p.product_name AS "Найменування товару",
    p.unit_price AS "Ціна товару (грн)",
    -- Скалярний корельований підзапит для виведення середньої ціни в категорії
    ROUND((
        SELECT AVG(p2.unit_price)
        FROM products p2
        WHERE p2.category_id = p.category_id
    ), 2) AS "Середня по категорії (грн)",
    -- Розрахунок абсолютного відхилення ціни товару від середньої по категорії
    ROUND(p.unit_price - (
        SELECT AVG(p2.unit_price)
        FROM products p2
        WHERE p2.category_id = p.category_id
    ), 2) AS "Різниця із середньою (грн)"
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
-- Порівнюємо ціну поточного товару із середнім значенням саме його категорії
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY c.category_name ASC, p.unit_price DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image7.png)

**Пояснення та бізнес-логіка:** Використано корельований скалярний підзапит, який для кожного рядка зовнішнього запиту обчислює середню ціну в межах відповідної категорії (`p2.category_id = p.category_id`). Це дає змогу відібрати товари вище середньокатегорійного рівня та одразу побачити розмір цінової надбавки — зручно для формування вітрини флагманських моделей на сайті.

---

**Завдання 3.2:** Клієнти з замовленнями у 2024 році (`IN`) та VIP-клієнти (`EXISTS`)

```sql
SELECT 
    customer_id AS "ID клієнта",
    contact_name AS "Контактна особа",
    customer_type AS "Тип клієнта",
    city AS "Місто",
    email AS "Електронна пошта"
FROM customers
WHERE customer_id IN (
    -- Отримуємо список унікальних ID клієнтів за 2024 рік (IS NOT NULL захищає логіку IN)
    SELECT DISTINCT o.customer_id
    FROM orders o
    WHERE o.order_date >= '2024-01-01' 
      AND o.order_date <= '2024-12-31'
      AND o.customer_id IS NOT NULL
)
ORDER BY contact_name ASC;
```

**Результат виконання (`IN`):**

![ScreenShot](../screenshots/lab02/image9.png)

Додатково реалізовано перевірку через корельований підзапит з оператором `EXISTS` для пошуку клієнтів із великими замовленнями (понад 40 000 грн):

```sql
SELECT 
    c.customer_id AS "ID клієнта",
    c.contact_name AS "ПІБ клієнта",
    COALESCE(c.company_name, 'Фізична особа') AS "Організація",
    c.phone AS "Телефон",
    c.email AS "Email"
FROM customers c
-- EXISTS зупиняє пошук при першому ж знайденому замовленні клієнта понад 40 000 грн
WHERE EXISTS (
    SELECT 1
    FROM orders o
    INNER JOIN order_items oi ON o.order_id = oi.order_id
    WHERE o.customer_id = c.customer_id
    GROUP BY o.order_id
    HAVING SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) > 40000
)
ORDER BY c.contact_name ASC;
```

**Результат виконання (`EXISTS`):**

![ScreenShot](../screenshots/lab02/image10.png)

**Пояснення та бізнес-логіка:** Підзапит із `IN` формує перелік клієнтів, активних протягом 2024 року (з явним виключенням `NULL` для коректної тризначної логіки), що корисно для маркетингової розсилки. Оператор `EXISTS` працює як напівз'єднання (`Semi-Join`) і припиняє перевірку щойно знайдено хоча б одне замовлення клієнта вище заданого порогу, що дозволяє швидко виділити VIP-аудиторію.

---

**Завдання 3.3:** Товари з загальною кількістю продажів (підзапит у `SELECT`)

```sql
SELECT 
    p.product_id AS "ID",
    p.product_name AS "Найменування товару",
    p.unit_price AS "Ціна (грн)",
    p.units_in_stock AS "Залишок на складі",
    -- Підрахунок проданих одиниць товару (ігноруючи скасовані замовлення)
    COALESCE((
        SELECT SUM(oi.quantity)
        FROM order_items oi
        INNER JOIN orders o ON oi.order_id = o.order_id
        WHERE oi.product_id = p.product_id 
          AND o.order_status <> 'cancelled'
    ), 0) AS "Продано всього (шт)",
    -- Підрахунок чистої виручки, яку згенерував конкретний товар
    COALESCE((
        SELECT ROUND(SUM(oi.quantity * oi.unit_price * (1 - oi.discount)), 2)
        FROM order_items oi
        INNER JOIN orders o ON oi.order_id = o.order_id
        WHERE oi.product_id = p.product_id 
          AND o.order_status <> 'cancelled'
    ), 0.00) AS "Виручка по товару (грн)"
FROM products p
ORDER BY "Продано всього (шт)" DESC, p.unit_price DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image8.png)

**Пояснення та бізнес-логіка:** Скалярні підзапити у секції `SELECT` додають до кожного товару обчислені метрики — загальну кількість проданих одиниць та чисту виручку без урахування скасованих замовлень (`<> 'cancelled'`). Функція `COALESCE` повертає `0` для позицій без продажів. Це дає змогу порівняти попит із поточними складськими залишками та оцінити оборотність асортименту.

---

### Рівень 2

#### 4. Складні з'єднання

**Завдання 4.1:** `RIGHT JOIN` та `FULL OUTER JOIN` — аналіз категорій, регіонів та клієнтів

```sql
SELECT 
    c.category_id AS "ID категорії",
    c.category_name AS "Назва категорії",
    -- Рахуємо саме p.product_id, щоб для порожніх категорій отримати 0
    COUNT(p.product_id) AS "Кількість товарів",
    COALESCE(SUM(p.units_in_stock), 0) AS "Загальний залишок (шт)",
    ROUND(COALESCE(AVG(p.unit_price), 0), 2) AS "Середня ціна (грн)"
FROM products p
-- RIGHT JOIN гарантує виведення всіх категорій з правої таблиці, навіть без товарів
RIGHT JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY "Кількість товарів" ASC, c.category_name ASC;
```

**Результат виконання (`RIGHT JOIN`):**

![ScreenShot](../screenshots/lab02/image11.png)

Також виконано запит із `FULL OUTER JOIN` для повної звірки всіх регіонів та зареєстрованих клієнтів:

```sql
SELECT 
    COALESCE(r.region_name, 'Регіон не вказано в профілі') AS "Область / Регіон",
    COALESCE(r.region_code, '—') AS "Код",
    COUNT(c.customer_id) AS "Зареєстрованих клієнтів",
    -- Підрахунок частки корпоративних клієнтів у кожному регіоні
    COUNT(CASE WHEN c.customer_type = 'company' THEN 1 END) AS "Юридичних осіб (B2B)"
FROM regions r
-- FULL OUTER JOIN об'єднує всі регіони (навіть без клієнтів) та всіх клієнтів (навіть без регіону)
FULL OUTER JOIN customers c ON r.region_id = c.region_id
GROUP BY r.region_id, r.region_name, r.region_code
ORDER BY "Зареєстрованих клієнтів" DESC, "Область / Регіон" ASC;
```

**Результат виконання (`FULL OUTER JOIN`):**

![ScreenShot](../screenshots/lab02/image12.png)

**Пояснення та бізнес-логіка:** `RIGHT JOIN` зберігає всі категорії з правої таблиці (`categories`), завдяки чому чітко видно категорії без товарів («Розумний дім», «Спортивні технології», «Фото та відео»). `FULL OUTER JOIN` об'єднує повні множини рядків обох таблиць (`regions` та `customers`), дозволяючи оцінити географічне покриття клієнтської бази та частку B2B-сегмента по регіонах.

---

**Завдання 4.2:** Self-join — співробітники та керівники, а також умовне з'єднання в `ON`

```sql
SELECT 
    e1.employee_id AS "ID",
    CONCAT(e1.first_name, ' ', e1.last_name) AS "Співробітник",
    e1.title AS "Посада співробітника",
    -- Якщо reports_to IS NULL, працівник належить до топ-менеджменту
    COALESCE(CONCAT(e2.first_name, ' ', e2.last_name), 'Топ-менеджмент (без керівника)') AS "Безпосередній керівник",
    COALESCE(e2.title, '—') AS "Посада керівника"
FROM employees e1
-- З'єднуємо таблицю employees саму з собою: підлеглий (e1) -> керівник (e2)
LEFT JOIN employees e2 ON e1.reports_to = e2.employee_id
ORDER BY e2.employee_id NULLS FIRST, e1.last_name ASC;
```

**Результат виконання (`SELF JOIN`):**

![ScreenShot](../screenshots/lab02/image13.png)

Додатково виконано ліве з'єднання з умовою фільтрації безпосередньо в `ON` для оцінки літньої активності B2B-клієнтів (зі збереженням компаній без літніх замовлень):

```sql
SELECT 
    c.customer_id AS "ID",
    c.company_name AS "Компанія-клієнт",
    c.city AS "Місто",
    COUNT(o.order_id) AS "Замовлень за літо 2024",
    COALESCE(SUM(o.freight), 0.00) AS "Сума доставки за літо (грн)"
FROM customers c
-- Додаткова умова дати прямо в ON фільтрує замовлення ДО з'єднання,
-- завдяки чому в результаті залишаються ВСІ компанії (навіть з 0 замовлень за літо)
LEFT JOIN orders o 
    ON c.customer_id = o.customer_id 
    AND o.order_date BETWEEN '2024-06-01' AND '2024-08-31'
WHERE c.customer_type = 'company'
GROUP BY c.customer_id, c.company_name, c.city
ORDER BY "Замовлень за літо 2024" DESC, c.company_name ASC;
```

**Результат виконання (умовне з'єднання в `ON`):**

![ScreenShot](../screenshots/lab02/image14.png)

**Пояснення та бізнес-логіка:** Самоз'єднання `employees e1 LEFT JOIN employees e2 ON e1.reports_to = e2.employee_id` будує ієрархію підпорядкування в компанії (від генерального директора до менеджерів і спеціалістів). У другому запиті перенесення умови періоду в `ON` гарантує, що фільтр застосовується до замовлень *до* з'єднання, тому всі B2B-клієнти залишаються у звіті навіть при нульовій активності влітку.

---

#### 5. Віконні функції

**Завдання 5.1:** Ранжування товарів за ціною в категоріях

```sql
SELECT 
    c.category_name AS "Категорія",
    p.product_name AS "Найменування товару",
    p.unit_price AS "Ціна (грн)",
    -- Наскрізна унікальна нумерація без дублів (1, 2, 3, 4...)
    ROW_NUMBER() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC, p.product_name ASC) AS "ROW_NUMBER",
    -- Стандартний рейтинг із пропуском позицій при однакових цінах (1, 2, 2, 4...)
    RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS "RANK",
    -- Щільний рейтинг без пропусків при однакових цінах (1, 2, 2, 3...)
    DENSE_RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS "DENSE_RANK"
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name ASC, p.unit_price DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image15.png)

**Пояснення та бізнес-логіка:** Віконні функції з `PARTITION BY c.category_name` формують рейтинг товарів за спаданням ціни всередині кожної категорії, не згортаючи рядки. Це зручно для формування цінових рейтингів і списків топ-позицій у кожному розділі каталогу.

---

**Завдання 5.2:** Порівняння замовлень з попередніми/наступними датами та аналіз часток з `PARTITION BY`

```sql
SELECT 
    c.contact_name AS "Клієнт",
    o.order_id AS "№ Замовлення",
    o.order_date AS "Дата поточного",
    -- LAG звертається до попереднього замовлення цього ж клієнта за хронологією
    LAG(o.order_date) OVER (PARTITION BY o.customer_id ORDER BY o.order_date ASC) AS "Дата попереднього",
    -- Розрахунок інтервалу в днях між повторними покупками (Retention)
    (o.order_date - LAG(o.order_date) OVER (PARTITION BY o.customer_id ORDER BY o.order_date ASC)) AS "Днів між замовленнями",
    -- LEAD зазирає наперед у дату наступного замовлення клієнта
    LEAD(o.order_date) OVER (PARTITION BY o.customer_id ORDER BY o.order_date ASC) AS "Дата наступного"
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
ORDER BY c.contact_name ASC, o.order_date ASC;
```

**Результат виконання (`LAG` та `LEAD`):**

![ScreenShot](../screenshots/lab02/image16.png)

Додатково виконано віконну агрегацію з `PARTITION BY` для визначення відсоткової частки кожного товару в капіталізації його категорії:

```sql
SELECT 
    c.category_name AS "Категорія",
    p.product_name AS "Найменування товару",
    p.unit_price AS "Ціна (грн)",
    p.units_in_stock AS "Залишок (шт)",
    (p.unit_price * p.units_in_stock) AS "Вартість позиції (грн)",
    -- Віконний SUM рахує загальну вартість усієї категорії, не схлопуючи рядки товарів
    SUM(p.unit_price * p.units_in_stock) OVER (PARTITION BY c.category_name) AS "Капіталізація категорії (грн)",
    -- Відсоткова частка конкретного товару в загальній вартості його категорії
    ROUND(
        (p.unit_price * p.units_in_stock) * 100.0 / 
        NULLIF(SUM(p.unit_price * p.units_in_stock) OVER (PARTITION BY c.category_name), 0), 
        2
    ) AS "Частка в категорії (%)"
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name ASC, "Частка в категорії (%)" DESC;
```

**Результат виконання (`PARTITION BY` з `SUM`):**

![ScreenShot](../screenshots/lab02/image17.png)

**Пояснення та бізнес-логіка:** `LAG` та `LEAD` дозволяють обчислити кількість днів між повторними замовленнями кожного клієнта (показник утримання клієнтів / *Retention*) та простежити хронологію покупок. Віконний `SUM(...) OVER (PARTITION BY ...)` дає змогу розрахувати відсоткову частку кожного товару у вартості категорії, залишаючи видимими всі окремі позиції.

---

### Рівень 3

#### 6. Матеріалізовані представлення, рекурсивні запити та збережені функції

**Завдання 6.1:** Матеріалізоване представлення для аналізу продажів

```sql
-- Видаляємо представлення, якщо воно вже існувало раніше, для чистого перестворення
DROP MATERIALIZED VIEW IF EXISTS mv_monthly_category_sales;

-- Створюємо фізичне матеріалізоване представлення для важкого звіту по 6 таблицях
CREATE MATERIALIZED VIEW mv_monthly_category_sales AS
SELECT
    EXTRACT(YEAR FROM o.order_date)::INT AS sales_year,
    EXTRACT(MONTH FROM o.order_date)::INT AS sales_month,
    c.category_name,
    r.region_name,
    COUNT(DISTINCT o.order_id) AS orders_count,
    SUM(oi.quantity) AS units_sold,
    ROUND(SUM(oi.quantity * oi.unit_price * (1 - oi.discount)), 2) AS net_revenue,
    ROUND(AVG(oi.quantity * oi.unit_price * (1 - oi.discount)), 2) AS avg_item_check
FROM orders o
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN customers cu ON o.customer_id = cu.customer_id
LEFT JOIN regions r ON cu.region_id = r.region_id
WHERE o.order_status = 'delivered'
GROUP BY sales_year, sales_month, c.category_name, r.region_name;

-- Додаємо складений індекс для швидкої вибірки за роком та місяцем
CREATE INDEX idx_mv_monthly_sales_period ON mv_monthly_category_sales(sales_year, sales_month);

-- Перевіряємо миттєве читання вже агрегованих даних із диску
SELECT 
    sales_year AS "Рік",
    sales_month AS "Місяць",
    category_name AS "Категорія",
    COALESCE(region_name, 'Не вказано') AS "Регіон",
    orders_count AS "Замовлень",
    units_sold AS "Продано (шт)",
    net_revenue AS "Чиста виручка (грн)",
    avg_item_check AS "Середній чек позиції (грн)"
FROM mv_monthly_category_sales 
ORDER BY sales_year DESC, sales_month DESC, net_revenue DESC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image18-1.png)

![ScreenShot](../screenshots/lab02/image18-2.png)

**Пояснення та переваги матеріалізованих представлень:** На відміну від звичайного `VIEW`, матеріалізоване представлення (`MATERIALIZED VIEW`) зберігає готовий результат запиту фізично на диску та підтримує власні індекси (`idx_mv_monthly_sales_period`). Це прибирає необхідність щоразу заново з'єднувати 6 таблиць та рахувати агрегати під час побудови аналітичних звітів, хоча для актуалізації даних після нових продажів потрібно виконувати `REFRESH MATERIALIZED VIEW`.

---

**Завдання 6.2:** Рекурсивний запит для ієрархії співробітників

```sql
WITH RECURSIVE org_hierarchy AS (
    -- Базовий випадок (Anchor): знаходимо керівника найвищого рівня (без боса)
    SELECT 
        employee_id,
        first_name,
        last_name,
        title,
        reports_to,
        0 AS hierarchy_level,
        CAST(CONCAT(last_name, ' ', first_name, ' (', title, ')') AS VARCHAR(1000)) AS management_chain
    FROM employees
    WHERE reports_to IS NULL

    UNION ALL

    -- Рекурсивний крок: на кожній ітерації приєднуємо підлеглих поточного рівня
    SELECT 
        e.employee_id,
        e.first_name,
        e.last_name,
        e.title,
        e.reports_to,
        oh.hierarchy_level + 1,
        CAST(CONCAT(oh.management_chain, ' -> ', e.last_name, ' ', e.first_name) AS VARCHAR(1000))
    FROM employees e
    INNER JOIN org_hierarchy oh ON e.reports_to = oh.employee_id
    -- Обмеження глибини рекурсії як захист від нескінченних циклів
    WHERE oh.hierarchy_level < 10
)
SELECT 
    employee_id AS "ID",
    CONCAT(last_name, ' ', first_name) AS "Співробітник",
    title AS "Посада",
    hierarchy_level AS "Рівень ієрархії",
    management_chain AS "Ланцюжок підпорядкування"
FROM org_hierarchy
ORDER BY hierarchy_level ASC, management_chain ASC;
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image19.png)

**Пояснення та бізнес-логіка:** `WITH RECURSIVE` дозволяє обійти дерево довільної глибини: базовий запит обирає топ-керівника (`reports_to IS NULL`), а рекурсивна гілка послідовно приєднує підлеглих наступних рівнів, формуючи ланцюжок підпорядкування та рівень вкладеності. Умова `oh.hierarchy_level < 10` слугує запобіжником від нескінченної рекурсії.

---

**Завдання 6.3:** Збережена функція для параметризованої аналітики складу

```sql
-- Створюємо параметризовану табличну функцію з необов'язковими фільтрами (значення за замовчуванням)
CREATE OR REPLACE FUNCTION get_inventory_analytics(
    p_min_price DECIMAL DEFAULT 0,
    p_max_price DECIMAL DEFAULT 1000000,
    p_category_id INT DEFAULT NULL
)
RETURNS TABLE (
    "ID" INT,
    "Найменування товару" VARCHAR,
    "Категорія" VARCHAR,
    "Ціна (грн)" DECIMAL,
    "Залишок (шт)" INT,
    "Капіталізація (грн)" DECIMAL,
    "Статус ліквідності" TEXT
) 
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT 
        p.product_id,
        p.product_name,
        c.category_name,
        p.unit_price,
        p.units_in_stock,
        (p.unit_price * p.units_in_stock),
        CASE 
            WHEN p.units_in_stock <= p.reorder_level THEN 'Критичний мінімум (потрібне замовлення)'
            WHEN p.units_in_stock > 25 THEN 'Надлишковий запас'
            ELSE 'Оптимальний рівень'
        END
    FROM products p
    INNER JOIN categories c ON p.category_id = c.category_id
    WHERE p.unit_price BETWEEN p_min_price AND p_max_price
      AND (p_category_id IS NULL OR p.category_id = p_category_id)
      AND NOT p.discontinued
    ORDER BY (p.unit_price * p.units_in_stock) DESC;
END;
$$;

-- Тестовий виклик функції: аналіз активних товарів у діапазоні від 20 000 до 55 000 грн
SELECT * FROM get_inventory_analytics(20000, 55000, NULL);
```

**Результат виконання:**

![ScreenShot](../screenshots/lab02/image20.png)

**Пояснення та бізнес-логіка:** Збережена таблична функція `get_inventory_analytics` інкапсулює бізнес-правила оцінки складських залишків (`reorder_level`, надлишок понад 25 одиниць, капіталізація) та приймає параметри цінового діапазону й категорії. Це дає змогу викликати аналітику з різними параметрами без дублювання SQL-логіки.

---

## Аналіз продуктивності

### Дослідження планів виконання

**Аналізований запит (багатотабличне з'єднання з фільтрацією та сортуванням):**

```sql
-- Аналіз плану виконання та витрат буферної пам'яті для багатотабличного запиту
EXPLAIN (ANALYZE, BUFFERS)
SELECT 
    o.order_id,
    o.order_date,
    cu.contact_name,
    p.product_name,
    (oi.quantity * oi.unit_price) AS line_total
FROM orders o
INNER JOIN customers cu ON o.customer_id = cu.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
INNER JOIN products p ON oi.product_id = p.product_id
WHERE o.order_status = 'delivered' 
  AND o.order_date >= '2024-03-01'
ORDER BY o.order_date DESC;
```

**План виконання ДО оптимізації (`EXPLAIN ANALYZE`):**

![ScreenShot](../screenshots/lab02/image21-1.png)

![ScreenShot](../screenshots/lab02/image21-2.png)

**План виконання ПІСЛЯ створення індексів та оновлення статистики (`ANALYZE`):**

![ScreenShot](../screenshots/lab02/image22-1.png)

![ScreenShot](../screenshots/lab02/image22-2.png)

**Запропоновані оптимізації та результати:**
1. **Складений індекс під фільтрацію та сортування (`orders`):** індекс за `(order_status, order_date DESC)` покриває умови відбору статусу й дати та узгоджується з напрямком сортування.
2. **Індексування ключів з'єднань (`order_items`):** складений індекс за `(order_id, product_id)` прискорює зв'язування замовлень із позиціями чеку та товарами.
3. **Оновлення статистики (`ANALYZE`) та рання фільтрація:** після створення індексів та оновлення статистики час вузла `Sort` зменшився з `0.293 ms` до `0.195 ms`, а кількість звернень до буферів (`shared hit`) скоротилася з `58` до `4` блоків. Для малих навчальних таблиць планувальник усе ще обирає послідовне сканування (`Seq Scan`), оскільки читання 1 сторінки даних дешевше за обхід індексу, але на великих обсягах даних ці індекси дадуть приріст за рахунок `Index Scan`.

### Створені індекси

**Індекс 1:**

```sql
-- Створюємо складений індекс для покриття умов WHERE та ORDER BY у таблиці orders
CREATE INDEX IF NOT EXISTS idx_orders_status_date ON orders(order_status, order_date DESC);
```

**Обґрунтування:** Прискорює вибірки замовлень за статусом і датою створення, а також зменшує витрати на сортування за спаданням дати.

**Індекс 2:**

```sql
-- Створюємо складений індекс для прискорення з'єднання по зовнішніх ключах у order_items
CREATE INDEX IF NOT EXISTS idx_order_items_order_product ON order_items(order_id, product_id);
```

**Обґрунтування:** Прискорює багатотабличні з'єднання між `orders`, `order_items` та `products`.

---

## Порівняльний аналіз

### Ефективність різних підходів

**Завдання:** Ранжування та пошук найдорожчих товарів у кожній категорії

**Підхід 1: Віконні функції (`PARTITION BY` + `RANK` / `DENSE_RANK` / `ROW_NUMBER`)**

```sql
SELECT 
    c.category_name,
    p.product_name,
    p.unit_price,
    ROW_NUMBER() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS row_num,
    RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_rank,
    DENSE_RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS dense_rank
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id;
```

**Підхід 2: Корельований підзапит у `WHERE`**

```sql
SELECT 
    c.category_name,
    p.product_name,
    p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
);
```

**Висновок щодо порівняння підходів:** Віконні функції краще підходять для побудови впорядкованих рейтингів у межах груп (топ-N позицій, порівняння сусідніх рядків через `LAG`/`LEAD` або розрахунок часток у групі), оскільки виконують обчислення за один прохід по впорядкованій партиції без повторного звернення до таблиці для кожного рядка. Корельовані підзапити доцільні для точкових порогових перевірок (наприклад, порівняння з локальним середнім або перевірка існування через `EXISTS`), але на великих обсягах даних без індексів можуть поступатися віконним функціям чи `JOIN` через повторне обчислення.

---

## Висновки

Під час виконання лабораторної роботи №2 було опрацьовано складні конструкції SQL у СУБД **PostgreSQL** (середовище **Supabase**) на базі навчальної схеми «ТехноМарт»: реалізовано різні типи з'єднань (`INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, `SELF JOIN`, умовне з'єднання в `ON`), агрегатні запити з `GROUP BY` та `HAVING`, підзапити з `IN`, `EXISTS` та корельовані обчислення, віконні функції (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, `PARTITION BY`), матеріалізоване представлення, рекурсивний `CTE`, збережену функцію `PL/pgSQL` та аналіз продуктивності через `EXPLAIN ANALYZE` з додаванням індексів.

**Самооцінка:** 5 (Відмінно)

**Обґрунтування:** Виконано завдання всіх трьох рівнів складності з урахуванням бізнес-логіки, прокоментовано ключові частини SQL-коду, додано скріншоти виконання кожного запиту та проведено аналіз планів виконання й індексування.

```