# 🛒 rozetka-automation-selenium

A BDD-based automated UI testing suite for the [Rozetka](https://rozetka.com.ua/) e-commerce platform. Built using **Selenium WebDriver**, **Cucumber (JUnit)**, and **Maven**.

## 🌟 Features

*   **BDD with Cucumber:** Scenarios written in Gherkin for clarity and collaboration.
*   **Page Object Model (POM):** Scalable and maintainable architecture.
*   **Selenium Manager:** Automatic driver management (no manual binary setup required).
*   **Comprehensive Test Coverage:**
    *   Shopping Cart functionality.
    *   Sign-up validation.
    *   Language switching.
    *   Search by keywords and result sorting.
*   **Logging:** Integrated with **Log4j2** for detailed execution logs.

---

## 🛠️ Prerequisites

*   **Java 17** or higher.
*   **Maven** installed.
*   **Chrome** or **Firefox** browser.

---

## 🚀 Getting Started

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/sedmaya/rozetka-automation-selenium.git
    cd rozetka-automation-selenium
    ```

2.  **Run the Tests:**
    Execute the following Maven command:
    ```bash
    mvn clean test
    ```

---

## 📂 Project Structure

*   `src/main/java/com/rozetka/pages`: Page Object classes.
*   `src/main/java/com/rozetka/driver`: WebDriver initialization logic.
*   `src/test/java/com/rozetka/steps`: Cucumber step definitions.
*   `src/test/resources/com.rozetka.features`: Gherkin feature files.

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
