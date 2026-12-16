CREATE TABLE IF NOT EXISTS "Locations" (
    "id_p" SERIAL PRIMARY KEY,
    "address" TEXT,
    "id_o" INTEGER,
    "id_a" INTEGER
);

CREATE TABLE IF NOT EXISTS "Administrators" (
    "id_a" SERIAL PRIMARY KEY,
    "last_name" TEXT,
    "first_name" TEXT,
    "phone" CHAR(14) DEFAULT '+7('
);

CREATE TABLE IF NOT EXISTS "Clients" (
    "id_client" SERIAL PRIMARY KEY,
    "last_name" TEXT,
    "first_name" TEXT,
    "phone" CHAR(14) DEFAULT '+7('
);

CREATE TABLE IF NOT EXISTS "Equipment" (
    "id_o" SERIAL PRIMARY KEY,
    "name" TEXT,
    "quantity" INTEGER
);

CREATE TABLE IF NOT EXISTS "Class_type" (
    "id_v" SERIAL PRIMARY KEY,
    "class_name" TEXT,
    "duration_min" INTEGER
);

CREATE TABLE IF NOT EXISTS "Yoga_coach" (
    "id_i" SERIAL PRIMARY KEY,
    "last_name" TEXT,
    "first_name" TEXT,
    "experience_years" INTEGER
);

CREATE TABLE IF NOT EXISTS "Schedule" (
    "id_s" SERIAL PRIMARY KEY,
    "class_date" DATE,
    "class_time" TIME,
    "id_p" INTEGER,
    "id_v" INTEGER,
    "id_i" INTEGER
);

CREATE TABLE IF NOT EXISTS "Subscriptions" (
    "id_sub" SERIAL PRIMARY KEY,
    "title" TEXT,
    "price" NUMERIC,
    "classes_count" INTEGER
);

CREATE TABLE IF NOT EXISTS "Payments" (
    "id_pay" SERIAL PRIMARY KEY,
    "pay_date" DATE,
    "amount" NUMERIC,
    "id_client" INTEGER,
    "id_sub" INTEGER
);

CREATE TABLE IF NOT EXISTS "Attendance" (
    "id_att" SERIAL PRIMARY KEY,
    "id_client" INTEGER,
    "id_s" INTEGER,
    "status" TEXT
);


ALTER TABLE "docher-table"
ADD FOREIGN KEY ("key") REFERENCES "mane table" ("mane key")
ON UPDATE NO ACTION ON DELETE NO ACTION;

\d administrators;
\d "Clients";
\d "Class_type"

ALTER USER readonly_role WITH LOGIN PASSWORD '3333';
ALTER DATABASE yoga OWNER TO postgres;

CREATE USER tasha WITH PASSWORD '1234';
ALTER DATABASE yoga OWNER TO tasha

CREATE USER readonly_role WITH PASSWORD '3333';
ALTER DATABASE yoga OWNER TO readonly_role

CREATE USER postgres WITH PASSWORD '5555';
ALTER DATABASE yoga OWNER TO postgres

GRANT CONNECT ON DATABASE yoga TO readonly_role;
GRANT USAGE ON SCHEMA public TO readonly_role;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_role;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO readonly_role;

GRANT CONNECT ON DATABASE yoga TO postgres;
GRANT USAGE, CREATE ON SCHEMA public TO postgres;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO postgres;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO postgres;


INSERT INTO "Locations" ("id_p", "address") VALUES
(1, 'Санкт-Петербург, Невский проспект, дом 45, литера А'),
(2, 'Санкт-Петербург, Васильевский остров, 7-я линия, дом 22'),
(3, 'Санкт-Петербург, Московский проспект, дом 110, корпус 2'),
(4, 'Санкт-Петербург, улица Рубинштейна, дом 20'),
(5, 'Санкт-Петербург, проспект Энгельса, дом 141'),
(6, 'Санкт-Петербург, Каменноостровский проспект, дом 42'),
(7, 'Санкт-Петербург, улица Беринга, дом 34, корпус 1'),
(8, 'Санкт-Петербург, набережная реки Фонтанки, дом 123'),
(9, 'Санкт-Петербург, улица Жуковского, дом 67'),
(10, 'Санкт-Петербург, проспект Ветеранов, дом 189');

INSERT INTO "Administrators" ("id_a", "last_name", "first_name", "phone") VALUES
(1, 'Смирнова', 'Анна', '+7(911)1112233'),
(2, 'Волков', 'Дмитрий', '+7(911)2223344'),
(3, 'Козлова', 'Елена', '+7(911)3334455'),
(4, 'Морозов', 'Сергей', '+7(911)4445566'),
(5, 'Новикова', 'Ольга', '+7(911)5556677'),
(6, 'Соколов', 'Павел', '+7(911)6667788'),
(7, 'Лебедева', 'Татьяна', '+7(911)7778899'),
(8, 'Попов', 'Андрей', '+7(911)8889900'),
(9, 'Васильева', 'Наталья', '+7(911)9990011'),
(10, 'Зайцев', 'Максим', '+7(911)1012030');

INSERT INTO "Equipment" ("id_o", "name", "quantity") VALUES
(1, 'Коврики для йоги каучуковые', 50),
(2, 'Опорные блоки из пробки', 80),
(3, 'Гамаки для аэройоги', 20),
(4, 'Ремни для растяжки хлопковые', 60),
(5, 'Болстеры (валики) с гречихой', 30),
(6, 'Колеса для йоги (Йога-вил)', 15),
(7, 'Подушки для медитации (Дзафу)', 25),
(8, 'Пледы для шавасаны флисовые', 45),
(9, 'Массажные роллы МФР', 35),
(10, 'Тибетские поющие чаши', 10);

