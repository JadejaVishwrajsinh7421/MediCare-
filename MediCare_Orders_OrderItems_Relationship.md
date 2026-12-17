# MediCare – Orders and OrderItems Relationship

## 1. Correct relationship

The relationship between `Orders` and `OrderItems` is **one-to-many**:

- One order can contain multiple order items.
- Each order item belongs to exactly one order.
- `OrderItems.OrderId` is a foreign key referencing `Orders.OrderId`.

**Do not add `OrderItems.Id` as a foreign key in `Orders`.** The parent order does not need to store a reference to every item. The child table stores the parent order's ID.

## 2. ER diagram

```mermaid
erDiagram
    ORDERS ||--|{ ORDER_ITEMS : contains

    ORDERS {
        int OrderId PK
        int UserId FK
        int PharmacyId FK
        datetime2 OrderDate
        decimal TotalAmount
        nvarchar Status
    }

    ORDER_ITEMS {
        int Id PK
        int OrderId FK
        int MedicineId FK
        int Quantity
        decimal UnitPrice
    }
```

## 3. Example bill calculation

Suppose a customer places an order containing:

| Medicine | Quantity | Unit price | Subtotal |
|---|---:|---:|---:|
| Dolo 650 | 2 | ₹30.00 | ₹60.00 |
| Vitamin C | 3 | ₹20.00 | ₹60.00 |
| Paracetamol | 1 | ₹15.00 | ₹15.00 |
| **Total** | | | **₹135.00** |

The subtotal for each item is:

`Quantity × UnitPrice`

The total bill is the sum of all item subtotals belonging to the same `OrderId`.

## 4. SQL query to calculate the total

```sql
SELECT
    OrderId,
    SUM(Quantity * UnitPrice) AS TotalBill
FROM OrderItems
WHERE OrderId = 101
GROUP BY OrderId;
```

## 5. Update the order's stored total

After inserting the order items, calculate and store the bill in `Orders.TotalAmount`:

```sql
UPDATE Orders
SET TotalAmount = (
    SELECT COALESCE(SUM(Quantity * UnitPrice), 0)
    FROM OrderItems
    WHERE OrderItems.OrderId = Orders.OrderId
)
WHERE OrderId = 101;
```

`COALESCE` returns zero if the order has no items.

## 6. Final table structure

### Orders

| Column | Key / type | Purpose |
|---|---|---|
| `OrderId` | PK, INT IDENTITY | Unique order ID |
| `UserId` | FK | Customer who placed the order |
| `PharmacyId` | FK | Pharmacy receiving the order |
| `OrderDate` | DATETIME2 | Date and time of the order |
| `TotalAmount` | DECIMAL(10,2) | Total bill for the order |
| `Status` | NVARCHAR | Overall order status |

### OrderItems

| Column | Key / type | Purpose |
|---|---|---|
| `Id` | PK, INT IDENTITY | Unique order-item ID |
| `OrderId` | FK | Connects the item to its order |
| `MedicineId` | FK | Medicine included in the order |
| `Quantity` | INT | Number of units ordered |
| `UnitPrice` | DECIMAL(10,2) | Price per unit at purchase time |


Storing `UnitPrice` in `OrderItems` preserves the price charged at purchase time, even if the pharmacy changes its current medicine price later. `TotalAmount` is a stored bill total; update it whenever order items are added, removed, or changed, ideally within the same database transaction.
