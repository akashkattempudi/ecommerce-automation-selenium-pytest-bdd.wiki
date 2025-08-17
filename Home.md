Automationexercise-Selenium-Pytest Wiki

Welcome to the Automationexercise-Selenium-Pytest wiki!
This wiki provides a detailed guide, roadmap, and status of the project, along with instructions for running tests and generating reports.

1. Project Overview

This repository contains an end-to-end Selenium automation framework using Python, Pytest, and the Page Object Model (POM) design pattern. It automates functional testing for the Automation Exercise demo application.

Key Features:

Selenium WebDriver for browser automation

Pytest for test execution

Page Object Model (POM) for maintainable code

HTML and Allure reports for test results

Pytest fixtures (conftest.py) for setup & teardown

2. Project Structure
Automationexercise-Selenium-Pytest/
│── selenium_tests/
│   ├── pages/        # Page object classes (locators + actions)
│   ├── test_pages/   # Test cases using Pytest
│── utilities/         # Helper methods and reusable code
│── reports/           # Generated test reports (HTML & Allure)
│── conftest.py        # Pytest fixtures and browser setup
│── requirements.txt   # Dependencies

3. Installation & Setup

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

4. Running Tests

Run all tests with HTML report

pytest -v --html=reports/report_chrome.html --self-contained-html


Run all tests with Allure report

pytest -v --alluredir=reports/allure-results
allure serve reports/allure-results


Run a specific test file

pytest selenium_tests/test_pages/test_login.py -v

5. Reports

HTML Report: Opens in browser, shows detailed results.

Allure Report: Interactive and visually rich, with test steps and failure screenshots.

Reports are stored in:
reports/ directory

6. Current Status

Selenium + Pytest framework ready

HTML & Allure reports configured

Tests implemented for:

Login

Registration

Cart functionality

Utilities and helper methods available

7. Project Roadmap

Future improvements include:

Add more test cases (checkout, search, etc.)

Cross-browser testing

Integrate with CI/CD pipelines (GitHub Actions, Jenkins)

Add screenshots for failed tests automatically

Improve test coverage and maintainability

8. Contribution Guidelines

Fork the repository

Create a branch for new features/fixes

Follow the Page Object Model structure for new tests

Submit a pull request for review

9. Tips & Best Practices

Keep .idea/ and __pycache__/ files ignored in .gitignore

Always pull remote changes before pushing commits

Update README and wiki as project evolves

For new pages or utilities, follow the existing folder structure

If you want, I can also write a polished “one-liner summary” at the top so your wiki looks professional immediately when someone visits it.

Do you want me to do that?

You said:
https://github.com/akashkattempudi/Automationexercise-Selenium-Pytest/wiki
check my wiki
ChatGPT said:

I’ve reviewed your [GitHub wiki](https://github.com/akashkattempudi/Automationexercise-Selenium-Pytest/wiki), and it’s a solid start! However, there are a few areas where we can enhance clarity, consistency, and completeness. Here's a refined version of your wiki:

Automationexercise-Selenium-Pytest Wiki

Welcome to the Automationexercise-Selenium-Pytest wiki!
This repository contains an end-to-end Selenium automation framework using Python, Pytest, and the Page Object Model (POM) design pattern. It automates functional testing for the Automation Exercise demo application.

🚀 Features

Selenium WebDriver for browser automation

Pytest for test execution

Page Object Model (POM) for maintainable code

HTML and Allure reports for test results

Pytest fixtures (conftest.py) for setup & teardown

📂 Project Structure
Automationexercise-Selenium-Pytest/
│── selenium_tests/
│   ├── pages/        # Page object classes (locators + actions)
│   ├── test_pages/   # Test cases using Pytest
│── utilities/         # Helper methods and reusable code
│── reports/           # Generated test reports (HTML & Allure)
│── conftest.py        # Pytest fixtures and browser setup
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

Run all tests with HTML report

pytest -v --html=reports/report_chrome.html --self-contained-html


Run all tests with Allure report

pytest -v --alluredir=reports/allure-results
allure serve reports/allure-results


Run a specific test file

pytest selenium_tests/test_pages/test_login.py -v

📊 Reports

HTML Report: Opens in browser, shows detailed results.

Allure Report: Interactive and visually rich, with test steps and failure screenshots.

Reports are stored in:
reports/ directory

✅ Current Status

Selenium + Pytest framework is fully set up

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