INSERT INTO "Locations" ("id_p", "address", "id_o", "id_a") VALUES
(1, 'Санкт-Петербург, Невский проспект, дом 45, литера А', 1, 1),
(2, 'Санкт-Петербург, Васильевский остров, 7-я линия, дом 22', 2, 2),
(3, 'Санкт-Петербург, Московский проспект, дом 110, корпус 2', 3, 3),
(4, 'Санкт-Петербург, улица Рубинштейна, дом 20', 4, 4),
(5, 'Санкт-Петербург, проспект Энгельса, дом 141', 5, 5),
(6, 'Санкт-Петербург, Каменноостровский проспект, дом 42', 6, 6),
(7, 'Санкт-Петербург, улица Беринга, дом 34, корпус 1', 7, 7),
(8, 'Санкт-Петербург, набережная реки Фонтанки, дом 123', 8, 8),
(9, 'Санкт-Петербург, улица Жуковского, дом 67', 9, 9),
(10, 'Санкт-Петербург, проспект Ветеранов, дом 189', 10, 10);

INSERT INTO "Class_type" ("id_v", "class_name", "duration_min") VALUES
(1, 'Хатха-йога', 60),
(2, 'Аштанга-йога', 90),
(3, 'Йога в гамаках (Аэройога)', 60),
(4, 'Кундалини-йога', 75),
(5, 'Инь-йога (растяжка и расслабление)', 60),
(6, 'Йога-нидра и медитация', 45),
(7, 'Виньяса-флоу', 60),
(8, 'Йога для беременных', 60),
(9, 'Здоровая спина (Йогатерапия)', 60),
(10, 'Силовая йога (Power Yoga)', 75);

INSERT INTO "Yoga_coach" ("id_i", "last_name", "first_name", "experience_years") VALUES
(1, 'Иванова', 'Мария', 8),
(2, 'Петров', 'Алексей', 6),
(3, 'Сидорова', 'Екатерина', 11),
(4, 'Кузнецов', 'Игорь', 4),
(5, 'Федорова', 'Светлана', 9),
(6, 'Михайлов', 'Артем', 5),
(7, 'Александрова', 'Юлия', 7),
(8, 'Романов', 'Денис', 12),
(9, 'Николаева', 'Дарья', 3),
(10, 'Орлов', 'Кирилл', 10);

INSERT INTO "Clients" ("id_client", "last_name", "first_name", "phone") VALUES
(1, 'Белова', 'Виктория', '+7(921)1234567'),
(2, 'Громов', 'Александр', '+7(921)2345678'),
(3, 'Тарасова', 'Ксения', '+7(921)3456789'),
(4, 'Комаров', 'Никита', '+7(921)4567890'),
(5, 'Киселева', 'Алина', '+7(921)5678901'),
(6, 'Макаров', 'Владимир', '+7(921)6789012'),
(7, 'Андреева', 'Полина', '+7(921)7890123'),
(8, 'Захаров', 'Евгений', '+7(921)8901234'),
(9, 'Борисова', 'Марина', '+7(921)9012345'),
(10, 'Степанов', 'Роман', '+7(921)0123456');

INSERT INTO "Subscriptions" ("id_sub", "title", "price", "classes_count") VALUES
(1, 'Пробное занятие', 500.00, 1),
(2, 'Разовое посещение', 900.00, 1),
(3, 'Мини (4 занятия на 30 дней)', 3200.00, 4),
(4, 'Базовый (8 занятий на 30 дней)', 5800.00, 8),
(5, 'Оптимальный (12 занятий на 45 дней)', 8100.00, 12),
(6, 'Интенсив (16 занятий на 60 дней)', 10200.00, 16),
(7, 'Безлимит на 1 месяц', 9500.00, 30),
(8, 'Безлимит на 3 месяца', 24000.00, 90),
(9, 'Утренний абонемент (8 занятий до 16:00)', 4600.00, 8),
(10, 'Индивидуальное занятие с тренером', 3500.00, 1);

INSERT INTO "Schedule" ("id_s", "class_date", "class_time", "id_p", "id_v", "id_i") VALUES
(1, '2026-11-27', '09:00:00', 1, 1, 1),
(2, '2026-11-27', '11:00:00', 2, 3, 3),
(3, '2026-11-27', '18:30:00', 3, 2, 2),
(4, '2026-11-28', '10:00:00', 4, 5, 5),
(5, '2026-11-28', '12:30:00', 5, 9, 7),
(6, '2026-11-28', '19:00:00', 6, 7, 4),
(7, '2026-11-29', '10:30:00', 7, 8, 9),
(8, '2026-11-29', '14:00:00', 8, 4, 8),
(9, '2026-11-30', '17:30:00', 9, 10, 6),
(10, '2026-11-30', '20:00:00', 10, 6, 10);

INSERT INTO "Payments" ("id_pay", "pay_date", "amount", "id_client", "id_sub") VALUES
(1, '2026-11-15', 5800.00, 1, 4),
(2, '2026-11-16', 9500.00, 2, 7),
(3, '2026-11-17', 3200.00, 3, 3),
(4, '2026-11-18', 8100.00, 4, 5),
(5, '2026-11-19', 500.00, 5, 1),
(6, '2026-11-20', 24000.00, 6, 8),
(7, '2026-11-21', 4600.00, 7, 9),
(8, '2026-11-22', 900.00, 8, 2),
(9, '2026-11-23', 10200.00, 9, 6),
(10, '2026-11-24', 3500.00, 10, 10);

INSERT INTO "Attendance" ("id_att", "id_client", "id_s", "status") VALUES
(1, 1, 1, 'Посетил'),
(2, 2, 2, 'Посетил'),
(3, 3, 3, 'Записан'),
(4, 4, 4, 'Записан'),
(5, 5, 5, 'Отменено'),
(6, 6, 6, 'Посетил'),
(7, 7, 7, 'Записан'),
(8, 8, 8, 'Не явился'),
(9, 9, 9, 'Записан'),
(10, 10, 10, 'Записан');

SELECT * FROM "Locations"

SELECT * FROM "Locations"
ORDER BY "address" ASC;

SELECT * FROM "Locations"
ORDER BY "address" DESC;


SELECT * FROM "Locations" ORDER BY "address" ASC;
SELECT * FROM "Equipment" ORDER BY "name" ASC;
SELECT * FROM "Clients" ORDER BY "last_name" ASC;
SELECT * FROM "Administrators" ORDER BY "last_name" ASC;
SELECT * FROM "Yoga_coach" ORDER BY "experience_years" ASC;

