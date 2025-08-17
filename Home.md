Automation exercise-Selenium-Pytest + BDD Wiki

Welcome to the Automation exercise-Selenium-Pytest + BDD wiki!
This repository contains an end-to-end Selenium automation framework using Python, Pytest, Behave (BDD), and the Page Object Model (POM) design pattern. It automates functional testing for the Automation Exercise demo application.

🚀 Features

Selenium WebDriver for browser automation

Pytest for test execution

Behave for BDD-style scenarios

Page Object Model (POM) for maintainable code

HTML and Allure reports for test results

Pytest fixtures (conftest.py) for setup & teardown

Automated test execution using run_bdd_pytest.bat

📂 Project Structure
Automationexercise-Selenium-Pytest/
│── selenium_tests/
│   ├── pages/        # Page object classes (locators + actions)
│   ├── test_pages/   # Test cases using Pytest
│── features/          # BDD feature files and step definitions (Behave)
│── utilities/         # Helper methods and reusable code
│── reports/           # Generated test reports (HTML & Allure)
│── conftest.py        # Pytest fixtures and browser setup
│── run_bdd_pytest.bat # Batch file to run tests automatically
│── requirements.txt   # Dependencies

⚙️ Installation & Setup

Clone the repository

git clone https://github.com/akashkattempudi/Automationexercise-Selenium-Pytest.git
cd Automationexercise-Selenium-Pytest


Create a virtual environment

# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python -m venv venv
source venv/bin/activate


Install dependencies

pip install -r requirements.txt

▶️ Running Tests

Run all tests (HTML report)

pytest -v --html=reports/report_chrome.html --self-contained-html


Run all tests (Allure report)

pytest -v --alluredir=reports/allure-results
allure serve reports/allure-results


Run BDD (Behave) tests

behave


Run tests automatically using batch file

run_bdd_pytest.bat


Run a specific test file

pytest selenium_tests/test_pages/test_login.py -v

📊 Reports

HTML Report: Opens in browser, shows detailed results.

Allure Report: Interactive and visually rich, with test steps and failure screenshots.

Reports are stored in: reports/ directory

✅ Current Status

Selenium + Pytest + Behave framework is fully set up

HTML & Allure reports configured

Tests implemented for:

Login

Registration

Cart functionality

Utilities and helper methods are available

🛠️ Project Roadmap

Future improvements include:

Add more test cases (checkout, search, etc.)

Cross-browser testing

Integrate with CI/CD pipelines (GitHub Actions, Jenkins)

Add screenshots for failed tests automatically

Improve test coverage and maintainability

📋 Contribution Guidelines

Fork the repository

Create a branch for new features/fixes

Follow the Page Object Model structure for new tests

Submit a pull request for review

💡 Tips & Best Practices

Keep .idea/ and __pycache__/ files ignored in .gitignore

Always pull remote changes before pushing commits

Update README and wiki as project evolves

For new pages or utilities, follow the existing folder structure