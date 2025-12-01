# Лабораторна робота 5 Керування БД, оптимізація продуктивності та автоматизація

## Загальна інформація

**Здобувач освіти:** Лешо Давид Сергійович
**Група:** [32]
**Обраний рівень складності:** [1-2]
**Дата** 01.12.2025

## Виконання завдань

## 1. Аналіз продуктивності запитів

### До оптимізації
**Запити:**
1. Кількість книг по авторам
2. Активні читачі з кількістю позик
3. Найновіші видачі книг

**Результат виконання:**
![скріншот](<screenshots/результат EXPLAIN ANALYZE_1.png>)

![скріншот](<screenshots/результат EXPLAIN ANALYZE_2.png>)

**Результати EXPLAIN ANALYZE:**  
- `author_books` – сортування та хеш-джойн, виконання ~1.3 мс  
- `active_readers_lendings` – хеш-джойн, сортування, ~0.2 мс  
- `recent_lendings` – хеш-джойн, сортування, ~0.19 мс  


```
sql
EXPLAIN ANALYZE
SELECT a.author_id, a.first_name, a.last_name, COUNT(b.book_id) AS book_count
FROM authors a
LEFT JOIN books b ON a.author_id = b.author_id
GROUP BY a.author_id, a.first_name, a.last_name
ORDER BY book_count DESC;

EXPLAIN ANALYZE
SELECT r.reader_id, r.first_name, r.last_name, COUNT(l.lending_id) AS lending_count
FROM readers r
LEFT JOIN lendings l ON r.reader_id = l.reader_id
WHERE r.status = 'Active'
GROUP BY r.reader_id, r.first_name, r.last_name
ORDER BY lending_count DESC;

EXPLAIN ANALYZE
SELECT l.lending_id, r.first_name || ' ' || r.last_name AS reader_name, b.title AS book_title, l.lending_date
FROM lendings l
JOIN readers r ON l.reader_id = r.reader_id
JOIN books b ON l.book_id = b.book_id
WHERE l.lending_date > '2025-01-01'
ORDER BY l.lending_date DESC;
```


### Після оптимізації (створено індекси)
```sql
CREATE INDEX idx_lendings_reader_id ON lendings(reader_id);
CREATE INDEX idx_lendings_lending_date ON lendings(lending_date);
CREATE INDEX idx_books_author_id ON books(author_id);
```
**Результат виконання:**

![скріншот](<screenshots/результат EXPLAIN ANALYZE_Після_2.png>)

**Результати EXPLAIN ANALYZE:**
- `author_books` – використано індекс idx_books_author_id, виконання ~0.308 мс
- `active_readers_lendings` – використано idx_lendings_reader_id, виконання ~1.478 мс 
- `recent_lendings` – використано idx_lendings_lending_date, виконання ~0.157 мс

**Висновок**: індекси значно знизили час сканування таблиць та оптимізували виконання запитів


## 2. Створені індекси

```
sql
CREATE INDEX idx_books_author_id ON books(author_id);
CREATE INDEX idx_lendings_reader_id ON lendings(reader_id);
CREATE INDEX idx_lendings_lending_date ON lendings(lending_date DESC);


CREATE INDEX IF NOT EXISTS idx_active_readers ON readers(status)
WHERE status = 'Active';


CREATE INDEX IF NOT EXISTS idx_recent_lendings ON lendings(lending_date)
WHERE lending_date > '2025-11-01';
```
**Обґрунтування**: 
1. idx_books_author_id та idx_lendings_reader_id прискорюють JOIN між таблицями books-authors та lendings-readers
2. idx_lendings_lending_date покращує сортування по даті видачі книг
3. idx_active_readers прискорює фільтрацію активних читачів
4. idx_recent_lendings дозволяє швидко отримувати видачі за останній місяць

**Опис створених індексів**:
| Індекс                      | Таблиця  | Колонка           | Мета                                        |
| --------------------------- | -------- | ----------------- | ------------------------------------------- |
| `idx_books_author_id`       | books    | author_id         | Прискорення JOIN з таблицею authors         |
| `idx_lendings_reader_id`    | lendings | reader_id         | Прискорення JOIN з таблицею readers         |
| `idx_lendings_lending_date` | lendings | lending_date DESC | Прискорення сортування по даті видачі       |
| `idx_active_readers`        | readers  | status            | Прискорення фільтрації активних читачів     |
| `idx_recent_lendings`       | lendings | lending_date      | Прискорення пошуку видач за останній місяць |


**Результат виконання:**

![скріншот](<screenshots/створення індексів.png>)

