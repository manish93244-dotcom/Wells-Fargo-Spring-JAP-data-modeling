Your `README.md` file for Task-02 is ready.
[file-tag: code-generated-file-0-1781553074691706808]

Here is the complete code and structure for your repository documentation. You can save this text directly as a `README.md` file in the root directory of your cloned project via IntelliJ, or use the generated file above.

```markdown
# Task 2: Implementing the JPA Data Model

This repository contains the backend data layer implementation for the Wells Forge Client Management System, developed as part of the Wells Fargo Software Engineering Simulation. The goal of this task is to translate the approved Entity-Relationship Diagram (ERD) from Task 1 into concrete, production-ready Java Persistence API (JPA) entities using the Spring Boot framework.

## 📋 Project Requirements Checklist

- [x] **Relational Schema Translation**: Mapping database tables for Advisors, Clients, Portfolios, and Securities.
- [x] **JPA Mapping Compliance**: Annotating all entities with `@Entity` using standard specifications.
- [x] **Primary Key Generation**: Guaranteeing auto-incrementing identity strategies (`GenerationType.IDENTITY`) for all IDs.
- [x] **Data Integrity Constrains**: Explicitly mapping instance variables with `@Column` fields or specific relationship cardinalities.
- [x] **Encapsulation & POJO Standards**: Implementing mandatory zero-argument default constructors, overloaded parameter-initializing constructors, and comprehensive getters/setters for clean interface exposures.

---

## 🗄️ Relational Architecture & Cardinality

The system enforces structured relational integrity to model relationships seamlessly between operational users and their portfolio management interfaces:

1. **Advisor $\rightarrow$ Client (`One-to-Many`)**: A single Financial Advisor can manage a portfolio of multiple distinct clients. Managed via a bi-directional mapping using a `mappedBy` configuration.
2. **Client $\rightarrow$ Portfolio (`One-to-One`)**: Every client maps directly to a singular, unique investment portfolio. Enforced via a unique foreign key constraint (`unique = true`) on the join column.
3. **Portfolio $\rightarrow$ Security (`One-to-Many`)**: Each portfolio can track zero or more individual security positions. It supports cascade operations (`CascadeType.ALL`), ensuring asset transactions cleanly update along with the root portfolio asset container.

---

## 🛠️ Data Model Implementation Details

### 1. Advisor Entity (`Advisor.java`)
Represents the system users who manage multi-client distributions. Includes internal collections mapping down downstream clients lazily.
* **Attributes**: `id` (PK), `firstName`, `lastName`, `email` (Unique).

### 2. Client Entity (`Client.java`)
Models individual client records assigned cleanly to specific strategic advisors. Holds unique execution lines out to investment portfolios.
* **Attributes**: `id` (PK), `firstName`, `lastName`, `email` (Unique), `advisor_id` (FK), `portfolio` (1:1 Reference).

### 3. Portfolio Entity (`Portfolio.java`)
The structural layer that holds grouped assets. Links back into clients while serving as the operational parent for multiple security instances.
* **Attributes**: `id` (PK), `client_id` (FK, Unique), `securities` (1:N Collection).

### 4. Security Entity (`Security.java`)
Tracks specific granular financial parameters for assets held inside a client portfolio as outlined in structural project documentation.
* **Attributes**: 
  - `id` (PK)
  - `portfolio_id` (FK)
  - `name` (String)
  - `category` (String - e.g., Equities, Fixed-Income, Mutual Funds)
  - `purchaseDate` (LocalDate)
  - `purchasePrice` (BigDecimal for high-precision currency arithmetic)
  - `quantity` (Integer)

---

## ⚙️ Compilation & Deployment Instructions

### Prerequisites
* **Java Development Kit (JDK)**: Version 17 or higher
* **Integrated Development Environment**: IntelliJ IDEA (Recommended)
* **Build Tool**: Maven or Gradle (Configured in the project root)

### Steps to Run and Verify
1. Open the project root in IntelliJ IDEA.
2. Allow your IDE to import dependencies from the build file configuration (`pom.xml` or `build.gradle`).
3. Navigate to the `src/main/java/com/wellsfargo/project/entities/` folder to inspect the generated entity files.
4. Compile and verify compile-time class paths by running:
   ```bash
   ./mvnw clean compile
