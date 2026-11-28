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


