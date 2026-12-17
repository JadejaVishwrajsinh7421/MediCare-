# MediCare – Database ER Diagram & Requirements

> **Project:** MediCare – Smart Medicine Management Platform  
> **Database:** Microsoft SQL Server  
> **Backend:** ASP.NET Core Web API (.NET 10)  
> **Frontend:** React  
> **ORM:** Entity Framework Core  
> **Database scope:** 8 core tables

---

## 1. Project overview

MediCare is a medicine management platform that helps users maintain their personal medicine inventory, monitor medicine expiry and stock levels, receive dose reminders, and order medicines from registered pharmacy partners.

The system also allows pharmacies to maintain their medicine stock and receive customer orders.

### Main objectives

- Maintain a user's medicine inventory, including batch and expiry details.
- Calculate estimated remaining stock from quantity and daily usage.
- Schedule dose reminders and record whether a dose was taken, snoozed, or missed.
- Notify users about low stock and approaching expiry dates.
- Let users view pharmacy medicine availability and prices.
- Allow users to place medicine orders and track order/delivery status.

---

## 2. Scope and assumptions

This database design uses **8 core tables**. The following assumptions define the first version:

1. A user can maintain multiple medicine inventory records.
2. A medicine is a catalogue item. User-specific quantity, batch number, and expiry date are stored separately in `UserMedicines`.
3. A pharmacy is associated with a user account through `Pharmacies.UserId`.
4. A pharmacy can list many medicines, and a medicine can be listed by many pharmacies. `PharmacyMedicines` handles this many-to-many relationship.
5. One order is placed with one pharmacy. If items must be purchased from two pharmacies, create two orders.
6. An order contains one or more order items.
7. `OrderItems.UnitPrice` stores the price charged at the time of purchase. It must not depend on the pharmacy's current price.
8. `Orders.TotalAmount` stores the order total for the bill. It is calculated from its order items and updated whenever those items change.
9. `Notifications` supports general alerts, dose reminders, and order updates. `UserMedicineId` and `OrderId` are nullable because not every notification relates to a medicine dose or an order.
10. For the first version, dose times can be stored in `UserMedicines.DoseTimes` as a simple serialized value. This is a deliberate simplification; a separate dose-schedule table would be more flexible but would exceed the current 8-table scope.

---

## 3. Full ER diagram

The diagram shows all 8 tables, their principal attributes, primary keys, foreign keys, and relationships.

```mermaid
erDiagram
    USERS {
        int UserId PK
        nvarchar FullName
        nvarchar Email UK
        nvarchar PasswordHash
        nvarchar Phone
        nvarchar Role
        bit IsActive
        datetime2 CreatedAt
    }

    MEDICINES {
        int MedicineId PK
        nvarchar Name
        nvarchar Brand
        nvarchar Description
        nvarchar Strength
        nvarchar DosageForm
        datetime2 CreatedAt
    }

    USER_MEDICINES {
        int Id PK
        int UserId FK
        int MedicineId FK
        nvarchar BatchNumber
        date ExpiryDate
        int Quantity
        decimal DailyUsage
        nvarchar DoseTimes
        datetime2 AddedAt
    }

    PHARMACIES {
        int PharmacyId PK
        int UserId FK
        nvarchar Name
        nvarchar Address
        nvarchar Phone
        bit IsVerified
        datetime2 CreatedAt
    }

    PHARMACY_MEDICINES {
        int Id PK
        int PharmacyId FK
        int MedicineId FK
        decimal Price
        int StockQuantity
        datetime2 UpdatedAt
    }

    ORDERS {
        int OrderId PK
        int UserId FK
        int PharmacyId FK
        datetime2 OrderDate
        decimal TotalAmount
        nvarchar Status
        nvarchar DeliveryAddress
        nvarchar DeliveryStatus
        nvarchar PrescriptionUrl
        nvarchar PrescriptionStatus
    }

    ORDER_ITEMS {
        int Id PK
        int OrderId FK
        int MedicineId FK
        int Quantity
        decimal UnitPrice
    }

    NOTIFICATIONS {
        int NotificationId PK
        int UserId FK
        int UserMedicineId FK
        int OrderId FK
        nvarchar Message
        nvarchar Type
        bit IsRead
        datetime2 ScheduledAt
        nvarchar ActionStatus
        datetime2 CreatedAt
    }

    USERS ||--o{ USER_MEDICINES : owns
    MEDICINES ||--o{ USER_MEDICINES : identifies

    USERS ||--o| PHARMACIES : operates

    PHARMACIES ||--o{ PHARMACY_MEDICINES : lists
    MEDICINES ||--o{ PHARMACY_MEDICINES : appears_in

    USERS ||--o{ ORDERS : places
    PHARMACIES ||--o{ ORDERS : receives

    ORDERS ||--|{ ORDER_ITEMS : contains
    MEDICINES ||--o{ ORDER_ITEMS : ordered_as

    USERS ||--o{ NOTIFICATIONS : receives
    USER_MEDICINES o|--o{ NOTIFICATIONS : relates_to
    ORDERS o|--o{ NOTIFICATIONS : relates_to
```

