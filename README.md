# Laborator_BD
# Лабораторные работы по Базам данных
**Студент:** Герасимов Сергей Николаевич  
**Группа:** 02272-ДБ  
**Тема:** Каршеринг  
**Цель:** Спроектировать структуру базы данных, соответствующую бизнес-требованиям и нормализованную до 3NF.
## Лабораторная работа 1. Проектирование структуры БД
<img width="864" height="708" alt="{611A1A5E-40B3-47A5-82A5-3876D744267A}" src="https://github.com/user-attachments/assets/cbfecec9-a71a-4271-b06f-8ca1a1fd3f60" />

### Нормальные формы
- **1NF (Первая нормальная форма):**  
  Соблюдена. Все атрибуты атомарны (неделимы), строки уникальны, каждая таблица имеет первичный ключ.

- **2NF (Вторая нормальная форма):**  
  Соблюдена. Все неключевые атрибуты полностью зависят от всего первичного ключа в каждой таблице.

- **3NF (Третья нормальная форма):**  
  Соблюдена. Транзитивные зависимости между неключевыми атрибутами отсутствуют.

---

## Лабораторная работа 2. Инсталляция БД на сервере

### Создание таблиц

```sql
-- Таблица 'rental_status' (Статусы аренды)
CREATE TABLE "Gerasimov".rental_status (
  status_id SERIAL PRIMARY KEY,
  status_name VARCHAR(50) NOT NULL
);

-- Таблица 'tariff' (Тарифы)
CREATE TABLE "Gerasimov".tariff (
  tariff_id SERIAL PRIMARY KEY,
  name_tariff VARCHAR(50) NOT NULL,
  rate_per_day INTEGER NOT NULL CHECK (rate_per_day >= 0),
  rate_per_km INTEGER NOT NULL CHECK (rate_per_km >= 0),
  description TEXT NOT NULL
);

-- Таблица 'clients' (Клиенты)
CREATE TABLE "Gerasimov".clients (
  clients_id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  age INTEGER NOT NULL CHECK (age >= 0),
  email VARCHAR(100) NOT NULL,
  phone VARCHAR(20) NOT NULL,
  driver_license VARCHAR(50) NOT NULL
);

-- Таблица 'cars' (Автомобили)
CREATE TABLE "Gerasimov".cars (
  cars_id SERIAL PRIMARY KEY,
  make VARCHAR(50) NOT NULL,
  model VARCHAR(50) NOT NULL,
  year INTEGER NOT NULL CHECK (year BETWEEN 1886 AND EXTRACT(YEAR FROM CURRENT_DATE) + 1),
  unique_code VARCHAR(50) NOT NULL UNIQUE,
  mileage INTEGER NOT NULL CHECK (mileage >= 0)
);

-- Таблица 'rentals' (Аренды)
CREATE TABLE "Gerasimov".rentals (
  rental_id SERIAL PRIMARY KEY,
  clients_id INTEGER NOT NULL REFERENCES "Gerasimov".clients(clients_id),
  car_id INTEGER NOT NULL REFERENCES "Gerasimov".cars(cars_id),
  tariff_id INTEGER NOT NULL REFERENCES "Gerasimov".tariff(tariff_id),
  status_id INTEGER NOT NULL REFERENCES "Gerasimov".rental_status(status_id) DEFAULT 1,
  start_date DATE NOT NULL DEFAULT CURRENT_DATE,
  end_date DATE,
  actual_end_date DATE,
  start_mileage INTEGER NOT NULL CHECK (start_mileage >= 0),
  end_mileage INTEGER CHECK (end_mileage >= start_mileage)
);

-- Таблица 'pay' (Платежи)
CREATE TABLE "Gerasimov".pay (
  pay_id SERIAL PRIMARY KEY,
  rental_id INTEGER NOT NULL REFERENCES "Gerasimov".rentals(rental_id),
  pay_amount INTEGER NOT NULL CHECK (pay_amount > 0),
  pay_date DATE NOT NULL DEFAULT CURRENT_DATE,
  pay_method VARCHAR(50),
  status_pay VARCHAR(50) NOT NULL
);
```
### Заполнение данными
```sql
-- 1. Заполняем статусы аренды
INSERT INTO "Gerasimov".rental_status (status_id, status_name) VALUES
(1, 'активен'),
(2, 'просрочен'),
(3, 'завершен'),
(4, 'отменен');

-- 2. Заполняем тарифы
INSERT INTO "Gerasimov".tariff (tariff_id, name_tariff, rate_per_day, rate_per_km, description) VALUES
(1, 'Эконом', 1200, 12, 'Выгодно и доступно'),
(2, 'Комфорт', 1300, 13, 'Доступный максимум'),
(3, 'Комфорт+', 1500, 15, 'Базовый минимум'),
(4, 'Бизнес', 2600, 26, 'Тяжелый люкс');

-- 3. Заполняем клиентов
INSERT INTO "Gerasimov".clients (clients_id, name, age, email, phone, driver_license) VALUES
(1, 'Sergey', 19, 'wery@gmail.com', '+79148186162', 'PL101'),
(2, 'Anna', 25, 'anna@gmail.com', '+79634578212', 'PL1892'),
(3, 'Alex', 28, 'Alexword@gmail.com', '+79505553322', 'PL3221'),
(4, 'Poli', 31, 'pos@gmail.com', '+79644694243', 'PL456');

-- 4. Заполняем автомобили
INSERT INTO "Gerasimov".cars (cars_id, make, model, year, unique_code, mileage) VALUES
(1, 'Toyota', 'Camry', 2020, 'VIN-TY-0320', 40000),
(2, 'BMW', 'm5', 2024, 'VIN-BM-212', 20000),
(3, 'Hyundai', 'Solaris', 2019, 'VIN-HD-47701', 60000),
(4, 'Kia', 'Rio', 2018, 'VIN-KA-777', 112345);

-- 5. Заполняем аренды
INSERT INTO "Gerasimov".rentals (rental_id, clients_id, car_id, tariff_id, status_id, start_date, end_date, actual_end_date, start_mileage, end_mileage) VALUES
(1, 1, 1, 3, 1, '2025-10-20', '2025-10-26', NULL, 40000, NULL),
(2, 2, 2, 4, 3, '2025-10-15', '2025-10-19', '2025-10-19', 20000, 22000),
(3, 3, 3, 2, 1, '2025-10-19', '2025-10-29', NULL, 60000, NULL),
(4, 4, 4, 1, 1, '2025-10-17', '2025-10-29', '2025-10-24', 112345, NULL);

-- 6. Заполняем платежи
INSERT INTO "Gerasimov".pay (pay_id, rental_id, pay_amount, pay_date, pay_method, status_pay) VALUES
(1, 1, 9000, '2025-10-20', 'карта', 'оплачено'),
(2, 2, 10400, '2025-10-19', 'наличные', 'оплачено'),
(3, 3, 13000, '2025-10-19', 'карта', 'обрабатывается'),
(4, 4, 8400, '2025-10-17', 'карта', 'оплачено');
```
### Содержательный SELECT запрос с JOIN (3+ таблицы)
```sql
SELECT 
  c.name AS client_name,
  ca.make || ' ' || ca.model AS car,
  t.name_tariff AS tariff,
  p.pay_amount,
  rs.status_name
FROM "Gerasimov".rentals r
JOIN "Gerasimov".clients c ON r.clients_id = c.clients_id
JOIN "Gerasimov".cars ca ON r.car_id = ca.cars_id
JOIN "Gerasimov".tariff t ON r.tariff_id = t.tariff_id
JOIN "Gerasimov".rental_status rs ON r.status_id = rs.status_id
JOIN "Gerasimov".pay p ON r.rental_id = p.rental_id;
```
## Лабораторная работа 3.Представления и процедуры
### Создание представления
```sql
CREATE OR REPLACE VIEW "Gerasimov".vw_rentals_info AS
SELECT 
  c.name AS client_name,
  cr.make || ' ' || cr.model AS car,
  t.name_tariff AS tariff_name,   
  r.start_date,
  r.end_date,
  s.status_name AS rental_status
FROM "Gerasimov".rentals r
JOIN "Gerasimov".clients c ON r.clients_id = c.clients_id
JOIN "Gerasimov".cars cr ON r.car_id = cr.cars_id
JOIN "Gerasimov".rental_status s ON r.status_id = s.status_id
JOIN "Gerasimov".tariff t ON r.tariff_id = t.tariff_id;
```
**Назначение представления**
Представление объединяет данные из 5 реальных таблиц, чтобы показать удобную сводку по каждой аренде: кто арендовал какую машину, по какому тарифу, когда и в каком статусе.
### Создание функции 
```sql
CREATE OR REPLACE FUNCTION "Gerasimov".sort()
RETURNS TABLE (
    client_name text,
    car text,
    tariff_name text,
    start_date date,
    end_date date,
    rental_status text,
    rate_per_day numeric
)
LANGUAGE SQL
AS $$
    SELECT 
        v.client_name,
        v.car,
        v.tariff_name,
        v.start_date,
        v.end_date,
        v.rental_status,
        t.rate_per_day
    FROM "Gerasimov".vw_rentals_info v
    JOIN "Gerasimov".tariff t 
        ON v.tariff_name = t.name_tariff  
    ORDER BY t.rate_per_day DESC;
$$;
```
**Назначение функции**
Функция сортирует аренды по цене тарифа 
**Использоание представения**
```sql
SELECT * FROM "Gerasimov".vw_rentals_info;
```
**Использование функции**
```sql
SELECT * FROM "Gerasimov".sort();
```
## Лабораторная работа 4.Анализ производительности
### Генерация тестовых данных (20 000 записей)
```sql
INSERT INTO "Gerasimov".rentals
(rental_id, clients_id, car_id, tariff_id, start_date, end_date, status_id)
SELECT
  base.max_id + ROW_NUMBER() OVER () AS rental_id,
  (FLOOR(random() * 4) + 1)::INT AS clients_id,
  (FLOOR(random() * 4) + 1)::INT AS car_id,
  (FLOOR(random() * 4) + 1)::INT AS tariff_id,
  current_date - (FLOOR(random() * 180))::INT AS start_date,
  current_date AS end_date,
  1 AS status_id
FROM generate_series(1, 20000) AS gs(i)
CROSS JOIN (
  SELECT COALESCE(MAX(rental_id), 0) AS max_id
  FROM "Gerasimov".rentals
) AS base;
```
### Анализ плана выполнения
```sql
EXPLAIN ANALYZE
SELECT 
  t.name_tariff,
  COUNT(r.rental_id) AS rental_count,
  AVG(r.end_date - r.start_date) AS avg_days
FROM "Gerasimov".rentals r
JOIN "Gerasimov".tariff t ON r.tariff_id = t.tariff_id
WHERE r.start_date > current_date - 90
GROUP BY t.name_tariff
ORDER BY rental_count DESC;
```
### Создание индексов для оптимизации
```sql
CREATE INDEX rental_date_idx ON "Gerasimov".rentals (start_date);
CREATE INDEX rental_tariff_idx ON "Gerasimov".rentals (tariff_id);
```
## Лабораторная работа 5.Триггеры и аудит
### Таблица журнала аудита
```sql
CREATE TABLE "Gerasimov".audit (
  audit_id       SERIAL PRIMARY KEY,
  table_name     TEXT      NOT NULL,
  operation      TEXT      NOT NULL CHECK (operation IN ('INSERT','UPDATE','DELETE','DELETE (cascade)')),
  record_id      INT,
  old_values     JSONB,
  new_values     JSONB,
  changed_by     TEXT      NOT NULL DEFAULT CURRENT_USER,
  changed_at     TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Индексы для ускорения поиска в журнале
CREATE INDEX idx_audit_table    ON "Gerasimov".audit (table_name);
CREATE INDEX idx_audit_operation ON "Gerasimov".audit (operation);
CREATE INDEX idx_audit_time     ON "Gerasimov".audit (changed_at);
```
### Функция аудита
```sql
CREATE OR REPLACE FUNCTION "Gerasimov".audit_log_universal()
RETURNS TRIGGER AS $$
DECLARE
  pk_column_name TEXT;
  record_json    JSONB;
  pk_value       INT;
BEGIN
  -- Определяем имя первичного ключа динамически
  SELECT a.attname
  INTO pk_column_name
  FROM pg_index i
  JOIN pg_attribute a ON a.attrelid = i.indrelid AND a.attnum = ANY(i.indkey)
  WHERE i.indrelid = TG_RELID AND i.indisprimary
  LIMIT 1;

  -- Формируем JSON из строки
  IF TG_OP = 'INSERT' THEN
    record_json := to_jsonb(NEW);
    pk_value := (record_json ->> pk_column_name)::INT;
  ELSE
    record_json := to_jsonb(OLD);
    pk_value := (record_json ->> pk_column_name)::INT;
  END IF;

  -- Запись в журнал
  INSERT INTO "Gerasimov".audit (
    table_name, operation, record_id, old_values, new_values, changed_by
  ) VALUES (
    TG_TABLE_NAME,
    TG_OP,
    pk_value,
    CASE WHEN TG_OP IN ('UPDATE', 'DELETE') THEN record_json END,
    CASE WHEN TG_OP IN ('INSERT', 'UPDATE') THEN to_jsonb(NEW) END,
    CURRENT_USER
  );

  RETURN NULL;
END;
$$ LANGUAGE plpgsql;
```
### Триггеры аудита
```sql
-- На rentals
CREATE TRIGGER trg_audit_rentals
AFTER INSERT OR UPDATE OR DELETE ON "Gerasimov".rentals
FOR EACH ROW EXECUTE FUNCTION "Gerasimov".audit_log_universal();

-- На clients
CREATE TRIGGER trg_audit_clients
AFTER INSERT OR UPDATE OR DELETE ON "Gerasimov".clients
FOR EACH ROW EXECUTE FUNCTION "Gerasimov".audit_log_universal();

-- На pay
CREATE TRIGGER trg_audit_pay
AFTER INSERT OR UPDATE OR DELETE ON "Gerasimov".pay
FOR EACH ROW EXECUTE FUNCTION "Gerasimov".audit_log_universal();
```
### Функция каскадного удаления
```sql
CREATE OR REPLACE FUNCTION "Gerasimov".cascade_delete_client()
RETURNS TRIGGER AS $$
DECLARE
  r RECORD;
BEGIN
  FOR r IN  
    SELECT rental_id  
    FROM "Gerasimov".rentals  
    WHERE clients_id = OLD.clients_id
  LOOP
    -- Логируем каскадное удаление аренды
    INSERT INTO "Gerasimov".audit (table_name, operation, record_id, changed_by)
    VALUES ('rentals', 'DELETE (cascade)', r.rental_id, CURRENT_USER);

    -- Удаляем связанные платежи и логируем их
    INSERT INTO "Gerasimov".audit (table_name, operation, record_id, changed_by)
    SELECT 'pay', 'DELETE (cascade)', pay_id, CURRENT_USER
    FROM "Gerasimov".pay  
    WHERE rental_id = r.rental_id;

    DELETE FROM "Gerasimov".pay WHERE rental_id = r.rental_id;

    -- Удаляем аренду
    DELETE FROM "Gerasimov".rentals WHERE rental_id = r.rental_id;
  END LOOP;

  RETURN OLD;
END;
$$ LANGUAGE plpgsql;
```
### Триггер каскадного удаления
```sql
CREATE TRIGGER trg_cascade_delete_client
BEFORE DELETE ON "Gerasimov".clients
FOR EACH ROW
EXECUTE FUNCTION "Gerasimov".cascade_delete_client();
```
### Проверка
```sql
-- Вставка тестового клиента
INSERT INTO "Gerasimov".clients (clients_id, name, age, email, phone, driver_license)
VALUES (1000, 'Тест', 30, 'test@mail.ru', '+7999', 'AB1000');

-- Аренда
INSERT INTO "Gerasimov".rentals  
(rental_id, clients_id, car_id, tariff_id, status_id, start_date, end_date)
VALUES (43000, 1000, 1, 1, 1, CURRENT_DATE - 1, CURRENT_DATE);

-- Платёж
INSERT INTO "Gerasimov".pay (pay_id, rental_id, pay_amount, pay_date, pay_method, status_pay)
VALUES (30000, 43000, 5000, CURRENT_DATE, 'карта', 'оплачено');

-- Обновление аренды
UPDATE "Gerasimov".rentals SET end_date = end_date + 2 WHERE rental_id = 43000;

-- Удаление клиента (запустит каскад)
DELETE FROM "Gerasimov".clients WHERE clients_id = 1000;

-- Просмотр журнала по тестовым записям
SELECT * FROM "Gerasimov".audit
WHERE record_id IN (1000, 43000, 30000)
ORDER BY changed_at;
```
