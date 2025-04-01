## Objective

The objective of the test concept is to ensure that the defined tests pass successfully and that the main functions of Lernello are covered by automated tests. Manual tests should mainly be carried out by the developer during development.

## Test types

- Manual tests are used at all points where user interactions take place. This includes both the input of data by the user and the output of texts and other information to the user. In concrete terms, this means that all classes that are responsible for the user interface and interaction with the user should be tested manually.

- Automated tests should be used for the important or specifically selected functions of the tool. The defined functions can be found in this document under "Automated tests".


## Test environment
To ensure that the tool works smoothly and meets the requirements, it is crucial to test it in the VS-Code and Intellij environment.

Procedure to run and test the tool according to the requirements. 
The commands `./gradlew run` for execution and `./gradlew test` for performing the tests can be used for this purpose. These commands ensure consistent and reliable execution and testing of the tool in both development environments.


## Test planning 
The automated tests should be created during the implementation of the functions in accordance with the previous agreements in the team and then tested mutually. Manual tests are carried out during the implementation phase. At the end, the tool is fully tested, both manually and automatically.
Implementation should be completed one week before the submission deadline to allow sufficient time for any error corrections.

## Test report
The tests are divided into **automated** and **manual** tests, covering positive and negative scenarios using equivalence classes. The focus is on classes with relationships to the domain layer, but important infrastructure and other relevant classes are also included.

---

# Automated Test Cases

The automated test cases focus on verifying the core logic and behavior of each class. These tests should be executed automatically and continuously to catch regressions early.

## Test Results

### Class: `ch.nova_omnia.lemello.model.data.FileTest`

| Description | Method | Test Input/Scenario | Works |
|-------------|--------|---------------------|--------|
| Verify file creation with a valid name. | `testFileCreationWithName()` | Name: `Test_File.pdf` | ✅ |
| Ensure UUID is generated and not null. | `testUUIDNotNull()` | File saved with name `Test_File.pdf` | ✅ |
| Validate uniqueness of file names. | `testNameUnique()` | Two files with name `uniqueName.pdf` | ✅ |
| Check name constraints (blank and length). | `testNameConstraints()` | Inputs: `"   "` (blank) and `a` repeated 256 times (too long) | ✅ |
| Verify file is saved to storage path. | `testFileSave()` | File path: `${storage.path}/testFile` | ✅ |

### Class: `ch.nova_omnia.lemello.model.data.FolderTest`

| Description | Method | Test Input/Scenario | Works |
|-------------|--------|---------------------|--------|
| Create a folder with a valid name. | `testFolderCreationWithName()` | Name: `Test Folder` | ✅ |
| Create a child folder with a parent. | `testFolderCreationWithParentFolder()` | Name: `Child Folder`, Parent: `Parent Folder` | ✅ |
| Validate folder name constraints (blank, short, long). | `testFolderNameConstraints()` | Inputs: `""`, `"ab"`, `a` repeated 41 times | ✅ |
| Check validation when updating name to invalid value. | `testValidationOnUpdate()` | Updated name: `ab` | ✅ |
| Ensure UUID is generated for folders. | `testFolderUuidGeneration()` | Name: `Test Folder` | ✅ |
| Associate sub-folders with a parent folder. | `testSubFoldersAssociation()` | Parent: `Parent Folder`, Child: `Child Folder` | ✅ |
| Associate learning kits with a folder. | `testLearningKitsAssociation()` | Learning Kit: `Test Learning Kit`, Folder: `Test Folder` | ✅ |
| Verify orphan removal for sub-folders. | `testOrphanRemoval()` | Parent folder deleted; child folder removed | ✅ |
| Verify orphan removal for learning kits. | `testOrphanRemovalForLearningKits()` | Folder deleted; associated learning kit removed | ✅ |
| Check empty associations for new folders. | `testEmptySubFoldersAndLearningKits()` | New folder: `Test Folder` | ✅ |
| Create a deep folder hierarchy (3 levels). | `testDeepHierarchy()` | Hierarchy: Root → Level 1 → Level 2 | ✅ |
| Create a folder with `null` parent. | `testNullParentFolder()` | Name: `Folder with Null Parent`, Parent: `null` | ✅ |
| Prevent circular folder relationships. | `testCircularRelationship()` | Hierarchy: Root → Level 1 → Level 2 → Root | ✅ |

### Class: `ch.nova_omnia.lemello.model.data.LearningKitTest`

| Description | Method | Test Input/Scenario | Works |
|-------------|--------|---------------------|--------|
| Create a learning kit with name and folder. | `testLearningKitCreationWithNameAndFolder()` | Name: `Test Learning Kit`, Folder: `Test Folder` | ✅ |
| Validate learning kit name constraints (blank, short, long). | `testLearningKitNameConstraints()` | Inputs: `""`, `"ab"`, `a` repeated 41 times | ✅ |
| Check validation when updating name to invalid value. | `testValidationOnUpdate()` | Updated name: `ab` | ✅ |
| Ensure UUID is generated for learning kits. | `testLearningKitUuidGeneration()` | Name: `Test Learning Kit` | ✅ |
| Associate learning units with a learning kit. | `testLearningUnitsAssociation()` | Learning Unit: `Test Learning Unit` | ✅ |
| Verify orphan removal for learning units. | `testOrphanRemovalForLearningUnits()` | Learning kit deleted; associated unit removed | ✅ |

### Class: `ch.nova_omnia.lemello.model.data.LearningUnitTest`

| Description | Method | Test Input/Scenario | Works? |
|-------------|--------|---------------------|--------|
| Create a learning unit with name and learning kit. | `testLearningUnitCreationWithNameAndLearningKit()` | Name: `Test Learning Unit`, Kit: `Test Learning Kit` | ✅ |
| Validate learning unit creation with `null` learning kit. | `testLearningUnitCreationWithNullLearningKit()` | Kit: `null` | ✅ |
| Check learning unit name constraints (blank, short, long). | `testLearningUnitNameConstraints()` | Inputs: `""`, `"ab"`, `a` repeated 41 times | ✅ |
| Check validation when updating name to invalid value. | `testValidationOnUpdate()` | Updated name: `ab` | ✅ |
| Ensure UUID is generated for learning units. | `testLearningUnitUuidGeneration()` | Name: `Test Learning Unit` | ✅ |
| Verify association with learning kit. | `testLearningUnitAssociationWithLearningKit()` | Kit: `Test Learning Kit` | ✅ |

---

# Manual Test Cases

The manual test cases focus on testing the user interaction and verifying more complex scenarios that cannot be easily automated. These tests require human validation, especially for UI-related functionality and end-to-end processes.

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

### Additional Verification Steps
1. Confirm all localized texts (if applicable) are displayed correctly.  
2. Check that any URL or direct link to restricted pages without proper authentication redirects to a login page.  
3. Validate spellings and label correctness on all main UI elements.  

---

## Summary

This testing concept provides a comprehensive approach for validating the functionality of the Lernello system. The **automated test cases** ensure the core logic of the application functions as expected, while the **manual test cases** focus on user interactions and more complex scenarios that require human judgment.

