# Library Management System

### Project Goal
A simple **Library Database** to learn SQL, covering:
- Authors, Books, Members, and Borrow transactions.
- Primary keys, foreign keys, and relationships.

--------------------------------------------------------------------

## Database Overview

### Tables Created
1. `authors` - stores author details  
2. `books` – stores books with authors and publishers  
3. `members` – stores library members (students)  
4. `borrow` – records who borrowed which book and when

### Relationships
- One **author** can write many **books**  
- One **member** can borrow many **books**  
- A **book** can be borrowed by many **members** (handled by the `borrow` table)

-------------------------------------------------------------------------------------

## How to Run in MySQL Workbench

1. Open **MySQL Workbench** 
2. Copy & paste everything from `library_db.sql`
3. Press **Ctrl + Enter** (or click Execute)
4. Check tables using:
   ```sql
   SHOW TABLES;
   ```
5. Test sample queries like:
   ```sql
   SELECT * FROM books;
   SELECT * FROM members;
   ```

----------------------------------------------------------------------------------------

## 🧾 Example Queries

**List all books with author names:**
```sql
SELECT b.title, a.author_name
FROM books b
JOIN authors a ON b.author_id = a.author_id;
```

**Show members who borrowed books:**
```sql
SELECT m.first_name, m.last_name, b.title, br.borrow_date, br.return_date
FROM borrow br
JOIN members m ON br.member_id = m.member_id
JOIN books b ON br.book_id = b.book_id;
```

-----------------------------------------------------------------------------------------------