SELECT * FROM "Locations" ORDER BY "address" DESC;
SELECT * FROM "Equipment" ORDER BY "name" DESC;
SELECT * FROM "Clients" ORDER BY "last_name" DESC;
SELECT * FROM "Administrators" ORDER BY "last_name" DESC;
SELECT * FROM "Yoga_coach" ORDER BY "experience_years" DESC;

//добавление столбиков в таблицу
ALTER TABLE "Clients" ADD COLUMN email TEXT;
ALTER TABLE "Equipment" ADD COLUMN manufacturer TEXT;
ALTER TABLE "Schedule" ADD COLUMN max_capacity INTEGER;

//Обновим данные в существующих записях
UPDATE "Clients" SET email = 'belova@mail.ru' WHERE id_client = 1;
UPDATE "Equipment" SET manufacturer = 'Manduka' WHERE id_o = 1;
UPDATE "Schedule" SET max_capacity = 15 WHERE id_s = 1;

//Проверка
SELECT * FROM "Clients"; SELECT * FROM "Equipment"; SELECT * FROM "Schedule";

//Удаление записи
DELETE FROM "Attendance" WHERE id_att = 10;

//Удаление по условию
DELETE FROM "Payments" WHERE amount < 1000;

//Удаление самой таблицы
DROP TABLE имя_таблицы;

//Команда SELECT * означает «выбрать все столбцы». FROM "Имя" указывает, из какой таблицы брать данные. Звездочка * — это подстановочный знак для всех полей.
SELECT * FROM "Clients";
SELECT * FROM "Equipment";

//вывод только 5 строк
SELECT * FROM "Yoga_coach" LIMIT 5;

//Выведет клиентов с ID больше 5
SELECT * FROM "Clients" WHERE id_client > 5;

//Выведет только тренеров с указанными фамилиями
SELECT * FROM "Yoga_coach" WHERE last_name IN ('Иванова', 'Петров');

//Выведет абонементы дороже 5000 руб., в которых меньше 10 занятий
SELECT * FROM "Subscriptions" WHERE price >= 5000 AND classes_count < 10;

//Посчитает общее количество клиентов
SELECT COUNT(*) FROM "Clients";

//Посчитает среднюю стоимость всех абонементов
SELECT AVG(price) FROM "Subscriptions";

//Посчитает количество абонементов и покажет максимальную цену среди них
SELECT COUNT(*), MAX(price) FROM "Subscriptions";


//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

//5 запросов с COUNT (подсчет строк)
SELECT COUNT(*) FROM "Clients";
SELECT COUNT(*) FROM "Yoga_coach";
SELECT COUNT(*) FROM "Equipment";
SELECT COUNT(*) FROM "Payments";
SELECT COUNT(*) FROM "Locations";

//Функция SUM складывает все значения в указанном числовом столбце.
SELECT SUM(quantity) FROM "Equipment";
SELECT SUM(amount) FROM "Payments";
SELECT SUM(price) FROM "Subscriptions";
SELECT SUM(classes_count) FROM "Subscriptions";
SELECT SUM(experience_years) FROM "Yoga_coach";

//Функция AVG вычисляет среднее арифметическое значение столбца
SELECT AVG(price) FROM "Subscriptions";
SELECT AVG(experience_years) FROM "Yoga_coach";
SELECT AVG(amount) FROM "Payments";
SELECT AVG(quantity) FROM "Equipment";
SELECT AVG(duration_min) FROM "Class_type";

//Функция MIN находит самое маленькое значение в столбце
SELECT MIN(price) FROM "Subscriptions";
SELECT MIN(experience_years) FROM "Yoga_coach";
SELECT MIN(amount) FROM "Payments";
SELECT MIN(duration_min) FROM "Class_type";
SELECT MIN(quantity) FROM "Equipment";

//Функция MAX находит самое большое значение в столбце
SELECT MAX(price) FROM "Subscriptions";
SELECT MAX(experience_years) FROM "Yoga_coach";
SELECT MAX(amount) FROM "Payments";
SELECT MAX(duration_min) FROM "Class_type";
SELECT MAX(quantity) FROM "Equipment";

//Одновременное использование функций позволяет за один запрос узнать и количество записей, и их общую сумму
SELECT COUNT(*), SUM(amount) FROM "Payments";
SELECT COUNT(*), SUM(quantity) FROM "Equipment";
SELECT COUNT(*), SUM(price) FROM "Subscriptions";
SELECT COUNT(*), SUM(experience_years) FROM "Yoga_coach";
SELECT COUNT(*), SUM(id_p) FROM "Locations";

//Позволяет за раз узнать количество строк и среднее значение по ним.
SELECT COUNT(*), AVG(price) FROM "Subscriptions";
SELECT COUNT(*), AVG(experience_years) FROM "Yoga_coach";
SELECT COUNT(*), AVG(amount) FROM "Payments";
SELECT COUNT(*), AVG(quantity) FROM "Equipment";
SELECT COUNT(*), AVG(duration_min) FROM "Class_type";

//Функция склеивает текст из разных строк в одну длинную строку через разделитель.
SELECT STRING_AGG(last_name, ', ') FROM "Clients";
SELECT STRING_AGG(first_name, ', ') FROM "Yoga_coach";
SELECT STRING_AGG(name, ' | ') FROM "Equipment";
SELECT STRING_AGG(address, '; ') FROM "Locations";
SELECT STRING_AGG(class_name, ' - ') FROM "Class_type";

//Оператор OR требует выполнения хотя бы одного из условий. (Например, вывести классы, которые длятся 45 минут ИЛИ 90 минут).
SELECT * FROM "Clients" WHERE last_name = 'Белова' OR last_name = 'Громов';
SELECT * FROM "Subscriptions" WHERE price < 1000 OR classes_count = 1;
SELECT * FROM "Yoga_coach" WHERE experience_years < 5 OR experience_years > 10;
SELECT * FROM "Equipment" WHERE quantity < 20 OR quantity > 50;
SELECT * FROM "Class_type" WHERE duration_min = 45 OR duration_min = 90;