### Relationship cardinalities

| Parent | Child | Cardinality | Meaning |
|---|---|---|---|
| `Users` | `UserMedicines` | 1 to many | A user can have many inventory records. |
| `Medicines` | `UserMedicines` | 1 to many | A catalogue medicine can appear in many users' inventories. |
| `Users` | `Pharmacies` | 1 to 0-or-1 | A user account may be linked to one pharmacy account. |
| `Pharmacies` | `PharmacyMedicines` | 1 to many | A pharmacy can list many medicines. |
| `Medicines` | `PharmacyMedicines` | 1 to many | A medicine can be listed by many pharmacies. |
| `Users` | `Orders` | 1 to many | A user can place many orders. |
| `Pharmacies` | `Orders` | 1 to many | A pharmacy can receive many orders. |
| `Orders` | `OrderItems` | 1 to many | An order contains one or more items. |
| `Medicines` | `OrderItems` | 1 to many | A medicine can appear in many order items. |
| `Users` | `Notifications` | 1 to many | A user can receive many notifications. |
| `UserMedicines` | `Notifications` | 1 to many, optional on notification | A dose or inventory notification may refer to an inventory record. |
| `Orders` | `Notifications` | 1 to many, optional on notification | An order notification may refer to an order. |

---

## 4. Table-by-table requirements

### 4.1 `Users`

**Purpose:** Stores login and profile information for customers, administrators, and pharmacy account holders.

| Column | Suggested SQL type | Rule | Description |
|---|---|---|---|
| `UserId` | `INT IDENTITY(1,1)` | PK | Unique user identifier. |
| `FullName` | `NVARCHAR(100)` | NOT NULL | User's full name. |
| `Email` | `NVARCHAR(256)` | UNIQUE, NOT NULL | Login email. |
| `PasswordHash` | `NVARCHAR(255)` | NOT NULL | Secure password hash; never store plain-text passwords. |
| `Phone` | `NVARCHAR(20)` | NULL allowed | Contact number. |
| `Role` | `NVARCHAR(30)` | NOT NULL | For example: `Customer`, `Admin`, `Pharmacy`. |
| `IsActive` | `BIT` | NOT NULL, default 1 | Whether the account is active. |
| `CreatedAt` | `DATETIME2` | NOT NULL | Account creation time. |

**Requirements and validation**
- Email must be unique.
- Passwords must be hashed by the backend before storage.
- Role values must be validated by the API.
- Role-based authorization must be enforced by the backend, not only by hiding frontend pages.

### 4.2 `Medicines`

**Purpose:** Stores the common medicine catalogue, independent of any user's stock or any pharmacy's stock.

