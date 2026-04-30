# Problem Statement 13: CuraHealth – Selenium-Java Test Automation Framework for a Healthcare Appointment Portal

##  Project Overview

CuraHealth Automation is a comprehensive test automation framework built using **Selenium WebDriver, TestNG, and Maven**. It automates testing for the CURA Healthcare Services application, which is a demo healthcare appointment booking system.

The framework is designed to validate key workflows such as:
- User authentication  
- Appointment booking  
- Appointment history  
- Multiple appointment handling  
- Form validation  

It follows the **Page Object Model (POM)** design pattern and supports **data-driven testing** using TestNG DataProviders.

---

##  Project Details

- **Project Name:** curahealth-automation  
- **Group ID:** com.srm.hackathon  
- **Artifact ID:** curahealth-automation  
- **Version:** 0.0.1-SNAPSHOT  
- **Type:** Test Automation Framework (JAR)  
- **Application URL:** https://katalon-demo-cura.herokuapp.com/  

---

## Technology Stack

| Technology | Version | Purpose |
|-----------|--------|--------|
| Java | 8+ | Programming Language |
| Selenium WebDriver | 4.34.0 | Web Automation |
| TestNG | 7.10.2 | Test Framework |
| WebDriverManager | 5.9.2 | Driver Management |
| Apache POI | 5.4.1 | Excel Data Handling |
| Extent Reports | 5.1.1 | Reporting |
| GSON | 2.10.1 | JSON Handling |
| Maven Surefire Plugin | 3.1.2 | Test Execution |

## Project Structure


```
curahealth-automation/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/srm/hackathon/curahealth/
│   │   │       ├── base/
│   │   │       │   └── BasePage.java
│   │   │       ├── factory/
│   │   │       │   ├── DriverFactory.java
│   │   │       │   └── DriverManager.java
│   │   │       ├── pages/
│   │   │       │   ├── HomePage.java
│   │   │       │   ├── LoginPage.java
│   │   │       │   ├── AppointmentPage.java
│   │   │       │   ├── ConfirmationPage.java
│   │   │       │   ├── HistoryPage.java
│   │   │       │   └── ProfilePage.java
│   │   │       └── utils/
│   │   │           ├── ConfigReader.java
│   │   │           ├── ScreenshotUtil.java
│   │   │           ├── ExtentManager.java
│   │   │           ├── ExcelUtil.java
│   │   │           └── JsonReader.java
│   │   └── resources/
│   │       └── config.properties
│   └── test/
│       ├── java/
│       │   └── com/srm/hackathon/curahealth/
│       │       ├── base/
│       │       │   └── BaseTest.java
│       │       ├── tests/
│       │       │   ├── AuthenticationTest.java
│       │       │   ├── AppointmentBookingTest.java
│       │       │   ├── AppointmentHistoryTest.java
│       │       │   ├── MultipleAppointmentsTest.java
│       │       │   └── FormValidationTest.java
│       │       ├── dataproviders/
│       │       │   ├── LoginDataProvider.java
│       │       │   └── AppointmentDataProvider.java
│       │       └── listeners/
│       │           └── TestListener.java
│       └── resources/
│           ├── appointmentData.json
│           └── testdata/
│               └── LoginData.xlsx
├── reports/
│   └── ExtentReport.html
├── screenshots/
│   ├── testBookAppointment_*.png
│   ├── testMultipleAppointments_*.png
│   ├── testPastDateValidation_*.png
│   └── ...(Other Screenshots)
├── test-output/
│   └── ... (TestNG reports)
├── target/
│   ├── classes/
│   ├── test-classes/
│   ├── surefire-reports/
│   └── ...(Other built artifacts)
├── pom.xml
├── testng.xml
├── Design Document.pdf
├── README.md
└── .classpath, .project, .settings/
```

##  Framework Architecture

The framework follows a **layered architecture**:

###  Layers