//Побитовое И проверяет наличие единицы в определенном бите числа. В данных примерах id & 1 = 1 фильтрует записи с нечетными ID, а id & 1 = 0 — с четными. Последний запрос ищет оборудование, у которого в количестве присутствует бит со значением 16 (например, 16, 48, 80).
SELECT * FROM "Clients" WHERE id_client & 1 = 1;
SELECT * FROM "Yoga_coach" WHERE id_i & 1 = 0;
SELECT * FROM "Subscriptions" WHERE id_sub & 1 = 1;
SELECT * FROM "Payments" WHERE id_pay & 1 = 0;
SELECT * FROM "Equipment" WHERE quantity & 16 = 16;



//Запросы объединяют данные из двух связанных таблиц по общему ключу (например, id_client). Выводятся только те записи, для которых есть соответствие в обеих таблицах.
SELECT c.last_name, p.amount FROM "Clients" c INNER JOIN "Payments" p ON c.id_client = p.id_client;

-- 2. Расписание и типы занятий
SELECT s.class_date, ct.class_name FROM "Schedule" s INNER JOIN "Class_type" ct ON s.id_v = ct.id_v;

-- 3. Расписание и тренеры
SELECT s.class_date, y.last_name FROM "Schedule" s INNER JOIN "Yoga_coach" y ON s.id_i = y.id_i;

-- 4. Посещения и расписание
SELECT a.status, s.class_date FROM "Attendance" a INNER JOIN "Schedule" s ON a.id_s = s.id_s;

-- 5. Локации и оборудование
SELECT l.address, e.name FROM "Locations" l INNER JOIN "Equipment" e ON l.id_o = e.id_o;



//Пояснение для отчета: Запросы выводят полный список записей из первой (левой) таблицы. Если для записи нет пары во второй (правой) таблице, то вместо её данных выводится NULL.
-- 1. Все клиенты и их платежи (если клиент не платил - сумма будет NULL)
SELECT c.last_name, p.amount FROM "Clients" c LEFT JOIN "Payments" p ON c.id_client = p.id_client;

-- 2. Все тренеры и их занятия (если тренер еще не ведет занятий)
SELECT y.last_name, s.class_date FROM "Yoga_coach" y LEFT JOIN "Schedule" s ON y.id_i = s.id_i;

-- 3. Все абонементы и платежи за них (если абонемент никто не купил)
SELECT sub.title, pay.amount FROM "Subscriptions" sub LEFT JOIN "Payments" pay ON sub.id_sub = pay.id_sub;

-- 4. Все локации и их администраторы
SELECT l.address, a.last_name FROM "Locations" l LEFT JOIN "Administrators" a ON l.id_a = a.id_a;

-- 5. Все оборудование и локации, где оно есть
SELECT e.name, l.address FROM "Equipment" e LEFT JOIN "Locations" l ON e.id_o = l.id_o;




//Используется цепочка соединений (например, Clients -> Attendance -> Schedule), чтобы за один запрос вытащить данные сразу из трех взаимосвязанных таблиц и увидеть полную картину (кто именно, когда и куда пришел).
-- 1. Клиент -> Посещение -> Расписание (кто, куда и на какое число записан)
SELECT c.last_name, a.status, s.class_date 
FROM "Clients" c
JOIN "Attendance" a ON c.id_client = a.id_client
JOIN "Schedule" s ON a.id_s = s.id_s;

-- 2. Расписание -> Тренер -> Тип занятия (какой класс, кто ведет, какая дата)
SELECT s.class_date, y.last_name AS coach, ct.class_name 
FROM "Schedule" s
JOIN "Yoga_coach" y ON s.id_i = y.id_i
JOIN "Class_type" ct ON s.id_v = ct.id_v;

-- 3. Платеж -> Клиент -> Абонемент (кто, сколько заплатил и за какой абонемент)
SELECT p.pay_date, c.last_name, sub.title 
FROM "Payments" p
JOIN "Clients" c ON p.id_client = c.id_client
JOIN "Subscriptions" sub ON p.id_sub = sub.id_sub;

///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

//Найти клиента с самой большой оплатой
SELECT last_name, first_name FROM "Clients" 
WHERE id_client = (SELECT id_client FROM "Payments" WHERE amount = (SELECT MAX(amount) FROM "Payments"));

//Найти тренера с максимальным стажем
SELECT last_name, first_name, experience_years FROM "Yoga_coach" 
WHERE experience_years = (SELECT MAX(experience_years) FROM "Yoga_coach");

//Вывести абонементы дешевле средней цены
SELECT title, price FROM "Subscriptions" 
WHERE price < (SELECT AVG(price) FROM "Subscriptions");

//Вывести клиентов, которые сделали хотя бы один платеж
SELECT last_name, first_name FROM "Clients" 
WHERE id_client IN (SELECT id_client FROM "Payments");

//Вывести тренеров, у которых есть занятия в расписании
SELECT last_name, first_name FROM "Yoga_coach" 
WHERE id_i IN (SELECT id_i FROM "Schedule");

//Посчитать количество тренеров со стажем более 5 лет
SELECT COUNT(*) AS "Опытные тренеры" 
FROM (SELECT id_i FROM "Yoga_coach" WHERE experience_years > 5) AS Experienced;




15
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
//Созданы два виртуальных представления view_high_salary и view_dept_managers. При обращении к ним SELECT * FROM view_high_salary; будет выполняться соответствующий запрос к базовым таблицам.
-- Представление 1: все сотрудники с зарплатой выше 50000
CREATE VIEW view_high_salary AS
SELECT employee_id, first_name, last_name, salary
FROM employees
WHERE salary > 50000;

-- Представление 2: список отделов с их руководителями
CREATE VIEW view_dept_managers AS
SELECT d.department_name, e.first_name || ' ' || e.last_name AS manager_name
FROM departments d
JOIN employees e ON d.manager_id = e.employee_id;

//Создано представление view_employees_bonus, в котором столбец bonus_amount не существует в таблице employees, а вычисляется на лету как 10% от зарплаты.
CREATE VIEW view_employees_bonus AS
SELECT
    employee_id,
    first_name,
    last_name,
    salary,
    salary * 0.10 AS bonus_amount  -- вычисляемый столбец
FROM employees;


//Создано представление view_salary_stats_by_dept, которое при каждом обращении вычисляет количество сотрудников, среднюю и максимальную зарплату по каждому отделу.
CREATE VIEW view_salary_stats_by_dept AS
SELECT
    department_id,
    COUNT(*) AS employee_count,
    AVG(salary) AS avg_salary,
    MAX(salary) AS max_salary
