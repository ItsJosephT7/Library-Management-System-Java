# Library Management System (نظام إدارة المكتبة) — Java Swing + SQLite

<div dir="rtl">

**ملف `README.md` ثنائي اللغة (عربي / إنجليزي) جاهز لرفع GitHub وتسليم المعيد** — مبني على بنية الأرشيف المرفق (`source.zip`، 49 مدخلًا، 32 ملف `.java`، `pom.xml`، وملفات قاعدة البيانات تحت `src/main/resources/`).

</div>

---

## English Documentation

### Overview
**Library Management System** is a desktop Java Swing application structured as a Maven project (`pom.xml`) with layered Object-Oriented Programming (OOP) and SQLite persistence (`database.db`, `database.db.sql`, `database.sql`). It separates data models, Data Access Objects (DAOs), business services, shared UI utilities, and role-based interfaces for **Admins** and **Students**.

### Architecture & OOP Design
* **Model Layer (`com.library.model`)**: Domain entities and enums (`Person`, `Admin`, `Student`, `UserRole`, `Book`, `BookStatus`, `BorrowTransaction`, `TransactionStatus`, `Fine`).
* **Database / DAO Layer (`com.library.database`)**: SQLite connection management and CRUD operations (`DatabaseConnection`, `BookDAO`, `BorrowDAO`, `UserDAO`).
* **Service Layer (`com.library.service`)**: Authentication, borrowing constraints, return workflows, fine calculation, input validation, and result wrappers (`AuthService`, `BorrowRules`, `BorrowService`, `FineCalculator`, `ReturnService`, `Validation`, `OperationResult`).
* **UI Layer (`com.library.ui`)**:
  * `common`: `LoginFrame`, `RegisterFrame`.
  * `admin`: `AdminDashboard`, `ManageBooksPanel`, `ManageBorrowingsPanel`.
  * `student`: `StudentDashboard`, `BooksPanel`, `BorrowDialog`, `MyBorrowedBooksPanel`.
* **Utilities (`com.library.util`)**: Shared styling (`UIStyles`).
* **Entry Point**: `com.library.Main`.

### Project Structure
```text
src/
└── main/
    ├── java/com/library/
    │   ├── Main.java
    │   ├── database/   (BookDAO, BorrowDAO, DatabaseConnection, UserDAO)
    │   ├── model/      (Admin, Book, BookStatus, BorrowTransaction, Fine, Person, Student, TransactionStatus, UserRole)
    │   ├── service/    (AuthService, BorrowRules, BorrowService, FineCalculator, OperationResult, ReturnService, Validation)
    │   └── ui/
    │       ├── admin/  (AdminDashboard, ManageBooksPanel, ManageBorrowingsPanel)
    │       ├── common/ (LoginFrame, RegisterFrame)
    │       └── student/(BooksPanel, BorrowDialog, MyBorrowedBooksPanel, StudentDashboard)
    └── resources/      (database.db, database.db.sql, database.sql)
pom.xml

```
Special thanks for: 

- Ans Essam 
- Mostafa Rafeek
- Mostafa Abd Elhamid 
- Mahmoud Ahmed
- 
