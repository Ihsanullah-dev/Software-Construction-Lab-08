# Lab 08 – Software Maintenance

## University of Engineering and Technology, Abbottabad Campus

### Course Information

- **Course Code:** SE-206
- **Course Name:** Software Construction & Development
- **Department:** Software Engineering
- **Semester:** 5th Semester
- **Lab Number:** 08
- **Lab Title:** Software Maintenance
- **Instructor:** Engr. Rizwan Shah

## Student Information

- **Name:** Ihsan Ullah
- **Registration No:** 24ABSWE0026


**Submitted Date:** 27 November 2026

## Project Description

This lab focuses on software maintenance techniques used to improve existing software applications. It covers code refactoring, defensive programming, immutable boundaries, and structured logging.

The main purpose is to make software easier to understand, more reliable, and easier to maintain.

## Lab Tasks

### Task 1 – Refactoring Legacy Code (Smell Removal)

**Objective:**

Identify and remove maintainability anti-patterns.

**Implementation:**

- Refactored the existing code to improve its structure.
- Used separate classes for PDF and CSV report formatting.
- Implemented notification handling using separate classes.
- Improved report management and code organization.

**Main Classes:**

- ReportFormatter.java
- PdfReportFormatter.java
- CsvReportFormatter.java
- ReportManager.java
- Notifier.java
- ConsoleNotifier.java
- OrderService.java

**Output:**

- PDF report generated successfully.
- CSV report generated successfully.
- Console notifications displayed successfully.
- Maven build completed successfully.

### Task 2 – Fail-Fast and Immutable Boundaries

**Objective:**

Build a robust, defensive domain model.

**Implementation:**

- Applied validation to bank transfer amounts.
- Prevented transfers with negative or zero amounts.
- Checked for null account references.
- Used early validation to prevent invalid operations.

**Main Classes:**

- BankTransfer.java
- BankTransferDemo.java

**Output:**

- Negative amount validation tested successfully.
- Null account validation tested successfully.
- Appropriate exceptions displayed for invalid inputs.
- Validation tests completed successfully.

### Task 3 – Structured Tracing (SLF4J MDC)

**Objective:**

Understand operational diagnosability in production logs.

**Implementation:**

- Used SLF4J MDC for structured logging.
- Assigned unique transaction IDs to payment operations.
- Added transaction context to log messages.
- Cleared MDC context after each payment operation.

**Main Classes:**

- PaymentProcessor.java
- PaymentDemo.java

**Output:**

- First payment processed with transaction ID TXN-1001.
- Second payment processed with transaction ID TXN-1002.
- Transaction context cleared after processing.
- Application build completed successfully.

---

## Project Structure

Lab08_SoftwareMaintenance/
│
├── Source Packages/
│   └── com.uet.construction.lab08_softwaremaintenance/
│       ├── BankTransfer.java
│       ├── BankTransferDemo.java
│       ├── ConsoleNotifier.java
│       ├── CsvReportFormatter.java
│       ├── Lab08_SoftwareMaintenance.java
│       ├── Main.java
│       ├── Notifier.java
│       ├── OrderService.java
│       ├── PaymentDemo.java
│       ├── PaymentProcessor.java
│       ├── PdfReportFormatter.java
│       ├── ReportFormatter.java
│       ├── ReportManager.java
│       └── VipDiscount.java
│
├── Test Packages/
│   └── OrderServiceTest.java
│
├── Dependencies
├── Test Dependencies
├── Java Dependencies
└── Project Files
```

## Technologies and Tools Used

- Java
- Apache NetBeans IDE
- Maven
- JUnit
- SLF4J MDC
- Git and GitHub

## Conclusion

In this lab, I learned different software maintenance techniques. I practiced refactoring legacy code, improving code organization, applying fail-fast validation, protecting data, and implementing structured logging with SLF4J MDC.

These techniques help improve software quality, reliability, readability, and maintainability.

---

**Submitted By:** Ihsan Ullah  
**Registration No:** 24ABSWE0026  
**Department:** Software Engineering  
**University:** UET Abbottabad Campus
