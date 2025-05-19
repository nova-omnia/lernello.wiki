## Table of Contents
1. [Objective](#objective)
2. [Test Types](#test-types)
3. [Test Environment](#test-environment)
4. [Test Planning](#test-planning)
5. [Test Results](#test-results)

## Objective

The objective of this test concept is to ensure that all essential functions of Lernello are covered by automated and manual tests. Automated tests are focused on the service layer, where the business logic resides. Manual testing is used primarily for user interface and interaction scenarios.

## Test Types

- **Manual Tests** are used for all areas where user interaction is involved. This includes both user inputs and outputs such as text, feedback, and UI behaviors. All components handling the user interface and interaction should be tested manually.

- **Automated Tests** are strictly applied to classes in the **service layer**, where the core functionality is implemented. Testing other layers automatically was intentionally avoided as it does not add value in this context.

## Test Environment

To ensure smooth operation and meet project requirements, testing is conducted in both the VS Code and IntelliJ environments.

Commands for execution and testing:
- `./gradlew run` – to run the application
- `./gradlew test` – to execute tests

These commands ensure consistent behavior and reliable test execution across environments.

## Test Planning

Automated tests should be written alongside the implementation of service layer features, in accordance with team agreements. Manual testing is done continuously during development. The goal is to complete development one week prior to submission, allowing time for final testing and bug fixing.

---

# Test Results

This test strategy ensures that the critical logic in the service layer is verified through automated tests, while manual tests are used to validate user-facing behaviors and complex scenarios that require human judgment.

## Manual Test Cases

### Login
| Description                                                                 | Method/Action                 | Testing Input/s                                      | Works |
|-----------------------------------------------------------------------------|-------------------------------|------------------------------------------------------|-------|
| Verify successful login with correct credentials                            | User action: Login            | Valid username and valid password                   | ✅ |
| Check error messaging for incorrect credentials                             | User action: Login            | Valid username and invalid password                 | ✅ |
| Validate UI feedback for missing username or password                       | User action: Login            | Missing username or password in the login form      | ✅ |

### Change Password
| Description                                                                 | Method/Action                    | Testing Input/s                                      | Works |
|-----------------------------------------------------------------------------|----------------------------------|------------------------------------------------------|-------|
| Verify flow for forcing password change on first login                      | Automatic flow after login       | User has attribute “changedPassword” set to false    | ✅ |
| Manually submit new password and confirm password                           | User action: submit new password | Matching new passwords in both fields                | ✅ |
| Validate error messages for non-matching new and confirm password fields    | User action: submit new password | Non-matching values in password fields               | ✅ |
| Confirm that “shouldChangePw” cookie is removed after successful change     | Check cookies after action       | User with forced password change scenario            | ✅ |

### Create Learning Kit
| Description                                                   | Method/Action                | Testing Input/s                         | Works |
|---------------------------------------------------------------|------------------------------|-----------------------------------------|-------|
| Manually verify creation of a new learning kit through the UI | User action: create learning kit | Valid name (e.g., “Intro to Biology”) and optional description | ✅ |
| Validate error messages for invalid name (e.g., too short)    | User action: create learning kit | Name with less than minimum length      | ✅ |
| Confirm user is redirected to the newly created learning kit  | Automatic redirect on success | –                                       | ✅ |

### Manage Folders
| Description                                                    | Method/Action                     | Testing Input/s                  | Works |
|----------------------------------------------------------------|-----------------------------------|----------------------------------|-------|
| Create a new folder from the UI                                | User action: create folder        | Folder name (e.g., “Chapter 1”)  | ✅ |
| Attempt to create a folder without a name and check validation | User action: create folder        | Empty or invalid folder name     | ✅ |
| Verify deep folder hierarchy creation                          | User action: create nested folder | Parent folder, child folder      | ✅ |
| Ensure no circular references can be created                   | Manual check of error/exception   | Parent folder assigned to its own child | ✅ |

### Manage Learning Units
| Description                                                                  | Method/Action         | Testing Input/s                                          | Works |
|------------------------------------------------------------------------------|-----------------------|----------------------------------------------------------|-------|
| Add a learning unit to an existing kit                                       | User action: “Add Unit” button in UI | Name of new unit (e.g., “Basics”); existing kit ID             | ✅ |
| Reorder learning blocks in a unit (drag-and-drop)                           | Drag-and-drop UI      | Existing blocks displayed in UI                           | ✅ |
| Confirm updated order is saved                                              | User action: save order button | Reordered block list                                      | ✅ |
| Delete a block within a learning unit and confirm success toast notification | User action: delete block button | Click delete, confirm block is removed from the UI        | ✅ |

### Sidebar & Navigation
| Description                                              | Method/Action                  | Testing Input/s               | Works |
|----------------------------------------------------------|--------------------------------|-------------------------------|-------|
| Verify sidebar toggle expands and collapses correctly    | User action: toggle sidebar    | Click sidebar toggle button   | ✅ |
| Check navigation links (Dashboard, Folders, Statistics)  | User action: click links       | Click each link in sidebar    | ✅ |
| Confirm the correct page loads after clicking each link  | Automatic redirection in UI    | –                             | ✅ |

### Sending Emails
| Description                                                 | Method/Action                     | Testing Input/s                   | Works |
|-------------------------------------------------------------|-----------------------------------|------------------------------------|-------|
| Send invitation email to a user (manual test in dev env)    | User action: trigger email sending | Valid email address                | ✅ |
| Check email content correctness (subject, body, placeholders) | Inspect received email in inbox    | –                                  | ✅ |
| Validate error handling for unreachable email addresses      | Use an invalid domain/test address | Invalid email address (e.g., test@invalid) | ✅ |