| Column | Suggested SQL type | Rule | Description |
|---|---|---|---|
| `MedicineId` | `INT IDENTITY(1,1)` | PK | Unique medicine identifier. |
| `Name` | `NVARCHAR(150)` | NOT NULL | Medicine name. |
| `Brand` | `NVARCHAR(100)` | NULL allowed | Brand or manufacturer. |
| `Description` | `NVARCHAR(500)` | NULL allowed | General description. |
| `Strength` | `NVARCHAR(50)` | NULL allowed | For example, 650 mg. |
| `DosageForm` | `NVARCHAR(50)` | NULL allowed | For example, tablet, capsule, or syrup. |
| `CreatedAt` | `DATETIME2` | NOT NULL | Catalogue creation time. |

**Requirements and validation**
- Do not store an individual user's quantity or expiry date here.
- Avoid duplicate catalogue entries where practical; define a suitable business rule before adding a unique constraint.

### 4.3 `UserMedicines`

**Purpose:** Stores the medicines a user currently has at home. Each row represents a user's inventory/batch record.

| Column | Suggested SQL type | Rule | Description |
|---|---|---|---|
| `Id` | `INT IDENTITY(1,1)` | PK | Unique inventory record. |
| `UserId` | `INT` | FK, NOT NULL | References `Users.UserId`. |
| `MedicineId` | `INT` | FK, NOT NULL | References `Medicines.MedicineId`. |
| `BatchNumber` | `NVARCHAR(80)` | NULL allowed | Batch identifier printed on the pack. |
| `ExpiryDate` | `DATE` | NOT NULL | Expiry date of this batch. |
| `Quantity` | `INT` | NOT NULL, CHECK >= 0 | Current remaining units. |
| `DailyUsage` | `DECIMAL(8,2)` | NULL allowed | Estimated units consumed per day. |
| `DoseTimes` | `NVARCHAR(500)` | NULL allowed | Simple first-version representation of scheduled dose times. |
| `AddedAt` | `DATETIME2` | NOT NULL | Date/time the inventory entry was added. |

**Requirements and validation**
- A user can add multiple batches of the same medicine.
- Quantity must never be negative.
- Remaining-stock estimate can be calculated as `Quantity / DailyUsage` when `DailyUsage` is greater than zero.
- Expiry alerts should be generated using `ExpiryDate` and a configured warning period.
- Low-stock alerts should use a defined threshold, such as a minimum quantity or estimated days remaining.
- When a dose is confirmed as taken, inventory quantity should be reduced according to the configured dose quantity. The current simplified schema does not separately store dose quantity per scheduled time; define this rule before implementing automatic deduction.

### 4.4 `Pharmacies`

**Purpose:** Stores pharmacy partner information.

| Column | Suggested SQL type | Rule | Description |
|---|---|---|---|
| `PharmacyId` | `INT IDENTITY(1,1)` | PK | Unique pharmacy identifier. |
| `UserId` | `INT` | FK, UNIQUE, NULL allowed | References `Users.UserId`; links a login account to the pharmacy. |
| `Name` | `NVARCHAR(150)` | NOT NULL | Pharmacy name. |
| `Address` | `NVARCHAR(300)` | NOT NULL | Pharmacy address. |
| `Phone` | `NVARCHAR(20)` | NULL allowed | Pharmacy contact number. |
| `IsVerified` | `BIT` | NOT NULL, default 0 | Whether the pharmacy has been verified. |
| `CreatedAt` | `DATETIME2` | NOT NULL | Record creation time. |

**Requirements and validation**
- A pharmacy may be created by an administrator before its login account is linked; this is why `UserId` may be nullable.
- If a pharmacy has a login account, the linked user should have the `Pharmacy` role.
- Only verified pharmacies should be available for customer ordering, if that is the chosen business rule.

### 4.5 `PharmacyMedicines`

**Purpose:** Acts as the linking table between pharmacies and the medicine catalogue. Stores each pharmacy's selling price and available stock.

