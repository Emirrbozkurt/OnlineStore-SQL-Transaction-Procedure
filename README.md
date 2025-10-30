# OnlineStore-SQL-Transaction-Procedure

## 📖 Project Overview

This project implements a **stored procedure in SQL Server** to process
customer sale transactions in an online-store database.\
The procedure is designed as an **atomic transaction** to ensure **ACID
properties** (Atomicity, Consistency, Isolation, Durability).

The stored procedure (`ProcessTransaction`) automates the following
steps:

1.  **Validation checks**
    -   Ensures that the customer exists in the system.\
    -   Verifies that the customer has both a registered address and an
        IBAN.\
    -   Validates that the selected product exists and has sufficient
        stock.
2.  **Transaction handling**
    -   Begins a transaction (`BEGIN TRANSACTION`).\
    -   Rolls back automatically on failure (`ROLLBACK TRANSACTION`)
        with proper error handling.\
    -   Commits the transaction on success (`COMMIT TRANSACTION`).
3.  **Database operations**
    -   Inserts a new record in the **Invoice** table.\
    -   Inserts a related record in the **Payment** table.\
    -   Records the sale in the **Sale** table.\
    -   Updates the product stock in the **Product** table.

------------------------------------------------------------------------

## ⚙️ Technologies Used

-   **SQL Server (T-SQL)**\
-   **Stored Procedures**\
-   **Transactions & Error Handling (TRY...CATCH, THROW)**

------------------------------------------------------------------------

## 📂 Project Files

-   `ProcessTransaction.sql` → Contains the full stored procedure
    implementation.\
-   `ER_Diagram.png` → Entity-Relationship diagram of the database
    schema.

------------------------------------------------------------------------

## 🚀 How to Use

1.  Create the required database tables (`Client`, `Iban`, `Product`,
    `Invoice`, `Payment`, `Sale`).\
2.  Run the `ProcessTransaction.sql` script in SQL Server Management
    Studio (SSMS).\
3.  Execute the stored procedure with the required parameters:

``` sql
EXEC ProcessTransaction 
    @clientID = 1, 
    @itemID = 101, 
    @quantity = 2, 
    @transactionType = 'Online Purchase';
```

------------------------------------------------------------------------

## ✅ Example Execution

After running the procedure: - The **Invoice** table will include a new
invoice record.\
- The **Payment** table will include a related payment record.\
- The **Sale** table will store the product sale.\
- The **Product** stock will be decreased accordingly.

------------------------------------------------------------------------

## 📊 ER Diagram

The following diagram illustrates the relationships among tables:

online_store

------------------------------------------------------------------------

## 📌 Key Points

-   Ensures **data integrity** and **consistency** with transactions.\
-   Prevents invalid purchases by customers without a registered address
    or IBAN.\
-   Can be extended for installment-based payments if needed.

------------------------------------------------------------------------

## 👨‍💻 Author

This project was implemented as part of a **Database Systems
assignment** to demonstrate transaction management in SQL Server.
