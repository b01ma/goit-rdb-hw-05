# goit-rdb-hw-05

# Домашнє завдання — Підзапити та функції в MySQL

## Завдання 1

Напишіть SQL запит, який буде відображати таблицю `order_details` та поле `customer_id` з таблиці `orders` відповідно для кожного поля запису з таблиці `order_details`.

Це має бути зроблено за допомогою вкладеного запиту в операторі `SELECT`.

```sql
USE mydb;

SELECT 
    *, 
    (SELECT customer_id FROM orders WHERE id = order_details.order_id) AS customer_id
FROM order_details;
```

---

## Завдання 2

Напишіть SQL запит, який буде відображати таблицю `order_details`. Відфільтруйте результати так, щоб відповідний запис із таблиці `orders` виконував умову `shipper_id = 3`.

Це має бути зроблено за допомогою вкладеного запиту в операторі `WHERE`.

```sql
SELECT *
FROM order_details
WHERE order_id IN (
    SELECT id 
    FROM orders 
    WHERE shipper_id = 3
);
```

---

## Завдання 3

Напишіть SQL запит, вкладений в операторі `FROM`, який буде обирати рядки з умовою `quantity > 10` з таблиці `order_details`. Для отриманих даних знайдіть середнє значення поля `quantity` — групувати слід за `order_id`.

```sql
SELECT 
    temp_table.order_id, 
    AVG(temp_table.quantity) AS average_quantity
FROM (
    SELECT order_id, quantity 
    FROM order_details 
    WHERE quantity > 10
) AS temp_table
GROUP BY temp_table.order_id;
```

---

## Завдання 4

Розв'яжіть завдання 3, використовуючи оператор `WITH` для створення тимчасової таблиці `temp`. Якщо ваша версія MySQL більш рання, ніж 8.0, створіть цей запит за аналогією до того, як це зроблено в конспекті.

```sql
WITH temp_table AS (
    SELECT order_id, quantity 
    FROM order_details 
    WHERE quantity > 10
)
SELECT 
    order_id, 
    AVG(quantity) AS average_quantity
FROM temp_table
GROUP BY order_id;
```

---

## Завдання 5

Створіть функцію з двома параметрами, яка буде ділити перший параметр на другий. Обидва параметри та значення, що повертається, повинні мати тип `FLOAT`.

Використайте конструкцію `DROP FUNCTION IF EXISTS`. Застосуйте функцію до атрибута `quantity` таблиці `order_details`. Другим параметром може бути довільне число на ваш розсуд.

```sql
-- 1. Drop if exists
DROP FUNCTION IF EXISTS divide_values;

-- 2. Create the function
DELIMITER //

CREATE FUNCTION divide_values(val1 FLOAT, val2 FLOAT) 
RETURNS FLOAT
DETERMINISTIC
BEGIN
    -- Return NULL if dividing by zero to prevent errors
    IF val2 = 0 THEN
        RETURN NULL;
    END IF;
    RETURN val1 / val2;
END //

DELIMITER ;

-- 3. Apply the function
SELECT 
    quantity, 
    divide_values(quantity, 2.0) AS divided_quantity
FROM order_details;
```
Woolf University. Neoversity GoIT. Relational Data Beses. Homework #5