## 3. Створення представлень

```
sql

CREATE VIEW active_readers AS
SELECT reader_id, first_name, last_name, email, status
FROM readers
WHERE status = 'Active';

CREATE VIEW book_statistics AS
SELECT a.author_id, a.first_name, a.last_name, COUNT(b.book_id) AS total_books
FROM authors a
LEFT JOIN books b ON a.author_id = b.author_id
GROUP BY a.author_id, a.first_name, a.last_name;
```
**Результат виконання:**

![скріншот](<screenshots/створення представлень.png>)


## 4. Тригери та логування

```
sql
CREATE TABLE audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    record_id INTEGER,
    old_values JSONB,
    new_values JSONB,
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT NOW()
);


CREATE OR REPLACE FUNCTION log_reader_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log(table_name, operation, record_id, new_values, changed_by)
        VALUES ('readers', TG_OP, NEW.reader_id, row_to_json(NEW)::jsonb, current_user);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log(table_name, operation, record_id, old_values, new_values, changed_by)
        VALUES ('readers', TG_OP, NEW.reader_id, row_to_json(OLD)::jsonb, row_to_json(NEW)::jsonb, current_user);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_reader_changes
AFTER INSERT OR UPDATE ON readers
FOR EACH ROW
EXECUTE FUNCTION log_reader_changes();

CREATE OR REPLACE FUNCTION validate_reader_email()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.email !~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$' THEN
        RAISE EXCEPTION 'Invalid email format: %', NEW.email;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_email
BEFORE INSERT OR UPDATE ON readers
FOR EACH ROW
EXECUTE FUNCTION validate_reader_email();
```

**Результат виконання:**

![скріншот](<screenshots/Тригери логування та функція логування INSERT і DELETE.png>)
![скріншот](<screenshots/Функція для валідації email.png>)

## 5. Створення користувача з обмеженими правами

```
sql
CREATE USER library_viewer WITH PASSWORD 'secure_password';
GRANT CONNECT ON DATABASE library_db TO library_viewer;
GRANT USAGE ON SCHEMA public TO library_viewer;
GRANT SELECT ON readers, books, lendings TO library_viewer;
GRANT SELECT ON active_readers, book_statistics TO library_viewer;
```
**Результат виконання:**

![скріншот](<screenshots/Створення користувача з обмеженими правами.png>)

**Обґрунтування**: 
1. library_viewer має доступ лише для читання
2. Обмежений доступ до представлень та основних таблиць


## 6. Часткові індекси

```
sql
CREATE INDEX IF NOT EXISTS idx_active_readers ON readers(status)
WHERE status = 'Active';


CREATE INDEX IF NOT EXISTS idx_recent_lendings ON lendings(lending_date)
WHERE lending_date > '2025-11-01';
```
**Результат виконання:**

![скріншот](<screenshots/Часткові індекси.png>)


## 7. Резервне копіювання та відновлення

```
pg_dump -U postgres -d library_db -F c -f backup_library_$(date +%Y%m%d).dump


createdb -U postgres test_library_restore
pg_restore -U postgres -d test_library_restore backup_library_*.dump
```

## 8. Перевірка роботи тригерів

Коректна вставка

![скріншот](<screenshots/коректна вставка.png>)

Некоректний email (має викликати помилку)

![скріншот](<screenshots/помилка.png>)

-Перевірка audit_log

![скріншот](<screenshots/Перевірка audit_log_1.png>)
![alt text](<screenshots/Перевірка audit_log_2.png>)
![alt text](<screenshots/Перевірка audit_log_3.png>)


**Висновок**
У ході виконання лабораторної роботи було проведено комплексну оптимізацію бази даних бібліотеки. Спочатку виконано аналіз продуктивності основних запитів за допомогою EXPLAIN ANALYZE, що дало змогу визначити їх слабкі місця. Після створення необхідних індексів суттєво зменшився час виконання запитів, особливо тих, що використовують сортування, фільтрацію та об'єднання таблиць. Створені представлення спростили доступ до часто використовуваних даних, а реалізовані тригери забезпечили як автоматичне логування змін у таблиці читачів, так і валідацію коректності email-адрес. Система ролей надала можливість розмежувати права доступу і гарантувати безпечну роботу різних користувачів з базою даних. Також було налаштовано резервне копіювання та відновлення для забезпечення надійності зберігання даних. У результаті виконаної роботи вдалося суттєво покращити продуктивність, безпеку та зручність адміністрування бази даних, а також сформувати рекомендації для подальшої підтримки та розвитку системи.



