# Blood Bank Management System 🩸

A desktop application developed as an academic Java project at **Delta Technological University – College of Technology Industry and Energy, IT Department**.

The project aims to support blood-bank operations by organizing donor and patient information, donations, blood requests, inventory, hospital deliveries, users, and related transactions through a graphical interface connected to a SQL Server database.

> **Project status:** This repository represents the submitted development snapshot. Some presentation-layer workflows may still need further integration and verification with the business and data-access layers. Review and test the current code before using it in a production environment.

## Overview

The application is built with Java and JavaFX and follows a layered structure that separates the user interface, business rules, and database operations. It includes a login screen and user-management functionality intended to control access to the application.

## Main Modules

| Module | Description |
|---|---|
| Dashboard | Main application overview and navigation. |
| Donors | Manage donor records and related information. |
| Patients | Manage patient records. |
| Donations | Record and manage blood donations. |
| Blood Requests | Create and manage requests for blood. |
| Deliveries | Track blood deliveries to healthcare facilities. |
| Blood Stock | View and manage available blood inventory. |
| Transactions | Review stock-related transactions. |
| Users | Manage system users and access permissions. |

The exact operations available in each screen depend on the current implementation and database configuration.

## Technologies

- **Java** – application programming language.
- **JavaFX** – desktop GUI framework.
- **CSS** – JavaFX interface styling.
- **Microsoft SQL Server** – relational database.
- **JDBC (Microsoft SQL Server JDBC Driver)** – database connectivity.
- **jBCrypt** – password-hashing library included in the project.

## Architecture

The source code is organized into separate layers:

```text
BloodBankProject/
├── src/
│   ├── DataAccessLayer/       # SQL/database operations
│   ├── DataBusinessLayer/     # Business entities and application logic
│   ├── CurrentUser/           # Current session user context
│   ├── PresentationLayer/     # JavaFX screens and UI components
│   │   ├── login/
│   │   ├── home/
│   │   ├── donor/
│   │   ├── patient/
│   │   ├── donation/
│   │   ├── bloodrequest/
│   │   ├── delivery/
│   │   ├── stock/
│   │   ├── transaction/
│   │   ├── user/
│   │   ├── layout/
│   │   ├── components/
│   │   └── model/
│   ├── clsInputValidation.java
│   └── Main.java
├── resources/
│   ├── css/
│   └── images/
├── Lib/
│   ├── jbcrypt-0.4.jar
│   └── mssql-jdbc-13.6.2.jre11.jar
├── database/
│   └── BloodBankDB.bak
└── README.md
```

### Layer responsibilities

- **Presentation Layer:** JavaFX screens, forms, navigation, and user interaction.
- **Business Layer:** business entities and operations used by the application.
- **Data Access Layer:** SQL Server queries and database CRUD operations.
- **Current User:** keeps information about the currently authenticated user during the application session.

## Requirements

1. **JDK 17** (or a compatible JDK configured in the IDE).
2. **JavaFX SDK** compatible with the JDK.
3. **Microsoft SQL Server**.
4. **Microsoft SQL Server JDBC Driver** (a driver JAR is included in `Lib/`).
5. **IntelliJ IDEA** or another Java IDE configured for JavaFX.

## Setup and Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Blood-Bank-Management-System.git
cd Blood-Bank-Management-System
```

Replace `YOUR-USERNAME` with your GitHub username and update the repository URL if needed.

### 2. Configure SQL Server

- Install and start Microsoft SQL Server.
- Create a database named `BloodBankDB`, or update the application configuration to match your database name.
- Prepare the required tables and relationships.
- Configure a dedicated SQL Server login with only the permissions the application needs.

**Database schema note:** The uploaded project snapshot does not contain a SQL schema or database backup script. The database and its tables must therefore be created separately before the application can connect successfully. Add a sanitized `database/` folder with your approved `.sql` creation script when available.

### 3. Configure the database connection

The connection configuration is located at:

```text
src/DataAccessLayer/clsDataAccessSetting.java
```

Do not commit real usernames, passwords, server addresses, or other secrets to GitHub. Replace hard-coded credentials with environment-based or local configuration, and rotate any password that may already have been shared.

### 4. Configure JavaFX in IntelliJ IDEA

1. Open the project in IntelliJ IDEA.
2. Configure the Project SDK to JDK 17.
3. Add the JavaFX SDK libraries to the project.
4. Configure the VM options for the JavaFX module path. Example (adjust the path to your JavaFX SDK):

```text
--module-path "C:\path\to\javafx-sdk\lib" --add-modules javafx.controls,javafx.fxml
```

5. Confirm that the Microsoft SQL Server JDBC driver and `jbcrypt-0.4.jar` are available on the project classpath.
6. Set `Main` as the main application class and run it.

The project snapshot uses IntelliJ project configuration and does not include a portable Maven or Gradle build file. JavaFX SDK paths may need to be configured on each machine.

## Project Entry Point

The application starts from `src/Main.java`. The `Main` class launches the JavaFX application and opens the login screen.

## Team Members

| Team Member | Responsibility |
|---|---|
| **Ahmed Zaid** | Business Logic |
| **El-Sayed Saleh** | Business Logic |
| **Ahmed Shawky** | GUI Development |
| **Ahmed Mohamed El-Sedimy** | GUI Development |
| **Ahmed Abdelshakour** | Database & Data Access |

## Academic Context

**Delta Technological University**  
College of Technology Industry and Energy  
IT Department

## Notes

- This is an academic project and is provided for learning and demonstration purposes.
- Do not use real patient or donor information in screenshots, sample data, or public demonstrations.
- Add database scripts, screenshots, and any additional setup instructions when they are ready.
- Security, permissions, database configuration, and all workflows should be tested before any real-world deployment.

## License

No license has been specified yet. Add a `LICENSE` file if you intend to publish the project for reuse by others.
