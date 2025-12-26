# Vehicle Booking System – SQL Assignment

## 1. Enum Definitions

```sql
CREATE TYPE user_role_enum AS ENUM ('admin', 'customer');
CREATE TYPE vehicle_type_enum AS ENUM ('car', 'bike', 'truck');
CREATE TYPE vehicle_status_enum AS ENUM ('available', 'rented', 'maintenance');
CREATE TYPE booking_status_enum AS ENUM ('pending', 'confirmed', 'completed', 'cancelled');
```

---

## 2. Table Creation

### Users Table

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    user_role user_role_enum NOT NULL DEFAULT 'customer',
    name VARCHAR(60) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone_number VARCHAR(20) NOT NULL
);
```

### Vehicles Table

```sql
CREATE TABLE vehicles (
    id SERIAL PRIMARY KEY,
    vehicle_name VARCHAR(100) NOT NULL,
    vehicle_type vehicle_type_enum NOT NULL,
    registration_number VARCHAR(100) UNIQUE NOT NULL,
    rental_price_per_day INT NOT NULL,
    availability_status vehicle_status_enum NOT NULL DEFAULT 'available'
);
```

### Bookings Table

```sql
CREATE TABLE bookings (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL,
    vehicle_id INT NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    booking_status booking_status_enum NOT NULL DEFAULT 'pending',
    total_cost INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_booking_user FOREIGN KEY (user_id) REFERENCES users(id),
    CONSTRAINT fk_booking_vehicle FOREIGN KEY (vehicle_id) REFERENCES vehicles(id),
    CONSTRAINT chk_valid_dates CHECK (end_date >= start_date)
);
```

---

## 3. Sample Data Insertion

### Users Data

```sql
INSERT INTO users (user_role, name, email, password, phone_number) VALUES
('customer', 'Rafiq Ahmed', 'rafiq@example.com', 'hashedpass1', '01710000001'),
('customer', 'Sultana Begum', 'sultana@example.com', 'hashedpass2', '01710000002'),
('admin', 'Admin User', 'admin@example.com', 'hashedpass3', '01710000003'),
('customer', 'Nabila Yasmin', 'nabila@example.com', 'hashedpass4', '01710000004'),
('customer', 'Sajib Hossain', 'sajib@example.com', 'hashedpass5', '01710000005'),
('customer', 'Jannatul Ferdous', 'jannatul@example.com', 'hashedpass6', '01710000006'),
('customer', 'Rahat Khan', 'rahat@example.com', 'hashedpass7', '01710000007'),
('admin', 'Super Admin', 'superadmin@example.com', 'hashedpass8', '01710000008'),
('customer', 'Mousumi Akter', 'mousumi@example.com', 'hashedpass9', '01710000009'),
('customer', 'Imran Ali', 'imran@example.com', 'hashedpass10', '01710000010');
```

### Vehicles Data

```sql
INSERT INTO vehicles (vehicle_name, vehicle_type, registration_number, rental_price_per_day, availability_status) VALUES
('Toyota Corolla', 'car', 'ABC-1234', 3000, 'available'),
('Honda Activa', 'bike', 'XYZ-5678', 500, 'available'),
('Tata Truck', 'truck', 'TRK-9876', 7000, 'maintenance'),
('Suzuki Swift', 'car', 'CAR-4321', 2800, 'rented'),
('Yamaha FZ', 'bike', 'BIK-1122', 600, 'available'),
('Isuzu D-Max', 'truck', 'TRK-3344', 6500, 'available'),
('Honda Civic', 'car', 'CAR-5566', 3200, 'available'),
('Bajaj Pulsar', 'bike', 'BIK-7788', 550, 'maintenance'),
('Ford Ranger', 'truck', 'TRK-9900', 7200, 'available'),
('Nissan Altima', 'car', 'CAR-2211', 3100, 'rented');
```

### Bookings Data

```sql
INSERT INTO bookings (user_id, vehicle_id, start_date, end_date, booking_status, total_cost) VALUES
(1, 1, '2025-12-01', '2025-12-05', 'confirmed', 15000),
(2, 2, '2025-12-03', '2025-12-04', 'pending', 1000),
(3, 3, '2025-12-10', '2025-12-15', 'completed', 35000),
(4, 4, '2025-12-12', '2025-12-14', 'cancelled', 0),
(5, 5, '2025-12-20', '2025-12-22', 'confirmed', 3600),
(6, 6, '2025-12-18', '2025-12-19', 'pending', 13000),
(7, 7, '2025-12-25', '2025-12-27', 'completed', 9600),
(8, 8, '2025-12-28', '2025-12-30', 'confirmed', 1650),
(9, 9, '2025-12-05', '2025-12-07', 'cancelled', 0),
(10, 10, '2025-12-08', '2025-12-12', 'confirmed', 12400);
```

---

## 4. SQL Queries

### Query 1: Booking Info with Customer & Vehicle Name

```sql
SELECT
    u.name AS customer_name,
    v.vehicle_name
FROM bookings b
INNER JOIN users u ON b.user_id = u.id
INNER JOIN vehicles v ON b.vehicle_id = v.id;
```

### Query 2: Vehicles That Have Never Been Booked (Using NOT EXISTS)

```sql
SELECT *
FROM vehicles v
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings b
    WHERE b.vehicle_id = v.id
);
```

### Query 3: Available Vehicles of a Specific Type (Cars)

```sql
SELECT *
FROM vehicles
WHERE availability_status = 'available'
  AND vehicle_type = 'car';
```

### Query 4: Vehicles with More Than 2 Bookings

```sql
SELECT
    v.id AS vehicle_id,
    v.vehicle_name,
    COUNT(b.id) AS total_bookings
FROM vehicles v
INNER JOIN bookings b ON b.vehicle_id = v.id
GROUP BY v.id, v.vehicle_name
HAVING COUNT(b.id) > 2;
```

---

## 5. Notes

* Database: PostgreSQL
* Concepts Covered: ENUM, Constraints, JOIN, GROUP BY, HAVING, NOT EXISTS
* This project is prepared for academic assignment submission and GitHub upload.