| Column | Suggested SQL type | Rule | Description |
|---|---|---|---|
| `Id` | `INT IDENTITY(1,1)` | PK | Unique pharmacy stock record. |
| `PharmacyId` | `INT` | FK, NOT NULL | References `Pharmacies.PharmacyId`. |
| `MedicineId` | `INT` | FK, NOT NULL | References `Medicines.MedicineId`. |
| `Price` | `DECIMAL(10,2)` | NOT NULL, CHECK >= 0 | Pharmacy's current unit price. |
| `StockQuantity` | `INT` | NOT NULL, CHECK >= 0 | Current pharmacy stock. |
| `UpdatedAt` | `DATETIME2` | NOT NULL | Last stock/price update time. |

**Requirements and validation**
- Add a UNIQUE constraint on `(PharmacyId, MedicineId)` to prevent duplicate listings for the same medicine at one pharmacy.
- Pharmacy stock must be checked before accepting an order.
- Reduce pharmacy stock when an order is confirmed, within a transaction.

### 4.6 `Orders`

**Purpose:** Stores the order header: customer, pharmacy, date, total bill, delivery details, and order-level status.

| Column | Suggested SQL type | Rule | Description |
|---|---|---|---|
| `OrderId` | `INT IDENTITY(1,1)` | PK | Unique order identifier. |
| `UserId` | `INT` | FK, NOT NULL | References `Users.UserId`. |
| `PharmacyId` | `INT` | FK, NOT NULL | References `Pharmacies.PharmacyId`. |
| `OrderDate` | `DATETIME2` | NOT NULL | Order creation time. |
| `TotalAmount` | `DECIMAL(10,2)` | NOT NULL, default 0 | Stored bill total. |
| `Status` | `NVARCHAR(30)` | NOT NULL | Overall order status, such as Pending, Confirmed, or Cancelled. |
| `DeliveryAddress` | `NVARCHAR(300)` | NOT NULL | Address for this order. |
| `DeliveryStatus` | `NVARCHAR(30)` | NOT NULL | Delivery progress, such as NotDispatched, Dispatched, or Delivered. |
| `PrescriptionUrl` | `NVARCHAR(500)` | NULL allowed | Stored file URL/path when a prescription is supplied. |
| `PrescriptionStatus` | `NVARCHAR(30)` | NOT NULL | For example: NotRequired, Pending, Approved, or Rejected. |

**Requirements and validation**
- One order belongs to one user and one pharmacy.
- Store the delivery address on the order so later profile-address changes do not alter the historical order.
- `TotalAmount` should equal the sum of `Quantity * UnitPrice` for all items in that order, plus any explicitly modelled charges or discounts.
- Update the total whenever order items change.
- Create the order and its items in a database transaction so a partially created order is not left behind.
- Validate prescription requirements before confirming medicines that require one. The application must follow applicable laws and pharmacy processes.

### 4.7 `OrderItems`

**Purpose:** Stores the individual medicines included in an order. This is the child table of `Orders`.

| Column | Suggested SQL type | Rule | Description |
|---|---|---|---|
| `Id` | `INT IDENTITY(1,1)` | PK | Unique order-item identifier. |
| `OrderId` | `INT` | FK, NOT NULL | References `Orders.OrderId`. |
| `MedicineId` | `INT` | FK, NOT NULL | References `Medicines.MedicineId`. |
| `Quantity` | `INT` | NOT NULL, CHECK > 0 | Number of units ordered. |
| `UnitPrice` | `DECIMAL(10,2)` | NOT NULL, CHECK >= 0 | Unit price captured when the order is placed. |

**Important: Why is `OrderItems.Id` not stored in `Orders`?**

The relationship is one-to-many. One order can contain several items, so each child row stores the parent key `OrderId`. The parent does not need one foreign-key column for all its items.

**Example**