FROM employees
GROUP BY department_id;


//Представление view_high_salary пересоздано с добавленным столбцом hire_date. Все предыдущие столбцы сохранены в том же порядке.
CREATE OR REPLACE VIEW view_high_salary AS
SELECT
    employee_id,
    first_name,
    last_name,
    salary,
    hire_date  -- новый атрибут добавлен в конец
FROM employees
WHERE salary > 50000;


//Представление view_dept_managers полностью удалено из базы данных. Остальные представления остались нетронутыми.
DROP VIEW view_dept_managers;


//Создано материализованное представление mv_dept_salary_summary, которое хранит агрегированные данные по зарплатам отделов. Данные в нём «заморожены» на момент создания.
CREATE MATERIALIZED VIEW mv_dept_salary_summary AS
SELECT
    department_id,
    SUM(salary) AS total_salary,
    COUNT(*) AS total_employees
FROM employees
GROUP BY department_id;


//Запрос вернул перечень имён всех обычных (не материализованных) представлений, находящихся в схеме public. В результате вы увидите view_high_salary, view_employees_bonus, view_salary_stats_by_dept и другие созданные вами представления.
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'VIEW';


  //Запрос вывел описание столбцов для трёх указанных представлений: их имена, типы данных и порядковые номера. Это позволяет увидеть структуру каждого представления без выполнения самого запроса.
  SELECT
    table_name,
    column_name,
    data_type,
    ordinal_position
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name IN ('view_high_salary', 'view_employees_bonus', 'view_salary_stats_by_dept')
ORDER BY table_name, ordinal_position;



16
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
//Получены планы выполнения 5 запросов с фактическим временем. Запишите время выполнения каждого запроса — оно понадобится для сравнения в п.3.
EXPLAIN ANALYZE SELECT * FROM employees WHERE salary > 50000;

EXPLAIN ANALYZE SELECT e.first_name, e.last_name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name = 'IT';

EXPLAIN ANALYZE SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id;

EXPLAIN ANALYZE SELECT * FROM employees
WHERE hire_date BETWEEN '2020-01-01' AND '2023-12-31';

EXPLAIN ANALYZE SELECT * FROM employees
WHERE last_name LIKE 'S%';


//Создано 5 индексов. PostgreSQL выведет сообщение CREATE INDEX для каждого.
CREATE INDEX idx_employees_salary ON employees(salary);
CREATE INDEX idx_departments_name ON departments(department_name);
CREATE INDEX idx_employees_department_id ON employees(department_id);
CREATE INDEX idx_employees_hire_date ON employees(hire_date);
CREATE INDEX idx_employees_last_name ON employees(last_name);


//Получены новые планы. Вывод для отчёта: сравните actual time в каждом плане. Если время снизилось и появился Index Scan — индексы эффективны. Если план остался Seq Scan — либо таблица мала, либо индекс не подходит для данного типа запроса.
EXPLAIN ANALYZE SELECT * FROM employees WHERE salary > 50000;

EXPLAIN ANALYZE SELECT e.first_name, e.last_name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name = 'IT';

EXPLAIN ANALYZE SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id;

EXPLAIN ANALYZE SELECT * FROM employees
WHERE hire_date BETWEEN '2020-01-01' AND '2023-12-31';

EXPLAIN ANALYZE SELECT * FROM employees
WHERE last_name LIKE 'S%';


//Создан составной индекс по (department_id, salary). Он будет полезен для запросов вида WHERE department_id = X AND salary > Y или ORDER BY department_id, salary.
CREATE INDEX idx_employees_dept_salary ON employees(department_id, salary);

//Выведен список всех индексов таблицы employees с их полным определением.
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'employees';


//Выведена статистика сканирований по всем пользовательским индексам. Индексы с scan_count = 0 не используются планировщиком.
SELECT relname AS table_name,
       indexrelname AS index_name,
       idx_scan AS scan_count
FROM pg_stat_user_indexes
ORDER BY idx_scan;


//Получен размер каждого индекса и общий размер всех индексов таблицы employees.
-- Размер каждого индекса таблицы employees
SELECT indexname,
       pg_size_pretty(pg_relation_size(indexname::regclass)) AS index_size
FROM pg_indexes
WHERE tablename = 'employees';

-- Суммарный размер всех индексов таблицы employees
SELECT pg_size_pretty(pg_indexes_size('employees')) AS total_index_size;


17
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
//Создана функция get_avg_salary, принимающая ID отдела и возвращающая среднюю зарплату одним числом. При вызове вычисляется AVG(salary) и результат помещается в переменную avg_sal, которая возвращается через RETURN.
CREATE OR REPLACE FUNCTION get_avg_salary(dept_id integer)
RETURNS numeric AS $$
DECLARE
    avg_sal numeric;
BEGIN
    SELECT AVG(salary) INTO avg_sal
    FROM employees
    WHERE department_id = dept_id;
    RETURN avg_sal;
END;
$$ LANGUAGE plpgsql;

-- Вызов
SELECT get_avg_salary(1);


//Создана функция get_employees_by_dept, возвращающая таблицу из трёх столбцов. Внутри RETURN QUERY выполняет SELECT и возвращает все найденные строки как результирующий набор. Вызывается как таблица через FROM.
CREATE OR REPLACE FUNCTION get_employees_by_dept(dept_id integer)
RETURNS TABLE(emp_id integer, full_name text, salary numeric) AS $$
BEGIN
    RETURN QUERY
    SELECT employee_id, first_name || ' ' || last_name, salary
    FROM employees
    WHERE department_id = dept_id;
END;
$$ LANGUAGE plpgsql;

-- Вызов
SELECT * FROM get_employees_by_dept(1);


//Функция определяет категорию зарплаты сотрудника по ID. Ветвление IF/ELSIF/ELSE выбирает одну из четырёх категорий. Блок EXCEPTION перехватывает любые ошибки (например, неверный тип ID) и возвращает текст ошибки через SQLERRM, не прерывая выполнение.
CREATE OR REPLACE FUNCTION get_salary_category(emp_id integer)
RETURNS text AS $$
DECLARE
    sal numeric;
