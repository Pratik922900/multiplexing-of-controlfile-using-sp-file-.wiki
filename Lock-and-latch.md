Definition:
A lock is a mechanism used by a database to control concurrent access to data, ensuring that transactions do not interfere with each other and that data remains consistent.

Key points:

Works at user/transaction level
Protects rows, pages, or tables
Held for a longer duration (until transaction completes)
Prevents conflicts between multiple users

Example:
Suppose two users are working in Oracle Database:

User A updates a row in a table → database places an exclusive lock on that row
User B tries to update the same row → must wait until User A commits or rolls back

👉 This ensures data is not corrupted or overwritten incorrectly.

⚙️ Latch (Database Latch)

Definition:
A latch is a lightweight, low-level synchronization mechanism used internally by the database to protect shared memory structures.

Key points:

Works at system/internal level
Protects memory areas (like buffer cache)
Held for a very short time (milliseconds or less)
Not directly controlled by users

Example:
In SQL Server:

When the database engine updates a page in memory (buffer cache), it uses a latch
This prevents other processes from accessing that memory simultaneously
Once the update is done, the latch is immediately released

👉 This ensures memory consistency without slowing down performance.

🔍 Quick Difference
Lock: protects data (rows/tables), used by transactions
Latch: protects memory, used internally by the database engine
🧠 Easy Way to Remember
Lock = Long + Logical (data protection)
Latch = Light + Low-level (memory protection)

If you want, I can also give 
interview-style answers or 
real-world scenarios (deadlocks vs latch contention).