| OrderId | Item | Quantity | UnitPrice | Subtotal |
|---:|---|---:|---:|---:|
| 101 | Dolo 650 | 2 | ₹30.00 | ₹60.00 |
| 101 | Vitamin C | 3 | ₹20.00 | ₹60.00 |
| 101 | Paracetamol | 1 | ₹15.00 | ₹15.00 |
| | **Order total** | | | **₹135.00** |

Calculate an order total:

```sql
SELECT
    OrderId,
    SUM(Quantity * UnitPrice) AS TotalBill
FROM OrderItems
WHERE OrderId = 101
GROUP BY OrderId;
```

Update the stored total:

```sql
UPDATE Orders
SET TotalAmount = (
    SELECT COALESCE(SUM(Quantity * UnitPrice), 0)
    FROM OrderItems
    WHERE OrderItems.OrderId = Orders.OrderId
)
WHERE OrderId = 101;
```

The application should perform item changes and total recalculation in the same transaction. `UnitPrice` preserves the price charged at purchase time even if the pharmacy's current price changes later.

### 4.8 `Notifications`

**Purpose:** Stores user-facing alerts for dose reminders, low stock, expiry, and order updates.

| Column | Suggested SQL type | Rule | Description |
|---|---|---|---|
| `NotificationId` | `INT IDENTITY(1,1)` | PK | Unique notification identifier. |
| `UserId` | `INT` | FK, NOT NULL | References `Users.UserId`. |
| `UserMedicineId` | `INT` | FK, NULL allowed | References `UserMedicines.Id` when related to a medicine. |
| `OrderId` | `INT` | FK, NULL allowed | References `Orders.OrderId` when related to an order. |
| `Message` | `NVARCHAR(500)` | NOT NULL | Notification text. |
| `Type` | `NVARCHAR(30)` | NOT NULL | For example: DoseReminder, LowStock, Expiry, OrderUpdate. |
| `IsRead` | `BIT` | NOT NULL, default 0 | Whether the user has viewed the notification. |
| `ScheduledAt` | `DATETIME2` | NULL allowed | Intended reminder time; NULL for immediate alerts. |
| `ActionStatus` | `NVARCHAR(30)` | NULL allowed | For dose reminders: Pending, Taken, Snoozed, or Missed. |
| `CreatedAt` | `DATETIME2` | NOT NULL | When the notification record was created. |

**Requirements and validation**
- Every notification belongs to a user.
- Dose reminders should reference a `UserMedicines` record.
- Order updates should reference an `Orders` record.
- General low-stock or expiry alerts may reference a `UserMedicines` record.
- `IsRead` and `ActionStatus` represent different things: read status means the user viewed the alert; action status means what happened to the dose reminder.
- A snooze action should update or reschedule the reminder according to the application's chosen policy.
- A background job (for example, Hangfire) can create due reminders and mark overdue pending reminders as missed. Avoid creating duplicate reminders for the same dose occurrence.

---

## 5. Primary keys and foreign keys

### Primary keys

| Table | Primary key |
|---|---|
| `Users` | `UserId` |
| `Medicines` | `MedicineId` |
| `UserMedicines` | `Id` |
| `Pharmacies` | `PharmacyId` |
| `PharmacyMedicines` | `Id` |
| `Orders` | `OrderId` |
| `OrderItems` | `Id` |
| `Notifications` | `NotificationId` |

### Foreign keys

| Child table and column | References |
|---|---|
| `UserMedicines.UserId` | `Users.UserId` |
| `UserMedicines.MedicineId` | `Medicines.MedicineId` |
| `Pharmacies.UserId` | `Users.UserId` |
| `PharmacyMedicines.PharmacyId` | `Pharmacies.PharmacyId` |
| `PharmacyMedicines.MedicineId` | `Medicines.MedicineId` |
| `Orders.UserId` | `Users.UserId` |
| `Orders.PharmacyId` | `Pharmacies.PharmacyId` |
| `OrderItems.OrderId` | `Orders.OrderId` |
| `OrderItems.MedicineId` | `Medicines.MedicineId` |
| `Notifications.UserId` | `Users.UserId` |
| `Notifications.UserMedicineId` | `UserMedicines.Id` |
| `Notifications.OrderId` | `Orders.OrderId` |

