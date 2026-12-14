# Sprint Agentic MCP – Notes Application Automation

A Java-based test automation framework for the Notes web application, combining UI automation, API testing, end-to-end testing, AI-assisted automation, and performance testing.

## Project Overview

This project automates testing of the Notes application using Selenium WebDriver, TestNG, and REST Assured. It also incorporates agentic automation components and supports parallel test execution, reusable utilities, reporting, and CI/CD integration.

**Application Under Test:**  
https://practice.expandtesting.com/notes/app

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Java 17 |
| UI Automation | Selenium WebDriver 4.35.0 |
| Test Framework | TestNG 7.11.0 |
| API Testing | REST Assured 5.5.6 |
| Build Tool | Maven |
| Browser Driver Management | WebDriverManager 6.3.4 |
| Design Pattern | Page Object Model (POM) |
| Test Data Handling | Apache POI 5.4.1 |
| Reporting | Allure 2.30.0 |
| Performance Testing | Apache JMeter |
| CI/CD | Jenkins |
| AI Integration | Groq API |

## Key Features

- UI automation for login, logout, and notes management.
- API testing using REST Assured.
- End-to-end test automation.
- Page Object Model for maintainable and reusable code.
- Parallel test execution using TestNG.
- Data-driven testing using Excel.
- Reusable utilities for browser management, waits, screenshots, configuration, and retry handling.
- Allure reporting integration.
- AI-assisted automation components, including SmartWait and NaturalLanguageController.
- Jenkins pipeline integration.
- JMeter-based API performance testing.

## Project Structure

```text
Sprint-Agentic-MCP/
│
├── src/
│   └── test/
│       ├── java/
│       │   ├── agentic/
│       │   ├── apiTests/
│       │   ├── base/
│       │   ├── e2eTests/
│       │   ├── helperUtils/
│       │   ├── listeners/
│       │   ├── pages/
│       │   └── tests/
│       │
│       └── resources/
│           └── config.properties
│
├── Jenkinsfile
├── pom.xml
├── testng.xml
├── notes_api_performance_test.jmx
├── run_perf_test.sh
├── screenshots/
├── results/
├── GeneratedData/
└── README.md
```

## Prerequisites

- Java JDK 17
- Apache Maven
- Git
- A supported web browser
- Apache JMeter (for performance testing)
- Allure Commandline (for viewing reports)
- Jenkins (optional, for CI/CD execution)

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/smit1205/Sprint-Agentic-MCP.git
```

### 2. Navigate to the project directory

```bash
cd Sprint-Agentic-MCP
```

### 3. Verify Java and Maven

```bash
java -version
mvn -version
```

### 4. Configure test data

The framework uses an Excel workbook at:

`src/test/resources/testdata.xlsx`

Create this workbook locally with the following sheets and columns:

| Sheet | Required columns |
|---|---|
| LoginData | username, password, expectedResult |
| NoteData | title, description, category |

The first row should contain column headers. The workbook is not included in this repository. Use your own test accounts and dummy test data.

### 5. Configure application settings

Review:

`src/test/resources/config.properties`

Update the required settings for your local environment.

### 6. Configure environment variables

The framework uses environment variables to manage API credentials and Notes application login credentials securely.

The following environment variables are required:

| Variable | Purpose |
|---|---|
| `GROQ_API_KEY` | Groq API authentication |
| `NOTES_EMAIL` | Notes application test account email |
| `NOTES_PASSWORD` | Notes application test account password |

On macOS/Linux, configure them in your terminal:

```bash
export GROQ_API_KEY="your_groq_api_key"
export NOTES_EMAIL="your_test_email"
export NOTES_PASSWORD="your_test_password"
```

These variables are used by the UI and end-to-end test classes. Credentials are read at runtime rather than hardcoded in the test source files.

Do not commit API keys, passwords, or other sensitive information to the repository.

## Running the Tests

Execute the TestNG suite using Maven:

```bash
mvn clean test
```

The project uses `testng.xml` to configure test execution.

The suite includes:

- UI tests
- End-to-end tests
- API tests

Parallel execution is configured at the class level with two threads.

## Test Reporting

Allure is integrated with TestNG for test reporting.

After test execution, generate and view the report using:

```bash
allure serve allure-results
```

This requires Allure Commandline to be installed.

## Performance Testing

The project includes a JMeter test plan:

`notes_api_performance_test.jmx`

A helper script is also available:

`run_perf_test.sh`

Apache JMeter is required to execute the performance test plan.

## CI/CD Integration

A `Jenkinsfile` is included to support pipeline-based test execution through Jenkins.

## Security

- Groq API credentials are read through environment variables.
- Local test data is excluded from version control.
- Use dummy test accounts when configuring the framework.
- Never commit API keys, passwords, or personal credentials.

## Author

**Smit Pidurkar**

GitHub: https://github.com/smit1205