BEGIN
    SELECT salary INTO sal FROM employees WHERE employee_id = emp_id;

    IF sal IS NULL THEN
        RETURN 'Сотрудник не найден';
    ELSIF sal < 30000 THEN
        RETURN 'Низкая';
    ELSIF sal < 70000 THEN
        RETURN 'Средняя';
    ELSE
        RETURN 'Высокая';
    END IF;

EXCEPTION
    WHEN division_by_zero THEN
        RETURN 'Ошибка: деление на ноль';
    WHEN OTHERS THEN
        RETURN 'Ошибка: ' || SQLERRM;
END;
$$ LANGUAGE plpgsql;

-- Вызов
SELECT get_salary_category(1);


//Функция вычисляет процент премии в зависимости от зарплаты через CASE. Блок EXCEPTION обрабатывает no_data_found (нет сотрудника) и любые другие ошибки, возвращая отрицательный код или сообщение через RAISE NOTICE.
CREATE OR REPLACE FUNCTION calc_bonus_percent(emp_id integer)
RETURNS numeric AS $$
DECLARE
    sal numeric;
    bonus numeric;
BEGIN
    SELECT salary INTO sal FROM employees WHERE employee_id = emp_id;

    bonus := CASE
        WHEN sal >= 100000 THEN 20
        WHEN sal >= 70000  THEN 15
        WHEN sal >= 50000  THEN 10
        WHEN sal >= 30000  THEN 5
        ELSE 0
    END;

    RETURN bonus;

EXCEPTION
    WHEN no_data_found THEN
        RETURN -1;   -- сотрудник не найден
    WHEN OTHERS THEN
        RAISE NOTICE 'Ошибка: %', SQLERRM;
        RETURN -2;
END;
$$ LANGUAGE plpgsql;

-- Вызов
SELECT calc_bonus_percent(1);



//Создана функция с двумя параметрами по умолчанию. При вызове без аргументов min_salary = 0, dept_id = NULL (фильтр по отделу отключён благодаря dept_id IS NULL OR ...). Параметры можно передавать по позиции или по имени (get_employees(dept_id => 2)).
CREATE OR REPLACE FUNCTION get_employees(
    min_salary numeric DEFAULT 0,
    dept_id   integer DEFAULT NULL
)
RETURNS TABLE(emp_id integer, full_name text, salary numeric) AS $$
BEGIN
    RETURN QUERY
    SELECT employee_id, first_name || ' ' || last_name, salary
    FROM employees
    WHERE salary >= min_salary
      AND (dept_id IS NULL OR department_id = dept_id);
END;
$$ LANGUAGE plpgsql;

-- Вызовы:
SELECT * FROM get_employees();              -- все сотрудники (min_salary=0, dept=NULL)
SELECT * FROM get_employees(50000);         -- зарплата >= 50000
SELECT * FROM get_employees(30000, 2);      -- зарплата >= 30000 и отдел 2



//Созданы две функции с одинаковым именем find_employee, но с разными сигнатурами (integer и text). Это и есть перегрузка. При вызове find_employee(5) планировщик выбирает первую версию, при find_employee('Иванов') — вторую. Такой подход удобен, когда одна и та же логика поиска применяется к разным типам ключей.
-- Вариант 1: по ID сотрудника (integer)
CREATE OR REPLACE FUNCTION find_employee(p_id integer)
RETURNS TABLE(emp_id integer, full_name text) AS $$
BEGIN
    RETURN QUERY
    SELECT employee_id, first_name || ' ' || last_name
    FROM employees
    WHERE employee_id = p_id;
END;
$$ LANGUAGE plpgsql;

-- Вариант 2: по фамилии (text) — та же функция, другой тип параметра
CREATE OR REPLACE FUNCTION find_employee(p_last_name text)
RETURNS TABLE(emp_id integer, full_name text) AS $$
BEGIN
    RETURN QUERY
    SELECT employee_id, first_name || ' ' || last_name
    FROM employees
    WHERE last_name = p_last_name;
END;
$$ LANGUAGE plpgsql;

-- Вызовы — PostgreSQL выберет нужную версию по типу аргумента
SELECT * FROM find_employee(5);           -- вызовется версия с integer
SELECT * FROM find_employee('Иванов');    -- вызовется версия с text


18
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
//Установлено соединение с базой через psql.
psql -U postgres -d имя_вашей_бд


//В БД установлено расширение pg_cron (если ещё не было). Появится сообщение CREATE EXTENSION или NOTICE: extension "pg_cron" already exists.
CREATE EXTENSION IF NOT EXISTS pg_cron;


//Перезапущен PostgreSQL, чтобы планировщик pg_cron запустил фоновый процесс. Перед этим нужно выйти из psql (\q).
sudo systemctl restart postgresql-16


//Снова подключились к базе для продолжения работы.
psql -U postgres -d имя_вашей_бд


//Выведены все параметры pg_cron (например, cron.database_name, cron.timezone, cron.use_background_workers).
SELECT * FROM pg_settings WHERE name LIKE 'cron.%';


//В postgresql.auto.conf прописан часовой пояс планировщика — задания будут выполняться по московскому времени.
ALTER SYSTEM SET cron.timezone = 'Europe/Moscow';


//Включено использование фоновых процессов для параллельного выполнения заданий cron (повышает производительность).
ALTER SYSTEM SET cron.use_background_workers = on;


//PostgreSQL перечитал конфигурационные файлы без перезапуска. Изменения из п.6–7 вступили в силу.
SELECT pg_reload_conf();


//Создано задание log_time, выполняющееся каждую минуту. cron.schedule регистрирует его в таблице cron.job. Второй запрос выводит список всех заданий.
SELECT cron.schedule(
    'log_time',
    '* * * * *',
    'SELECT NOW() AS current_time'
);

SELECT * FROM cron.job;


//Повторный вызов cron.schedule с тем же именем перезаписывает расписание. cron.unschedule удаляет задание по имени.
-- Изменить расписание на "15-я минута каждого часа"
SELECT cron.schedule(
    'log_time',
    '15 * * * *',
    'SELECT NOW() AS current_time'
);

-- Удалить задание
SELECT cron.unschedule('log_time');


