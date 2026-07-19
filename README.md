🚀 REST API Automation Framework | Rest Assured | Cucumber | Java
📌 Overview
This project is a scalable and reusable REST API Automation Framework developed using Java, Rest Assured, and Cucumber (BDD).

The framework leverages Layered Architecture, Builder Pattern, API Chaining, POJO Mapping, and Generic Programming principles to make API automation clean, maintainable, and extensible. With Cucumber, test scenarios are written in Gherkin syntax, ensuring better readability and collaboration between QA, developers, and business stakeholders.

🛠 Tech Stack
Java

Rest Assured

Cucumber (BDD)

Maven

Jackson (POJO Mapping)

Lombok

Log4j

Git & GitHub

📂 Framework Architecture
Feature Files (Gherkin)
│
▼
Step Definitions
│
▼
Services
│
▼
Generic RestClient
│
▼
Request Builder
│
▼
Rest Assured

🔄 State Management
AuthenticationManager → Token

ProductManager → ProductId

OrderManager → OrderId

The framework automatically stores and reuses runtime values across API calls, enabling end-to-end API chaining.

📁 Project Structure
Code
src
│
├── builders
├── client
├── config
├── constants
├── managers
├── models
├── pojo
├── services
├── specifications
├── steps
├── features
└── utils
✨ Features
Generic RestClient

Generic Request Builder

Generic RequestData Model

Generic Response Specification

Builder Pattern

Layered Architecture

API Chaining

POJO Serialization & Deserialization

Authentication Manager

Product Manager

Order Manager

Multipart Request Support

Query Parameters / Path Parameters / Form Parameters

Centralized Response Validation

Reusable Services

BDD with Cucumber (Gherkin syntax)

🔥 Implemented APIs
✅ Login

✅ Add Product (Multipart)

✅ Create Order

✅ Get Order Details

✅ Delete Product

🔗 End-to-End API Flow
Login → Add Product → Create Order → Get Order Details → Delete Product

🎯 Design Patterns Used
Layered Architecture

Builder Pattern

Singleton Manager

Generic Programming

POJO Mapping

API Chaining

▶️ How to Run
Clone the repository:

bash
git clone https://github.com/someswar01/RestApiFramework_Cucumber.git
Navigate to the project:

bash
cd RestApiFramework_Cucumber
Run the tests with Maven:

bash
mvn clean test
Or execute via Cucumber runner in your IDE.

📈 Future Enhancements
PUT & PATCH APIs

JSON Schema Validation

Extent Reports

Retry Mechanism

Data Providers

Environment Switching (QA/UAT/PROD)

Jenkins Integration

Azure Pipelines

Docker

Parallel Execution

GitHub Actions

👨‍💻 Author
Somesh C  
Automation Test Engineer

Specialized in:

Selenium with Java

Playwright

REST Assured

API Automation

TestNG & Cucumber

CI/CD

Git & GitHub

⭐ If you find this project useful, don’t forget to star the repository!

This version emphasizes Cucumber (BDD) as the test runner instead of TestNG, aligning perfectly with your new repo.
