# Gr12CAT_Databases

Perfect 👌 — here’s the **complete GitHub-ready `README.md`** for
**Grade 12 CAT — Databases (Microsoft Access / LibreOffice Base)**, formatted in the same clean professional style as the spreadsheet version and fully **CAPS (NSC 2025)** aligned.

You can copy-paste this directly into a repo named
`Grade12-CAT-Databases` → `README.md`.

---

# Grade 12 CAT — Databases (CAPS / NSC)

*A full start-to-finish classroom-ready handbook.*

---

## 📘 Table of Contents

1. [Overview](#overview)
2. [Software & Setup](#software--setup)
3. [Database Concepts](#database-concepts)
4. [Objects in Access](#objects-in-access)
5. [Tables & Data Types](#tables--data-types)
6. [Primary Keys & Relationships](#primary-keys--relationships)
7. [Field Properties & Validation](#field-properties--validation)
8. [Data Entry & Editing](#data-entry--editing)
9. [Queries (Basic to Advanced)](#queries-basic-to-advanced)
10. [Calculated Fields & Expressions](#calculated-fields--expressions)
11. [Sorting, Filtering & Criteria](#sorting-filtering--criteria)
12. [Forms — Design & Usability](#forms--design--usability)
13. [Reports — Presentation & Summaries](#reports--presentation--summaries)
14. [Macros & Automation](#macros--automation)
15. [Importing / Exporting Data](#importing--exporting-data)
16. [Data Integrity & Security](#data-integrity--security)
17. [Practical Tasks & Exercises](#practical-tasks--exercises)
18. [Common Errors & Fixes](#common-errors--fixes)
19. [CAPS Assessment Alignment](#caps-assessment-alignment)
20. [Submission Checklist](#submission-checklist)
21. [References & Further Reading](#references--further-reading)

---

## 🧾 Overview

In **Grade 12 CAT**, Databases form the second core section of **Practical Paper 1**.
Learners must design and manipulate a relational database that stores, analyses, and reports real-world data efficiently.

**Key skills:**

* Understand relational database design.
* Use queries to extract meaningful information.
* Create user-friendly forms and professional reports.
* Apply data integrity, validation, and relationships correctly.

---

## 🖥️ Software & Setup

* **Microsoft Access 2019 / 365** (official CAPS standard)
* **LibreOffice Base** (alternative)
* Save files as `.accdb` (Access) or `.odb` (Base).
* Always keep database objects organised in the **Navigation Pane**.

---

## 🧠 Database Concepts

| Concept          | Description                                             |
| ---------------- | ------------------------------------------------------- |
| **Database**     | A structured collection of related data.                |
| **Table**        | Stores data in rows (records) and columns (fields).     |
| **Field**        | A single data item (e.g. Surname).                      |
| **Record**       | A full row of related fields.                           |
| **Primary Key**  | Unique identifier for each record.                      |
| **Relationship** | Logical link between tables.                            |
| **Query**        | Retrieves specific data from one or more tables.        |
| **Form**         | User-friendly interface for data entry.                 |
| **Report**       | Structured output of data for printing or presentation. |

---

## 🧩 Objects in Access

1. **Tables** — foundation of the database.
2. **Queries** — analyse and extract data.
3. **Forms** — input / view data interactively.
4. **Reports** — formatted summaries for printing.
5. **Macros** — automate routine actions.

---

## 📊 Tables & Data Types

| Data Type  | Description                       | Example       |
| ---------- | --------------------------------- | ------------- |
| Short Text | Words / letters (max 255 chars)   | Name, City    |
| Long Text  | Paragraphs or notes               | Comments      |
| Number     | Numeric values                    | Quantity, Age |
| Date/Time  | Calendar dates or times           | 2025-03-01    |
| Currency   | Financial values                  | R 1 200,00    |
| Yes/No     | Boolean True/False                | Paid = Yes    |
| AutoNumber | Automatically generated unique ID | 1, 2, 3…      |
| Hyperlink  | Link to web / file / email        | https://…     |
| Attachment | Images / files                    | Photo.jpg     |

> 💡 Always set the correct **Data Type** before entering data to avoid conversion errors.

---

## 🔑 Primary Keys & Relationships

* Use a **Primary Key** (unique field like ID Number).
* For related tables, create **Foreign Keys** linking to the Primary Key of another table.
* Relationships:

  * **One-to-Many** — most common (e.g. Customer → Orders).
  * **Many-to-Many** — resolved through a **junction table**.
  * **One-to-One** — rare, used for security / extended data.

Enable **Referential Integrity** to prevent orphan records.

---

## ⚙️ Field Properties & Validation

| Property            | Description                 | Example                  |
| ------------------- | --------------------------- | ------------------------ |
| **Field Size**      | Max length (e.g. Text = 50) | –                        |
| **Format**          | Controls appearance         | `dd mmm yyyy`            |
| **Input Mask**      | Guides data entry           | Phone: `(000) 000-0000`  |
| **Default Value**   | Auto-fill value             | `=Date()`                |
| **Validation Rule** | Restricts input             | `>=0` for Quantity       |
| **Validation Text** | Message when rule fails     | “Enter positive number.” |
| **Required**        | Field must have data        | ✔️ for Primary Key       |

---

## 🧮 Data Entry & Editing

* Use **Datasheet View** for quick editing.
* Use **Form View** for controlled, validated entry.
* Apply **Tab Order** and **Navigation Buttons** to improve user experience.
* Avoid entering duplicate data manually — use **Lookup fields** or **relationships**.

---

## 🔍 Queries (Basic to Advanced)

| Query Type             | Purpose                      | Example                              |
| ---------------------- | ---------------------------- | ------------------------------------ |
| **Select**             | Retrieve data                | “List all customers from Durban”     |
| **Parameter**          | Ask user for input           | `Like [Enter City] & "*"`            |
| **Calculated**         | Performs calculation         | `[Price]*[Quantity]`                 |
| **Totals / Aggregate** | Use `Sum`, `Avg`, `Count`    | Total sales per region               |
| **Append**             | Add records to another table | Copy data into History               |
| **Update**             | Modify records in bulk       | Set Discount = 10 where Loyalty=True |
| **Delete**             | Remove records by criteria   | Delete inactive members              |
| **Make-Table**         | Create new table from query  | Filtered export dataset              |

> 🔸 Use **Design View** to set criteria and fields manually.

---

## 🧮 Calculated Fields & Expressions

Examples:

```text
[Total] : [Quantity] * [UnitPrice]
[Profit%] : ([SellingPrice]-[CostPrice])/[CostPrice]*100
[FullName] : [FirstName] & " " & [Surname]
```

* Use **Expression Builder** for safety.
* Always **rename** calculated fields clearly.
* Store calculations in **queries**, not tables.

---

## 🧾 Sorting, Filtering & Criteria

| Operator                | Example                    | Meaning         |
| ----------------------- | -------------------------- | --------------- |
| `=`                     | `=Durban`                  | Exact match     |
| `<>`                    | `<>Durban`                 | Not equal to    |
| `>` / `<` / `>=` / `<=` | `>1000`                    | Comparison      |
| `Like`                  | `Like "D*"`                | Wildcard match  |
| `Between … And …`       | `Between 100 And 500`      | Range           |
| `Is Null`               | –                          | Empty field     |
| `In ()`                 | `In("Durban","Cape Town")` | Multiple values |

---

## 🧱 Forms — Design & Usability

* Use the **Form Wizard** for quick layout or **Design View** for full control.
* Add **Combo Boxes**, **Command Buttons**, and **Images**.
* Set **Tab Order** logically.
* Use **subforms** for related records (e.g. Customer + Orders).
* Apply consistent colour scheme and labels.

---

## 📄 Reports — Presentation & Summaries

| Element            | Description       |
| ------------------ | ----------------- |
| **Report Header**  | Title & logo      |
| **Page Header**    | Column titles     |
| **Detail Section** | Record data       |
| **Page Footer**    | Page numbers      |
| **Report Footer**  | Totals & averages |

**Tips:**

* Use `=Now()` for date/time stamps.
* Group by fields (e.g. Region).
* Add totals using **Grouping & Totals Pane**.

---

## ⚡ Macros & Automation

* Automate tasks like:

  * Opening forms or reports.
  * Running queries on button click.
  * Displaying messages.
* Example macro:

  * *Open Form* → `CustomerForm`
  * *Apply Filter* → `[City]="Durban"`

> ⚙️ Store macros as **User Interface Macros** for security.

---

## 🔗 Importing / Exporting Data

* **Import:** Excel (`.xlsx`), CSV, Text, or existing Access tables.
* **Export:** PDF, Excel, Word mail merge, or CSV.
* Use **External Data → Linked Table Manager** to refresh sources.
* Use **relationships** to avoid duplicate data.

---

## 🔒 Data Integrity & Security

* Enforce **Referential Integrity**.
* Enable **Cascade Update/Delete** cautiously.
* Regularly **compact & repair** database.
* Save backups before major changes.
* Use **User-Level Security Options** or **Passwords**.

---

## 🧠 Practical Tasks & Exercises

1. **Student Database:** Tables, Relationships, Queries, Reports.
2. **Stock System:** Lookup tables + Calculated fields + Reports.
3. **Sales Analysis:** Parameter Queries + Totals + Charts.
4. **Library System:** Forms with Subforms + Validation.
5. **Hospital Records:** Relationships + Macros + Reports.

---

## ⚠️ Common Errors & Fixes

| Error Message                    | Cause              | Fix                                       |
| -------------------------------- | ------------------ | ----------------------------------------- |
| “Type Mismatch”                  | Wrong data type    | Convert or change field type              |
| “Duplicate Value in Primary Key” | Same ID twice      | Assign unique values                      |
| “Record cannot be deleted”       | Linked data exists | Disable referential integrity temporarily |
| Query returns no records         | Incorrect criteria | Review conditions                         |
| Form button fails                | Macro not enabled  | Enable content / trust center             |

---

## 🧩 CAPS Assessment Alignment

| Skill Area                          | Weight % | Example Task                        |
| ----------------------------------- | -------- | ----------------------------------- |
| **Database Design & Relationships** | 25 %     | Table design, Primary Keys          |
| **Queries & Data Manipulation**     | 40 %     | Calculated / Parameter Queries      |
| **Forms & Reports Design**          | 25 %     | Professional interfaces + Summaries |
| **Validation & Integrity**          | 10 %     | Rules + Referential Integrity       |

---

## ✅ Submission Checklist

* [ ] All tables normalised ( no duplicate data ).
* [ ] Primary Keys set and relationships established.
* [ ] Forms and reports named clearly.
* [ ] Macros tested and enabled.
* [ ] Printouts include query design and output views.
* [ ] File named: `Name_Surname_Database12.accdb`.

---

## 📚 References & Further Reading

* **DBE CAPS CAT Grades 10–12 (2011)**
* **DBE Exam Guidelines 2023**
* **Microsoft Access Help:** [support.microsoft.com/access](https://support.microsoft.com/access)
* **GCFLearnFree – Access Training:** [edu.gcfglobal.org/en/access](https://edu.gcfglobal.org/en/access/)
* **LibreOffice Base Guide:** [documentation.libreoffice.org](https://documentation.libreoffice.org)

---