### Recommended constraints

- `Users.Email`: UNIQUE.
- `Pharmacies.UserId`: UNIQUE; nullable if unlinked pharmacy records are allowed.
- `PharmacyMedicines(PharmacyId, MedicineId)`: UNIQUE.
- `UserMedicines.Quantity`: CHECK (`Quantity >= 0`).
- `PharmacyMedicines.StockQuantity`: CHECK (`StockQuantity >= 0`).
- `PharmacyMedicines.Price`: CHECK (`Price >= 0`).
- `OrderItems.Quantity`: CHECK (`Quantity > 0`).
- `OrderItems.UnitPrice`: CHECK (`UnitPrice >= 0`).
- Use `DECIMAL(10,2)` for prices and monetary totals; avoid `FLOAT` for currency.

---

## 6. Core application workflows

### Workflow A – Add medicine to personal inventory

1. User logs in.
2. User searches for a medicine in `Medicines`.
3. User selects the medicine and enters batch number, expiry date, quantity, daily usage, and dose times.
4. API inserts a row into `UserMedicines`.
5. System evaluates whether a low-stock or expiry alert is needed.

**Tables:** `Users`, `Medicines`, `UserMedicines`, `Notifications`.

### Workflow B – Dose reminder

1. The system reads dose-time settings from `UserMedicines`.
2. A background job identifies a dose that is due.
3. A reminder is created in `Notifications` with `ActionStatus = Pending`.
4. User chooses Taken or Snooze.
5. The API updates the reminder status.
6. If the dose is taken, the system applies the configured inventory deduction rule.
7. Overdue pending reminders can be marked Missed according to the configured grace period.

**Tables:** `UserMedicines`, `Notifications`.

### Workflow C – Low-stock and expiry alerts

1. A scheduled job checks active inventory records.
2. It calculates estimated remaining days when daily usage is available.
3. It checks quantity thresholds and expiry warning periods.
4. It creates notifications for qualifying records.
5. It avoids duplicate alerts for the same condition and time window.

**Tables:** `UserMedicines`, `Notifications`.

### Workflow D – Pharmacy stock listing

1. A pharmacy account is linked to a record in `Pharmacies`.
2. Pharmacy adds a medicine from `Medicines`.
3. Pharmacy enters current price and stock.
4. API inserts or updates `PharmacyMedicines`.
5. Customers can compare available pharmacies and prices.

**Tables:** `Users`, `Pharmacies`, `Medicines`, `PharmacyMedicines`.

### Workflow E – Place an order

1. Customer selects a pharmacy and medicines.
2. API checks pharmacy stock and any prescription requirements.
3. API creates an `Orders` record.
4. API creates one or more `OrderItems` records with the purchase-time unit prices.
5. API calculates `Orders.TotalAmount`.
6. API updates pharmacy stock.
7. API commits the operation in one database transaction.
8. Notifications are created for relevant order updates.

**Tables:** `Users`, `Pharmacies`, `PharmacyMedicines`, `Orders`, `OrderItems`, `Notifications`, `Medicines`.

### Workflow F – Track delivery

1. Pharmacy or an authorized operator updates the order/delivery status.
2. Customer views the current status.
3. System creates an order-update notification.

**Tables:** `Orders`, `Notifications`.

---

## 7. Important design decisions and known limitations

These decisions should be understood before implementation:

### 7.1 Dose schedule and dose history

`DoseTimes` is a simplified field. It can hold multiple times in a serialized format, but it does not provide relational records for each scheduled dose. `Notifications` can represent individual reminder occurrences, but the current schema does not store a separate dose amount for every occurrence.

For a more advanced version, consider adding:
- A `DoseSchedules` table for recurring schedule definitions.
- A `DoseLogs` table for each actual dose occurrence and its outcome.

