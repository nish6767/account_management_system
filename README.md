# Account_management_system

A Spring Boot project that showcases a comprehensive backend banking solution with secure account management, fund transfers, transaction tracking, and interest computation.
This project is built to strengthen understanding of Spring Boot REST APIs, transaction management, and data consistency using MySQL.

✨ Features
💰 Account Management System

Create, retrieve, and manage user accounts

Perform secure deposits and withdrawals

View account details and balance summaries

🔁 Fund Transfers

Transfer funds instantly between accounts

Validates sufficient balance and prevents self-transfers

Utilizes @Transactional for atomic debit/credit operations

📜 Transaction History

Automatically logs all deposits, withdrawals, and transfers

Retrieve recent transactions for a specific account

Includes timestamps and categorized transaction types

📈 Interest Calculator

Compute simple interest and total payable amount

Validates positive values for principal, rate, and time

Logic handled fully at the backend — no DB dependency

🧠 Tech Stack
Component	Technology
Backend Framework	Spring Boot 3.x
Language	Java 17
Database	MySQL / H2 (for testing)
ORM	Spring Data JPA
Validation	Jakarta Bean Validation
Testing	JUnit 5
Build Tool	Maven

🧾 API Endpoints
1️⃣ Account Management
Method	Endpoint	Description
POST	/accounts	Create a new account
GET	/accounts/{id}	Retrieve account details
POST	/accounts/{id}/deposit	Deposit money
POST	/accounts/{id}/withdraw	Withdraw money

Example Request

{
  "name": "Simon",
  "initialDeposit": 10000
}


Example Response

{
  "accountID": 101,
  "balance": 10000
}

2️⃣ Fund Transfers
Method	Endpoint	Description
POST	/accounts/transfer	Transfer funds between two accounts

Example Request

{
  "fromAccount": 101,
  "toAccount": 102,
  "amount": 1500
}


Example Response

{
  "message": "Transfer Successful",
  "fromAccount": 101,
  "toAccount": 102,
  "amountTransferred": 1500,
  "remainingBalance": 8500
}

3️⃣ Transaction History
Method	Endpoint	Description
GET	/accounts/{id}/transactions	Fetch the most recent transactions for an account

Example Response

[
  { "type": "DEPOSIT", "amount": 1000, "date": "2025-10-24" },
  { "type": "WITHDRAW", "amount": 100, "date": "2025-10-25" },
  { "type": "TRANSFER_OUT", "amount": 1500, "date": "2025-10-25" }
]

4️⃣ Interest Calculator
Method	Endpoint	Description
POST	/api/v1/interest/calculate	Calculate simple interest and total payable amount

Example Request

{
  "principal": 10000,
  "rate": 6.5,
  "time": 2
}


Example Response

{
  "Interest": 1300,
  "TotalAmount": 11300,
  "Message": "Calculation successful"
}

⚙️ Setup & Installation
1️⃣ Clone the Repository
git clone https://github.com/<your-username>/banking-system-api.git
cd banking-system-api

2️⃣ Configure the Database

Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/bankdb
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true


(You can also use H2 for quick in-memory testing.)

3️⃣ Build & Run
mvn clean install
mvn spring-boot:run


Access the API at:
👉 http://localhost:8080

🧪 Testing

Run all test cases:

mvn test


Test coverage includes:

Interest calculation logic

Transaction validation

Deposit & withdrawal consistency

Exception handling and data integrity

📁 Project Structure
src/
 ├── main/java/com/example/bankingsystem/
 │   ├── controller/       # REST Controllers
 │   ├── service/          # Business Logic
 │   ├── dto/              # Request/Response DTOs
 │   ├── model/            # JPA Entities
 │   ├── repository/       # Data Repositories
 │   └── exception/        # Custom Exceptions
 └── test/java/...         # Unit Tests

🌟 Highlights

Clean, modular architecture following SOLID principles

DTO-based request/response validation

Safe fund transfers with @Transactional

Auto-logged transaction history

Fully documented API endpoints (Postman-ready)



🪪 License

This project is for educational and demonstration purposes.