//Созданы три задания с разными расписаниями: ежедневно в 3:00, по пятницам в 18:30, 1-е число каждого месяца в 00:00. Запрос выводит их список.

Формат cron: мин час день месяц день_недели

    0 3 * * * — 03:00 ежедневно

    30 18 * * 5 — 18:30 по пятницам (5 = пятница)

    0 0 1 * * — 00:00 1-го числа
SELECT cron.schedule('daily_backup',   '0 3 * * *',   'SELECT 1');
SELECT cron.schedule('friday_report',  '30 18 * * 5', 'SELECT 1');
SELECT cron.schedule('monthly_stats',  '0 0 1 * *',   'SELECT 1');

SELECT jobid, jobname, schedule FROM cron.job;


//Выведена история запусков заданий. Поле status показывает success/failed; при ошибке текст — в return_message.
-- Последние 5 запусков
SELECT * FROM cron.job_run_details
ORDER BY start_time DESC LIMIT 5;

-- По конкретному заданию
SELECT * FROM cron.job_run_details
WHERE command LIKE '%daily_backup%'
ORDER BY start_time DESC;


//Создано задание, ежедневно в 02:00 выгружающее таблицу users в CSV-файл с датой в имени. Убедитесь, что у пользователя postgres есть права на каталог /var/lib/postgresql/backups/.
SELECT cron.schedule(
    'backup_users',
    '0 2 * * *',
    $$COPY users TO '/var/lib/postgresql/backups/users_$(date +\%Y\%m\%d).csv' WITH CSV$$
);


//Создано задание, каждое воскресенье в 00:00 удаляющее из таблицы logs записи старше 30 дней.
SELECT cron.schedule(
    'cleanup_logs',
    '0 0 * * 0',
    'DELETE FROM logs WHERE created_at < NOW() - INTERVAL ''30 days'''
);


//Каждый час (в 0-ю минуту) выполняется REFRESH MATERIALIZED VIEW для sales_summary — данные в MV актуализируются автоматически.
SELECT cron.schedule(
    'refresh_mv',
    '0 * * * *',
    'REFRESH MATERIALIZED VIEW sales_summary'
);


//Создана роль app_user, ей дан доступ к схеме cron и право вызывать cron.schedule. Последний запрос вернёт t (true), подтверждая наличие привилегии.
CREATE ROLE app_user LOGIN PASSWORD 'secure_password';
GRANT USAGE ON SCHEMA cron TO app_user;
GRANT EXECUTE ON FUNCTION cron.schedule(text, text, text) TO app_user;

SELECT has_function_privilege('app_user', 'cron.schedule(text, text, text)', 'EXECUTE');


//cron.unschedule удаляет конкретное задание; DELETE FROM cron.job массово удаляет задания по шаблону имени. Последний запрос возвращает количество оставшихся заданий.
-- Отключить (удалить) задание по имени
SELECT cron.unschedule('cleanup_logs');

-- Удалить все задания, начинающиеся с user_
DELETE FROM cron.job WHERE jobname LIKE 'user_%';

-- Проверка
SELECT COUNT(*) FROM cron.job;



19
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////


//Проверка текущего подключения к БД
\conninfo
или SELECT current_database(), current_user, inet_server_addr(), inet_server_port();


//Вывод списка всех БД на сервере
\l
или SELECT datname FROM pg_database;


//Вывод списка схем в текущей БД
\dn
или SELECT schema_name FROM information_schema.schemata;


//Вывод списка таблиц в схеме public
\dt public.*
или SELECT table_name FROM information_schema.tables WHERE table_schema='public';


//Просмотр деталей конкретной таблицы
\d имя_таблицы
или \d+ имя_таблицы (расширенно)


//Вывод привилегий в БД
\dp (привилегии на таблицы/представления)
или SELECT grantee, table_schema, table_name, privilege_type FROM information_schema.role_table_grants;


//Вывод функций в БД
\df
или SELECT routine_name, routine_type FROM information_schema.routines WHERE routine_schema='public';


//Вывод представлений в БД
\dv
или SELECT table_name FROM information_schema.views WHERE table_schema='public';


//Вывод всех ролей/пользователей в БД
\du
или SELECT rolname, rolsuper, rolcanlogin FROM pg_roles;


