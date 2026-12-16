# Student and Course Registration (Java + Oracle)

A desktop application for a database lab course. It manages students, courses and enrolments, with a Java Swing interface and an Oracle database.

## Features

- Add, edit, delete and list students
- Add, edit, delete and list courses
- Enrol a student in a course
- Look up the courses a student is enrolled in

## Database

| Table | Columns |
|---|---|
| `students` | `sid`, `LastName`, `FirstName`, `Address`, `sex` |
| `courses` | `cid`, `cname`, `hours` |
| `takes` | `takesid`, `cid`, `sid` (links students and courses, deletes cascade) |

The `sql/` folder also has the sequences and the stored procedures. `sql/dream.SQL` is a separate lab exercise and the application does not need it.

## Run it

You need a JDK, NetBeans and Oracle Database XE running on `localhost:1521` (SID `xe`).

1. Create a user named `dream` with the password `dream`, the local lab account the app connects with. To use another account, edit `src/sqlproject/MyConnection.java`.
2. As that user, run the scripts in this order:
   - `sql/tables/student.sql`, `sql/tables/course.sql`, `sql/tables/takes.sql`
   - `sql/seq/create_sequence.sql`, `sql/seq/seq.sql`
   - `sql/procedures.sql`
3. Open the project in NetBeans, make sure `dist/lib/ojdbc14.jar` is in the project libraries, then run `SQLPROJECT.java`.

## Built with

Java, Swing, JDBC, Oracle SQL and PL/SQL