Those additions are outside the current 8-table scope.

### 7.2 Remaining-stock calculation

A basic estimate is:

`Estimated remaining days = Quantity / DailyUsage`

This is only an estimate. It assumes consistent daily usage and does not account for missed doses, variable dosage, or changes in treatment.

### 7.3 Order total consistency

`Orders.TotalAmount` is a stored total for the bill, while `OrderItems` stores the line items used to calculate it. Recalculate the total whenever items change, and use a transaction to keep the order header and items consistent.

If tax, delivery fees, discounts, or other charges are introduced, define how they contribute to `TotalAmount` before implementation.

### 7.4 Prescription and medical safety

The application should not independently diagnose conditions or recommend prescription medicines. Prescription review and dispensing decisions belong to appropriately authorized pharmacy professionals and must follow applicable regulations.

### 7.5 Privacy and security

- Store password hashes, never plain-text passwords.
- Protect personal and prescription-related data.
- Enforce authorization on every protected API operation.
- Validate ownership so users cannot access another user's inventory, orders, or notifications.
- Do not expose prescription files through public, unrestricted URLs.

---

## 8. Suggested API modules

These are logical API areas to implement after the database is ready.

| Module | Example responsibilities |
|---|---|
| Authentication | Register, login, current user |
| Users | Profile and account management |
| Medicines | Search and catalogue management |
| User Medicines | Inventory CRUD, stock and expiry |
| Pharmacies | Pharmacy profile and verification |
| Pharmacy Medicines | Pharmacy stock and price management |
| Orders | Create order, view order history, update status |
| Order Items | Add, remove, and view order lines |
| Notifications | List, mark read, take dose, snooze dose |
| Background Jobs | Generate reminders, expiry and low-stock alerts |

---

## 9. Recommended implementation order

1. Create the SQL Server database.
2. Create `Users` and `Medicines`.
3. Create `UserMedicines` and `Pharmacies`.
4. Create `PharmacyMedicines`.
5. Create `Orders` and `OrderItems`.
6. Create `Notifications`.
7. Add foreign keys, unique constraints, check constraints, and indexes.
8. Insert sample data and test joins.
9. Create EF Core entities and configure relationships.
10. Add migrations and connect the ASP.NET Core Web API.
11. Implement authentication and role authorization.
12. Implement inventory, reminders, pharmacy, ordering, and notifications.
13. Integrate the React frontend and test complete workflows.

---

## 10. Database design checklist

Use this checklist while implementing the database.

- [ ] Confirm all 8 tables and their columns.
- [ ] Confirm nullability and default values.
- [ ] Create primary keys with identity columns.
- [ ] Create all foreign keys.
- [ ] Add unique constraints.
- [ ] Add check constraints for quantity and price.
- [ ] Add useful indexes on foreign-key columns and frequently searched fields.
- [ ] Insert sample users, medicines, pharmacies, and inventory records.
- [ ] Test one-to-many and many-to-many relationships.
- [ ] Test order creation with multiple order items.
- [ ] Verify `Orders.TotalAmount` against the sum of order-item subtotals.
- [ ] Test notification references with nullable `UserMedicineId` and `OrderId`.
- [ ] Test authorization and user data ownership through the API.

---

## 11. Final summary

MediCare uses 8 core tables to support user accounts, a common medicine catalogue, personal inventory, pharmacy listings, orders, order items, and notifications.

The key relationships to understand are:

- `Users` to `UserMedicines`: one-to-many.
- `Pharmacies` to `Medicines`: many-to-many through `PharmacyMedicines`.
- `Orders` to `OrderItems`: one-to-many, with `OrderItems.OrderId` as the foreign key.
- `Orders.TotalAmount`: stores the calculated bill total; `OrderItems` stores the individual line items and purchase-time prices.

**This document is the working database and requirements baseline for the first version of MediCare.** Confirm any business-rule changes before creating the SQL Server schema and EF Core migrations.