//Команда изменения приглашения (имя БД и пользователь)
\set PROMPT1 '%n@%/%R%# '
(отображает пользователь@база=#)


//Команда включения отображения времени выполнения запросов
\timing on
(повторный \timing — выключить)


//Команда перезагрузки настроек
SELECT pg_reload_conf();


//Вывод активных сеансов
SELECT pid, usename, datname, state, query FROM pg_stat_activity;


//Просмотр статистики по таблице
SELECT * FROM pg_stat_user_tables WHERE relname='имя_таблицы';


//Проверка использования дискового пространства
\l+ (размеры БД)
или SELECT pg_size_pretty(pg_database_size(current_database()));
для таблиц: SELECT relname, pg_size_pretty(pg_total_relation_size(relid)) FROM pg_catalog.pg_statio_user_tables ORDER BY pg_total_relation_size(relid) DESC;


//Команда получения справки по конкретной команде
\h ИМЯ_КОМАНДЫ (например, \h CREATE TABLE)
\? — справка по всем мета-командам psql


//Проверка незавершённых транзакций
SELECT pid, usename, state, query, xact_start FROM pg_stat_activity WHERE state LIKE 'idle in transaction%';
или SELECT * FROM pg_stat_activity WHERE state = 'idle in transaction';


20
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

//Подключились к серверу PostgreSQL под указанным пользователем (по умолчанию БД postgres).
psql -U ваш_пользователь -h localhost -p 5432


//Создана новая БД sales_dw (хранилище данных, схема «звезда»). Командой \c переключились на неё.

Схема «звезда»: в центре fact_sales (факты — продажи), вокруг — измерения dim_product, dim_date, dim_store.
CREATE DATABASE sales_dw;
\c sales_dw


//Создана таблица товаров. product_key — автоинкрементный суррогатный ключ (используется в фактах), product_id — исходный бизнес-ключ с ограничением UNIQUE.
CREATE TABLE dim_product (
    product_key SERIAL PRIMARY KEY,        -- суррогатный ключ
    product_id INT NOT NULL UNIQUE,        -- бизнес-ключ
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL,
    brand VARCHAR(50),
    unit_price NUMERIC(10, 2) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE
);


//Создан календарь. date_key — целочисленный ключ вида YYYYMMDD (удобен для фактов). Ограничения CHECK гарантируют корректность значений.
CREATE TABLE dim_date (
    date_key INT PRIMARY KEY,              -- YYYYMMDD
    full_date DATE NOT NULL UNIQUE,
    year INT NOT NULL,
    quarter INT NOT NULL CHECK (quarter BETWEEN 1 AND 4),
    month INT NOT NULL CHECK (month BETWEEN 1 AND 12),
    day INT NOT NULL CHECK (day BETWEEN 1 AND 31),
    day_of_week INT NOT NULL CHECK (day_of_week BETWEEN 1 AND 7),
    day_name VARCHAR(10) NOT NULL,
    month_name VARCHAR(10) NOT NULL
);


//Создана таблица магазинов с суррогатным ключом store_key и бизнес-ключом store_id.
CREATE TABLE dim_store (
    store_key SERIAL PRIMARY KEY,
    store_id INT NOT NULL UNIQUE,
    store_name VARCHAR(100) NOT NULL,
    city VARCHAR(50) NOT NULL,
    region VARCHAR(50),
    opening_date DATE
);


//Добавлены 3 товара. product_key заполняется автоматически через SERIAL.
INSERT INTO dim_product (product_id, product_name, category, brand, unit_price)
VALUES
(101, 'Ноутбук X1', 'Ноутбуки', 'TechBrand', 79990.00),
(102, 'Смартфон Y2', 'Смартфоны', 'MobileInc', 49990.00),
(103, 'Планшет Z3', 'Планшеты', 'TabCo', 29990.00);


//GENERATE_SERIES генерирует все даты 2025 года (365 строк). Для каждой вычисляются атрибуты календаря и вставляются в dim_date. ISODOW — день недели 1–7 (пн=1).
INSERT INTO dim_date (date_key, full_date, year, quarter, month, day, day_of_week, day_name, month_name)
SELECT
    TO_CHAR(d, 'YYYYMMDD')::INT,
    d,
    EXTRACT(YEAR FROM d),
    EXTRACT(QUARTER FROM d),
    EXTRACT(MONTH FROM d),
    EXTRACT(DAY FROM d),
    EXTRACT(ISODOW FROM d),
    TO_CHAR(d, 'Day'),
    TO_CHAR(d, 'Month')
FROM GENERATE_SERIES('2025-01-01', '2025-12-31', '1 day') AS d;


//Добавлены 2 магазина.
INSERT INTO dim_store (store_id, store_name, city, region)
VALUES
(201, 'Центральный магазин', 'Москва', 'Центральный'),
(202, 'Северный филиал', 'Санкт-Петербург', 'Северо-Западный');


//Создана таблица фактов. Три FOREIGN KEY ссылаются на суррогатные ключи измерений — классическая схема «звезда». CHECK гарантирует положительное количество и неотрицательную сумму.
CREATE TABLE fact_sales (
    sale_id SERIAL PRIMARY KEY,
    product_key INT NOT NULL REFERENCES dim_product(product_key),
    date_key INT NOT NULL REFERENCES dim_date(date_key),
    store_key INT NOT NULL REFERENCES dim_store(store_key),
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10, 2) NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    discount NUMERIC(4, 2) DEFAULT 0.00,
    CONSTRAINT chk_positive_amount CHECK (total_amount >= 0)
);


//CROSS JOIN даёт декартово произведение (товары × дни 1–10 января × магазины). Для каждой комбинации случайно генерируются количество и сумма. LIMIT 200 ограничивает объём.
INSERT INTO fact_sales (product_key, date_key, store_key, quantity, unit_price, total_amount)
SELECT
    p.product_key,
    d.date_key,
    s.store_key,
    (random() * 5 + 1)::INT,
    p.unit_price,
    p.unit_price * (random() * 5 + 1)
FROM dim_product p
CROSS JOIN (
    SELECT date_key
    FROM dim_date
    WHERE full_date BETWEEN '2025-01-01' AND '2025-01-10'
) d
CROSS JOIN dim_store s
LIMIT 200;


//Факты соединяются с измерениями, фильтр по январю 2025, группировка по категории. Выводятся: суммарные единицы, выручка и число транзакций по каждой категории, сортировка по выручке убыванию.
SELECT
    p.category,
    SUM(fs.quantity) AS total_units,
    ROUND(SUM(fs.total_amount), 2) AS total_revenue,
    COUNT(fs.sale_id) AS transaction_count
FROM fact_sales fs
JOIN dim_product p ON fs.product_key = p.product_key
JOIN dim_date d ON fs.date_key = d.date_key
WHERE d.full_date BETWEEN '2025-01-01' AND '2025-01-31'
GROUP BY p.category
ORDER BY total_revenue DESC;


//Аналогично предыдущему запросу, но группировка по магазинам. Фильтр по году/месяцу через атрибуты dim_date. LIMIT 3 оставляет три магазина с наибольшей выручкой.
SELECT
    s.store_name,
    s.city,
    SUM(fs.quantity) AS units_sold,
    ROUND(SUM(fs.total_amount), 2) AS revenue
FROM fact_sales fs
JOIN dim_store s ON fs.store_key = s.store_key
JOIN dim_date d ON fs.date_key = d.date_key
WHERE d.year = 2025 AND d.month = 1
GROUP BY s.store_key, s.store_name, s.city
ORDER BY revenue DESC
LIMIT 3;


21
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////





Подключитесь к своей базе данных, создайте и доработайте через CREATE OR REPLACE представление с группировкой данных и материализованное представление, создайте одиночный и составной индексы с замером времени выполнения запросов (EXPLAIN), проверкой их размера и статистики использования, напишите две функции PL/pgSQL (с ветвлением IF, значением DEFAULT и перехватом ошибок EXCEPTION) и автоматизируйте вызов одной из них в pg_cron с проверкой статуса succeeded, последующим удалением тестового задания и настройкой прав для нового пользователя.







