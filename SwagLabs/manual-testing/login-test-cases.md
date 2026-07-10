# Swag Labs

Link:
[Swag Labs](https://www.saucedemo.com/)

> **Purpose:** The purpose of this document is to document and execute login test cases for the demo application `Swag Labs`.

## 1. Test Case Documentation

| **Field** | **Description** |
|-----------|-----------------|
| Module    | Login           |
| Test Environment    | Chrome 126, Windows 10, https://www.saucedemo.com |
| Tester    | Radhe Khoju Shrestha |
| Date      | 10-July-2026 |


## 2. Test Data Used
| **Field** | **Value** |
|-----------|-----------|
|Registered User | standard_user |
|Registered Password | secret_sauce|
|Un-registered User | random_user |
|Un-registered Password | random_password |

## 3. Test Cases

| **Test Case ID** | **Scenario** | **Steps** | **Test Data** | **Expected Result** | **Actual Result** | **Status** | **Priority** |
|-|-|-|-|-|-|-|-|
|TC_LOGIN_001 | Login with valid username and password | 1. Go to https://www.saucedemo.com 2. Enter Username 3. Enter Password 4. Click Login | Username: standard_user, Password: secret_sauce | User redirected to https://www.saucedemo.com/inventory.html | User redirected to https://www.saucedemo.com/inventory.html | Pass | High |
|TC_LOGIN_002 | Login with registered username and wrong   password | 1. Go to https://www.saucedemo.com 2. Enter Username that is registered 3. Enter wrong Password 4. Click Login | Username: standard_user, Password: random_password | Show Error Message and user not being redirected to https://www.saucedemo.com/inventory.html | Error message thrown and user not being redirected to https://www.saucedemo.com/inventory.html | Pass | High |
|TC_LOGIN_003 | Login with unregistered username and registered password | 1. Go to https://www.saucedemo.com 2. Enter Username which is not registered 3. Enter correct Password 4. Click Login | Username: random_user, Password: secret_sauce | Error message thrown and user not being redirected to https://www.saucedemo.com/inventory.html | Error message shown and user not being redirected to https//:www.saucedemo.com/inventory.html| Pass | Medium |
|TC_LOGIN_004 | Login with empty username and password | 1. Go to https://www.saucedemo.com 2. Leave the username and password field blank 3. Click Login | Username: (blank), Password: (blank) | show proper validation and prompt user to insert username and password | prompted user to insert username and password| Pass | Medium |
|TC_LOGIN_005 | Email Field Case Sensitivity | 1. Go to https://www.saucedemo.com 2. Enter Username in unmatching case 3. Enter correct Password 4. Click Login | Username: Standard_User, Password: secret_sauce | show error message saying that the said username is not registered in the server | error message saying the username and password is not registered in the service| Pass | Medium |

## 4. Summary
Total Test Cases: 5
Passed: 5
Failed: 0
Defects Found: 0

All executed login test scenarios passed successfully. No defects were identified during testing.