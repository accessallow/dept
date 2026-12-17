# Department Management System

A Java Swing desktop app for a college department. Staff use it to manage student records, monthly attendance and mid-semester marks, with simple built-in bar charts. It is an early project from 2014.

![Java](https://img.shields.io/badge/Java-Swing-orange?logo=openjdk)
![Hibernate](https://img.shields.io/badge/Hibernate-ORM-59666C?logo=hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5-4479A1?logo=mysql&logoColor=white)
![NetBeans](https://img.shields.io/badge/NetBeans-Ant-1B6AC6?logo=apachenetbeanside&logoColor=white)

## Overview

I built this NetBeans desktop application during college. Faculty log in, pick a semester and work with that semester's students through one window organised in tabs. The UI was designed with the NetBeans GUI builder (`.form` files). Data is stored in MySQL, accessed through Hibernate and plain JDBC.

## Features

- **Login dialog** that checks credentials against the database
- **Student records**: add, update, delete and list students per semester (roll number, name, address, contact)
- **Attendance**: monthly attendance per subject for each student
- **Marks**: Mid Semester-1 and Mid Semester-2 marks per subject, with total, average and percentage
- **Charts**: attendance and marks bar graphs drawn by hand with Java2D (`Graphics.fillRect`) on Swing panels
- **Roll list** view and a print dialog example (`PrinterJob`)

## Tech Stack

| Area | Technology |
|---|---|
| Language / UI | Java, Swing (NetBeans GUI Builder) |
| Persistence | Hibernate (`hibernate.cfg.xml`), JDBC, MySQL Connector/J 5.1 |
| Database | MySQL (`d1` schema) |
| Build | Apache Ant (NetBeans project) |

## Project Structure

```
dept/
├── build.xml, nbproject/       # NetBeans / Ant build
└── src/
    ├── Dept_System.java        # Main window: tabs, dialogs, charts (main class)
    ├── DataManager.java        # Hibernate session handling and queries
    ├── SQLConnector.java       # JDBC helper
    ├── Student.java, Subject.java, Marks.java, MonthAttendance.java  # Domain classes
    ├── hibernate.cfg.xml       # Hibernate configuration
    └── d1.sql                  # Database schema and sample data
```

## Getting Started

1. **Database**: create the schema in a local MySQL server:
   ```bash
   mysql -u root -p -e "CREATE DATABASE d1"
   mysql -u root -p d1 < src/d1.sql
   ```
   This creates the `student`, `subject`, `marks` and `attendance` tables.
2. **Credentials**: set your MySQL user and password in `src/SQLConnector.java` and `src/hibernate.cfg.xml`.
3. **Dependencies**: add MySQL Connector/J 5.1 and the Hibernate jars to the project libraries. The path in `nbproject/project.properties` points to a local download folder from the original machine.
4. **Run**: open the folder in NetBeans and press *Run* (main class `Dept_System`), or build with Ant:
   ```bash
   ant jar
   java -jar dist/Dept_System.jar
   ```

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
