# JPA Table Inheritance Examples

A **Spring Boot + Spring Data JPA (Hibernate)** project that compares the three **JPA inheritance strategies** using one class hierarchy. Each strategy is in its own package, so you can start the app and compare the tables Hibernate creates in **MySQL**.

---

## 🧬 The Class Hierarchy

```
                 User
           (id: UUID, name)
        ┌─────────┼──────────┐
   Instructor   Mentor       TA
   (ratings)  (company)  (helpRequests)
```

The same hierarchy is mapped three times, once per strategy:

| Package | Strategy | Annotation on `User` | Table prefix |
|---------|----------|----------------------|--------------|
| [`SingleTable`](src/main/java/dev/lucky/tableinheritanceexamples/SingleTable) | **Single table** | `@Inheritance(strategy = SINGLE_TABLE)` + `@DiscriminatorColumn(name = "user_type")` | `st_` |
| [`JoinedTable`](src/main/java/dev/lucky/tableinheritanceexamples/JoinedTable) | **Joined** | `@Inheritance(strategy = JOINED)`; each subclass has `@PrimaryKeyJoinColumn(name = "user_id")` | `jt_` |
| [`TablePerClass`](src/main/java/dev/lucky/tableinheritanceexamples/TablePerClass) | **Table per class** | `@Inheritance(strategy = TABLE_PER_CLASS)` | `tbc_` |

---

## 🗄️ The Resulting Schemas

### 1. `SINGLE_TABLE`: one table for the whole hierarchy
```
st_users
┌──────┬──────┬───────────┬─────────┬─────────┬───────────────┐
│ id   │ name │ user_type │ ratings │ company │ help_requests │
└──────┴──────┴───────────┴─────────┴─────────┴───────────────┘
user_type ∈ { 'Instructor', 'Mentor', 'TA' }   (from @DiscriminatorValue)
```
- ✅ Fastest reads, because no joins are needed and polymorphic queries are simple
- ❌ Many nullable columns, and `NOT NULL` can't be enforced on subclass fields

### 2. `JOINED`: one table per class, linked by primary key
```
jt_users (id PK, name)
   ▲          ▲            ▲
jt_instructors  jt_mentors     jt_tas
(user_id PK/FK, (user_id PK/FK, (user_id PK/FK,
 ratings)        company)        help_requests)
```
- ✅ Normalized, with no wasted null columns
- ❌ Reading a subclass needs a join, and polymorphic queries join every table

### 3. `TABLE_PER_CLASS`: one complete table per concrete class
```
tbc_users       (id, name)
tbc_instructors (id, name, ratings)
tbc_mentors     (id, name, company)
tbc_tas         (id, name, help_requests)
```
- ✅ Reading one concrete type is fast, from a single table with no joins
- ❌ Columns from `User` are repeated in every table, and polymorphic queries need a `UNION`. IDs must be unique across all the tables, so `IDENTITY` generation can't be used. The UUID IDs here avoid that problem.

---

## ⚖️ Choosing a Strategy

| Need | Use |
|------|-----|
| Speed, with few subclass-specific fields | `SINGLE_TABLE` |
| Data integrity and a normalized schema, with many subclass fields | `JOINED` |
| Mostly querying concrete types, rarely the base type | `TABLE_PER_CLASS` |
| Shared fields only, with no polymorphic queries (not shown here) | `@MappedSuperclass` |

---

## ⚙️ Tech Stack

- Java 21
- Spring Boot 4.0.2
- Spring Data JPA (Hibernate)
- MySQL (`mysql-connector-j`)
- Lombok
- Maven (the Maven wrapper is included)

---

## 🚀 Running Locally

**Prerequisites:** JDK 21 and a running MySQL server.

1. Create a database, or point the app at an existing one. `src/main/resources/application.properties` currently uses:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/product_catalog_service
   spring.datasource.username=myuser
   spring.datasource.password=secret
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   ```
2. Start the app. Hibernate creates the tables for all three strategies:
   ```bash
   ./mvnw spring-boot:run
   ```
3. Look at the tables:
   ```sql
   SHOW TABLES LIKE 'st\_%';
   SHOW TABLES LIKE 'jt\_%';
   SHOW TABLES LIKE 'tbc\_%';
   DESCRIBE st_users;
   ```

`show-sql=true` also prints the generated DDL to the console.
