# SIGEPA — Order and Operations Management System

A Java desktop application for managing customers, orders, inventory, production, and deliveries.

## Overview

SIGEPA (Sistema Integral de Gestión de Pedidos) is organized into service, data-access, and model layers. It provides workflows for handling orders and operational data, with a desktop interface built using Java Swing.

## Main modules

- User authentication.
- Customer management.
- Product and order management.
- Inventory tracking, including stock movements and replenishment needs.
- Production order management.
- Delivery management.
- CSV export for inventory data.

## Architecture

- **Models** represent the main business entities.
- **DAO classes** handle database access.
- **Services** implement application operations and coordinate data access.
- **UI** contains the Java Swing desktop interface.
- **Utilities** provide database connection and CSV export support.

## Technology

- Java 17
- Maven
- Java Swing
- MySQL
- MySQL Connector/J

## Requirements

- JDK 17 or newer.
- Maven.
- A MySQL server and a database initialized with the SQL script in `database/sigepa.sql`.

## Build

Compile the project with Maven:

```bash
mvn clean package
```

Run the application from your IDE using the main class:

```
com.sigepa.Main
```

The repository also contains a Swing desktop interface in `com.sigepa.ui.SigepaDesktop`.

## Configuration and security

Configure database access for your local environment. Never commit production credentials or real customer and operational data.

## Project structure

- `src/main/java/com/sigepa/model/`
- `src/main/java/com/sigepa/dao/`
- `src/main/java/com/sigepa/service/`
- `src/main/java/com/sigepa/ui/`
- `src/main/java/com/sigepa/util/`
- `database/`