1. **Test Layer**
   - Contains all test classes  
   - Executes test scenarios  

2. **Page Layer**
   - Contains Page Object classes  
   - Handles UI interactions  

3. **Base Layer**
   - Common setup and teardown  
   - WebDriver initialization  

4. **Utility Layer**
   - Reusable helper classes (config, waits, reporting, screenshots)  

5. **Data Layer**
   - JSON and Excel test data  

 Ensures:
- Low coupling  
- High cohesion  
- Scalability  

---

## Design Patterns Used

### 1. Page Object Model (POM)
- Each page is a separate class  
- UI elements and actions are encapsulated  
- Improves maintainability  

### 2. Factory Pattern
- DriverFactory initializes WebDriver  
- Supports multiple browsers  

### 3. Singleton Pattern
- DriverManager uses ThreadLocal  
- One driver per thread  

### 4. Data Provider Pattern
- TestNG DataProviders supply data  
- Supports Excel & JSON  

### 5. Listener Pattern
- Captures test events  
- Handles reporting and screenshots  

---

##  Core Components

### Base Classes
- **BasePage.java**
  - Common reusable methods (click, sendKeys, waits)

- **BaseTest.java**
  - Setup and teardown  
  - Driver initialization  

---

### Factory Classes
- **DriverFactory.java**
  - Creates WebDriver instances  

- **DriverManager.java**
  - Manages driver lifecycle (Thread-safe)  

---

### Page Classes
- HomePage  
- LoginPage  
- AppointmentPage  
- ConfirmationPage  
- HistoryPage  
- ProfilePage  

---

### Utility Classes
- ConfigReader → Reads config.properties  
- ScreenshotUtil → Captures screenshots  
- ExtentManager → Report generation  
- ExcelUtil → Excel data handling  
- JsonReader → JSON parsing  

---

## Test Modules

###  AuthenticationTests
- Valid login  
- Invalid login  

###  AppointmentBookingTests
- Book appointment with different inputs  

###  AppointmentHistoryTests
- View appointment history  

### MultipleAppointmentsTests
- Book multiple appointments  

###  FormValidationTests
- Validate required fields  
- Error handling  

---

##  Configuration

###  config.properties
browser=chrome
baseUrl=https://katalon-demo-cura.herokuapp.com/

timeout=10
headless=true
username=John Doe
password=ThisIsNotAPassword


---

##  Running Tests

### Run All Tests
```
mvn clean test
```


### Run Specific Group ```mvn clean test -Dgroups="AuthenticationTests"```


### Parallel Execution
- Configured in `testng.xml`  
- Thread count: **5**  

---

##  Reports

### Extent Report
- Location: `reports/ExtentReport.html`

### TestNG Report
- Location: `test-output/index.html`

### Screenshots
- Stored in `screenshots/`  
- Captured on failures  

---

##  Key Testing Strategies

### Data Management
- JSON & Excel-based data  
- Dynamic test inputs  

### Wait Strategy
- Explicit waits  
- Centralized WaitUtils  

### Error Handling
- Assertions  
- Alert handling  
- Screenshot capture  

### Test Isolation
- Independent tests  
- No shared state  
- Fresh browser sessions  

---

##  Best Practices

- Page Object Model (POM)  
- Reusable components  
- External configuration  
- Data-driven testing  
- Parallel execution  
- Listener-based reporting  
- Screenshot capture  

---

##  Troubleshooting

### WebDriver Issues
- Ensure internet connection  
- WebDriverManager handles drivers  

### Timeout Issues
- Increase timeout in config.properties  

### Parallel Execution Issues
- Avoid shared variables  
- Use ThreadLocal  

### Report Issues
- Check permissions  
- Verify dependencies  

##  Contributing

- Follow POM structure  
- Use reusable methods  
- Add proper comments  
- Update documentation  

## Last Updated

April 2026

## Author
Bhavya Sree Kasa
