# Assignment 1 - Transliteration Accuracy Testing

**Course:** BSc (Hons) in Information Technology - Year 3  
**Module:** IT3040-ITPM  

**Objective**
The primary objective of this project is to evaluate the accuracy of a Singlish-to-Sinhala transliteration tool ([PixelsSuite Chat Translator](https://www.pixelssuite.com/chat-translator)) using an automated testing script.

**Tech Stack**
- **Python**
- **Playwright** (for browser automation)
- **OpenPyXL** (for interacting with Excel test files)

**Prerequisites**
Before you begin, ensure you have the following requirements met:
- **Python 3.11** or **Python 3.12** installed on your system.
- **Google Chrome** or **Chromium** browser installed.

**Project Structure**
```text

test_automation.py                 # Main Python script for running the automated tests
Assignment 1 - Test cases.xlsx     # Excel file containing test scenarios and results
```

**Installation**

Follow these steps to set up the project locally:

1. **Navigate to the project directory** ( `cd C:\Users\User\Desktop\IT23160798`) in your terminal.

2. **Update pip** to the latest version:
   ```bash
   pip install -U pip
   ```

3. **Install the required Python dependencies**:
   ```bash
   pip install playwright openpyxl
   ```

4. **Install Playwright browser binaries**:
   ```bash
   playwright install
   ```

**How to Run the Tests**

To execute the automated tests, follow these instructions carefully:

1. **Prepare the Test Data**: Open `Assignment 1 - Test cases.xlsx` and ensure that the **'Input'** and **'Expected output'** columns are thoroughly filled out with your specific test cases.

2. **Execute the Script**: Run the following command in your terminal:
   ```bash
   py test_automation.py --excel "C:\Users\User\Desktop\IT23160798\Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
   ```

3. **Review the Results**: Once initiated, the script will automatically process the inputs from the Excel sheet on the target web application. It will then automatically fill the **'Actual output'** and **'Status'** columns in the `Assignment 1 - Test cases.xlsx` file.
