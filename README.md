# Katalon Simple Apps Mobile

Mobile test automation project for **Simple Apps** (Android, Flutter) using **Katalon Studio 10 (Free)** with Appium.
This is a personal QA portfolio project covering manual test design, automated test scripts in Groovy, and version control with Git and GitHub.

> **Status:** In progress. See [Test Coverage](#test-coverage) for the current progress.

---

## Application Under Test

| Item | Detail |
|---|---|
| App | Simple Apps (native Android, built with Flutter) |
| Backend | Spring Boot REST API (Java 21), shared by the Web and Mobile apps |
| Database | H2 in-memory (data resets every time the backend restarts) |
| Mobile flow | Connection Settings (Host, Port, License) > Backend Configuration (JWT duration) > Login |
| User roles | Admin, Customer, Sortir, Customer Service |

The APK and backend JAR come from the bootcamp package and are **not included** in this repository.

## Tech Stack

| Tool | Version |
|---|---|
| Katalon Studio | 10.x (Free) |
| Appium | 2.x |
| Appium UiAutomator2 driver | 3.x |
| Node.js | 20 LTS |
| Android Emulator | Android Studio AVD, Android 14 (API 34) |
| Language | Groovy |
| Version control | Git and GitHub |

## Project Structure

```
katalon-simpleapps-mobile/
├── Test Cases/          # Test case definitions
├── Scripts/             # Groovy scripts for each test case
├── Object Repository/   # Mobile test objects (locators), grouped by screen
├── Test Suites/         # Test suites
├── Profiles/            # Execution profiles and global variables
├── Keywords/            # Custom keywords
├── Data Files/          # Test data
├── settings/            # Project settings
└── README.md
```

Generated folders such as `Reports/`, `Libs/`, and `bin/` are excluded through `.gitignore`.

## Prerequisites

1. Katalon Studio 10 installed and activated.
2. Node.js 20 LTS, Appium 2, and the UiAutomator2 3.x driver:
   ```
   npm install -g appium@2
   appium driver install uiautomator2@3.10.0
   ```
3. Android Studio with a running emulator, and `ANDROID_HOME` set to the Android SDK folder.
4. Katalon Appium directory set in **Window > Katalon Studio Preferences > Katalon > Mobile**.
5. The Simple Apps backend running on port `8080` (`java -jar simple-apps-backend-0.0.1-SNAPSHOT.jar`).
6. The Simple Apps APK installed on the emulator (`adb install -r app-release.apk`).

## How to Run

1. Clone this repository:
   ```
   git clone https://github.com/ricndraaa/katalon-simpleapps-mobile.git
   ```
2. Open the project in Katalon Studio (**File > Open Project**).
3. Review the values in **Profiles > default**. From the Android Studio emulator, the backend host is `10.0.2.2`.
4. Open a test case or test suite, click the arrow next to **Run**, choose **Android**, then select the emulator.
5. Check the results in the **Log Viewer** tab. Test suite reports are saved in the `Reports/` folder.

> Katalon Studio Free does not support command-line or CI execution (this requires a Katalon Runtime Engine license), so tests are run from the Katalon Studio GUI.

## Test Coverage

Test cases are documented in a Google Sheets test case report (scenarios, steps, test data, expected and actual results, defects, and progress matrix).

| Category | Total | Automated | Manual |
|---|---|---|---|
| Positive | 10 | 8 | 2 |
| Negative | 13 | 12 | 1 |

### Automation Progress

- [ ] TC-P01 Connect to backend with valid Host, Port, and License
- [ ] TC-P02 Fill in a valid JWT duration
- [ ] TC-P03 to TC-P06 Login with each role
- [ ] TC-P07 Mode indicator is displayed
- [ ] TC-P08 Captcha value is available in TESTING mode
- [ ] TC-N01 to TC-N13 Negative scenarios (connection, configuration, login, session)

## Author

**ricndraaa** - [GitHub](https://github.com/ricndraaa)
