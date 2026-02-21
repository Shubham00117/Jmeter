# ⚡ JMeter — Performance Testing Training

Hands-on **Apache JMeter** training repository with test plans, result reports, and data files for learning **performance and load testing**.

---

## 📖 Overview

This repository contains JMeter test plans (`.jmx`) covering various performance testing scenarios — from basic thread groups and config elements to CRUD operations, data-driven testing, and HTML report generation.

---

## 📚 Test Plans

| Test Plan | Description |
|-----------|-------------|
| **Thread Group.jmx** | Basic thread group configuration & load patterns |
| **ConfigElement.jmx** | JMeter configuration elements |
| **Curd_Operation.jmx** | CRUD operation performance testing |
| **OrangeHrmlogintest.jmx** | OrangeHRM login load testing |
| **TestReadDataFromFile.jmx** | Data-driven testing from CSV files |
| **HTML Report.jmx** | Test plan with HTML report generation |
| **Test Plan2.jmx** | Additional test scenarios |
| **Blazemetertest1.jmx** | BlazeMeter integration test |

---

## 📂 Project Structure

```
Jmeter/
├── TestCases/                          # JMeter test plan files (.jmx)
│   ├── Thread Group.jmx
│   ├── ConfigElement.jmx
│   ├── Curd_Operation.jmx
│   ├── OrangeHrmlogintest.jmx
│   ├── TestReadDataFromFile.jmx
│   ├── HTML Report.jmx
│   ├── Test Plan2.jmx
│   └── Blazemetertest1.jmx
├── Report JTL/                         # Raw JTL result files
│   ├── result.jtl
│   ├── result1.jtl
│   └── result4.jtl
├── GUI Report/                         # GUI-generated HTML reports
├── HTML Report/                        # CLI-generated HTML reports
├── Result xlsx/
│   └── Result.xlsx                     # Test results in Excel
└── util/
    ├── Book1.csv                       # Test data for parameterization
    └── result.csv                      # CSV results
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **Apache JMeter** | Performance & load testing tool |
| **CSV** | Test data parameterization |
| **JTL** | Raw test result format |
| **HTML Reports** | Visual performance dashboards |

---

## 🚀 Getting Started

### Prerequisites
- Apache JMeter 5.x (download from [jmeter.apache.org](https://jmeter.apache.org/))
- Java JDK 8+

### Running Test Plans
```bash
# Open JMeter GUI
jmeter

# Run from command line
jmeter -n -t TestCases/Curd_Operation.jmx -l results.jtl

# Generate HTML report
jmeter -g results.jtl -o report-output/
```

---

## 📜 License

This project is open source and available for educational purposes.
