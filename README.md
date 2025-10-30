# Account_management_system

A Spring Boot project simulating a basic **banking system**
with account management, fund transfers, transaction history, and an
interest calculator. This project is designed to practice **REST API
development**, **transaction handling**, and **data consistency** using
Spring Boot and MySQL.

------------------------------------------------------------------------

## ✨ Features

### 💰 Account Management

-   Create new accounts
-   Deposit and withdraw funds
-   View account details and balance

### 🔁 Fund Transfers

**Method:** POST\
**Endpoint:** `/accounts/transfer`\
**Description:** Transfer funds between two accounts


### 🧾 Transaction History

**Method:** GET\
**Endpoint:** `/accounts/{id}/transactions`\
**Description:** Fetch the most recent transactions for an account

**Example Response:**

``` json
[
  { "type": "DEPOSIT", "amount": 1000, "date": "2025-10-24" },
  { "type": "WITHDRAW", "amount": 100, "date": "2025-10-25" },
  { "type": "TRANSFER_OUT", "amount": 1500, "date": "2025-10-25" }
]
```

### 🧮 Interest Calculator

**Method:** POST\
**Endpoint:** `/api/v1/interest/calculate`\
**Description:** Calculate simple interest and total payable amount

**Example Request:**

``` json
{
  "principal": 10000,
  "rate": 6.5,
  "time": 2
}
```

**Example Response:**

``` json
{
  "Interest": 1300,
  "TotalAmount": 11300,
  "Message": "Calculation successful"
}
```

------------------------------------------------------------------------

## ⚙️ Setup & Installation

### 1️⃣ Clone the Repository

``` bash
git clone https://github.com/<your-username>/banking-system-api.git
cd banking-system-api
```

### 2️⃣ Configure the Database

Update `application.properties`:

``` properties
spring.datasource.url=jdbc:mysql://localhost:3306/bankdb
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

*(You can also use H2 for quick in-memory testing.)*

### 3️⃣ Build & Run

``` bash
mvn clean install
mvn spring-boot:run
```

Access the API at:\
👉 <http://localhost:8080>

------------------------------------------------------------------------

## 🧪 Testing

Run all test cases:

``` bash
mvn test
```

**Test coverage includes:**

-   Interest calculation logic\
-   Transaction validation\
-   Deposit & withdrawal consistency\
-   Exception handling and data integrity

------------------------------------------------------------------------

## 📁 Project Structure

    src/
     ├── main/java/com/example/bankingsystem/
     │   ├── controller/       # REST Controllers
     │   ├── service/          # Business Logic
     │   ├── dto/              # Request/Response DTOs
     │   ├── entity/            # JPA Entities
     │   ├── repository/       # Data Repositories
     │   └── exception/        # Custom Exceptions
     └── test/java/...         # Unit Tests

------------------------------------------------------------------------

## 🌟 Highlights

✅ Clean, modular architecture following SOLID principles\
✅ DTO-based request/response validation\
✅ Safe fund transfers with `@Transactional`\
✅ Auto-logged transaction history\
✅ Fully documented API endpoints (Postman-ready)

------------------------------------------------------------------------


## 🪪 License

This project is for educational and demonstration purposes.

------------------------------------------------------------------------
