# Лабораторная работа №7  
## Проектирование логической модели базы данных

**Студент:** Ким Спартак Игоревич  
**Группа:** БИС-23-3  
**Предметная область:** Гостиничный бизнес  

## Цель работы

Спроектировать логическую модель базы данных для информационной системы регистрации и заселения гостей в гостинице на основе предметной области, функциональных требований и TO-BE модели с учетом нормализации до 3НФ и требований целостности данных.

## 1. Выделенные сущности

На основе прошлых лабораторных работ в системе выделены следующие основные сущности:

- `Guest` — гость;
- `IdentityDocument` — документ гостя;
- `RoomType` — тип номера;
- `Room` — номер;
- `Booking` — бронирование;
- `Stay` — заселение;
- `Payment` — оплата;
- `User` — пользователь системы.

## 2. Обоснование выбора сущностей

Сущность `Guest` нужна для хранения карточки гостя.  
Сущность `IdentityDocument` вынесена отдельно, чтобы паспортные данные не дублировались в карточке гостя и могли храниться независимо.  
Сущности `RoomType` и `Room` разделены, чтобы характеристики типа номера не повторялись для каждого номера.  
Сущность `Booking` описывает факт бронирования, а `Stay` — факт реального заселения. Такое разделение позволяет отделить плановые данные от фактических.  
Сущность `Payment` хранит информацию об оплате проживания.  
Сущность `User` нужна для учета сотрудников системы и разграничения доступа.

## 3. Атрибуты сущностей

### Guest
- `guest_id` — PK, INTEGER
- `last_name` — VARCHAR(100), NOT NULL
- `first_name` — VARCHAR(100), NOT NULL
- `middle_name` — VARCHAR(100), NULL
- `birth_date` — DATE, NULL
- `phone` — VARCHAR(20), NULL
- `email` — VARCHAR(120), NULL
- `created_at` — DATETIME, NOT NULL

### IdentityDocument
- `document_id` — PK, INTEGER
- `guest_id` — FK, INTEGER, NOT NULL
- `document_type` — VARCHAR(30), NOT NULL
- `series` — VARCHAR(20), NULL
- `number` — VARCHAR(20), NOT NULL
- `issued_by` — VARCHAR(255), NULL
- `issue_date` — DATE, NULL

### RoomType
- `room_type_id` — PK, INTEGER
- `name` — VARCHAR(50), NOT NULL
- `capacity` — SMALLINT, NOT NULL
- `base_price` — DECIMAL(10,2), NOT NULL
- `description` — VARCHAR(255), NULL

### Room
- `room_id` — PK, INTEGER
- `room_type_id` — FK, INTEGER, NOT NULL
- `room_number` — VARCHAR(10), NOT NULL, UNIQUE
- `floor` — SMALLINT, NOT NULL
- `status` — VARCHAR(20), NOT NULL

### Booking
- `booking_id` — PK, INTEGER
- `booking_number` — VARCHAR(20), NOT NULL, UNIQUE
- `guest_id` — FK, INTEGER, NOT NULL
- `room_id` — FK, INTEGER, NULL
- `planned_check_in` — DATE, NOT NULL
- `planned_check_out` — DATE, NOT NULL
- `booking_status` — VARCHAR(20), NOT NULL
- `created_at` — DATETIME, NOT NULL

### Stay
- `stay_id` — PK, INTEGER
- `booking_id` — FK, INTEGER, NOT NULL, UNIQUE
- `room_id` — FK, INTEGER, NOT NULL
- `created_by_user_id` — FK, INTEGER, NOT NULL
- `check_in_at` — DATETIME, NOT NULL
- `check_out_at` — DATETIME, NULL
- `status` — VARCHAR(20), NOT NULL

### Payment
- `payment_id` — PK, INTEGER
- `stay_id` — FK, INTEGER, NOT NULL
- `amount` — DECIMAL(10,2), NOT NULL
- `paid_at` — DATETIME, NOT NULL
- `payment_method` — VARCHAR(30), NOT NULL
- `payment_status` — VARCHAR(20), NOT NULL
- `transaction_id` — VARCHAR(100), NULL, UNIQUE

### User
- `user_id` — PK, INTEGER
- `login` — VARCHAR(50), NOT NULL, UNIQUE
- `password_hash` — VARCHAR(255), NOT NULL
- `full_name` — VARCHAR(150), NOT NULL
- `role` — VARCHAR(30), NOT NULL
- `is_active` — BOOLEAN, NOT NULL

## 4. Связи между сущностями

- `Guest` 1:M `IdentityDocument`
- `Guest` 1:M `Booking`
- `RoomType` 1:M `Room`
- `Room` 1:M `Booking`
- `Booking` 1:1 `Stay`
- `Room` 1:M `Stay`
- `Stay` 1:M `Payment`
- `User` 1:M `Stay`

## 5. Ограничения и целостность

### Первичные ключи
Во всех таблицах используются суррогатные первичные ключи.

### Внешние ключи
Все логические связи между сущностями закреплены внешними ключами.

### Уникальные ограничения
- `Booking.booking_number`
- `Room.room_number`
- `User.login`
- `Payment.transaction_id`
- `IdentityDocument(document_type, series, number)`

### Nullable / Not Null
Обязательные поля используются для всех бизнес-критичных данных.  
NULL допускается только для необязательных атрибутов, например `middle_name`, `email`, `issue_date`, `check_out_at`, `transaction_id`, а также `room_id` в бронировании.

## 6. Нормализация до 3НФ

### 1НФ
Все поля атомарны, повторяющиеся группы отсутствуют.

### 2НФ
Все неключевые атрибуты полностью зависят от первичного ключа.

### 3НФ
Транзитивные зависимости устранены:
- характеристики типа номера вынесены в `RoomType`;
- паспортные данные вынесены в `IdentityDocument`;
- данные оплаты вынесены в `Payment`;
- факт заселения вынесен отдельно от бронирования в `Stay`.

## 7. Вывод

Спроектированная логическая модель базы данных соответствует предметной области гостиничного бизнеса, поддерживает основные функции системы и удовлетворяет требованиям нормализации до 3НФ. Модель обеспечивает целостность данных и может быть использована как основа для дальнейшего физического проектирования базы данных.

## ER-диаграмма

Файл с ER-диаграммой в PDF приложен отдельно.
