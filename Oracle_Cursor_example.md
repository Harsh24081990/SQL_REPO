A better real-world example is **sending individual email notifications to customers for overdue payments**.

This requires processing each customer separately and performing an action (sending an email), which cannot be accomplished using a normal SQL `UPDATE` or `SELECT` statement alone.

## **1. Real-world scenario**

Assume an Oracle `invoices` table:

| invoice_id | customer_name | email              | status  |
| ---------- | ------------- | ------------------ | ------- |
| 101        | Rahul         | rahul\@example.com | OVERDUE |
| 102        | Priya         | priya\@example.com | PAID    |
| 103        | Amit          | amit\@example.com  | OVERDUE |

**Requirement:** Send a personalized email to every customer with an overdue invoice.

## **2. Oracle Cursor example**

```
DECLARE
    CURSOR c_invoice IS
        SELECT invoice_id, customer_name, email
        FROM invoices
        WHERE status = 'OVERDUE';

BEGIN
    FOR rec IN c_invoice LOOP

        UTL_MAIL.SEND(
            sender     => 'billing@company.com',
            recipients => rec.email,
            subject    => 'Payment Reminder',
            message    => 'Dear ' || rec.customer_name ||
                          ', Invoice ' || rec.invoice_id ||
                          ' is overdue.'
        );

    END LOOP;
END;
/
```

`UTL_MAIL.SEND` is an Oracle procedure for sending emails through a configured mail server. It requires appropriate database configuration and privileges.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.oracle.com\&sz=32)

Oracle Documentation



## **3. How does it work?**

1. Cursor identifies all overdue invoices.
2. Loop fetches one invoice at a time.
3. `UTL_MAIL.SEND` sends an individual email.
4. Loop continues until all overdue invoices are processed.

**Result:** Rahul and Amit receive separate personalized emails. Priya receives nothing.

## **4. Why is a cursor appropriate here?**

A normal SQL statement is designed for retrieving or modifying data in sets. It cannot directly perform this kind of separate procedural email-sending workflow.

Technically, a cursor isn't the *only* possible implementation—bulk processing and application code are alternatives. But **a cursor is a natural Oracle PL/SQL solution when each row requires an individual procedural action**.

**Interview answer:** We use Oracle cursors when we need to process records one by one and execute individual business operations, such as sending notifications, invoking external APIs, or calling stored procedures for each record.
