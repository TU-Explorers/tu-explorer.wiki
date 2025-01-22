## Description
This file contains all documented end-to-end tests.

### IDs
The IDs are structured as follows:
* `[A-Z]\d+` 
  * The uppercase letter identifies the major component/functionality that is tested. Used in order to keep a better overview. 

| Letter | Component/Functionality     |
|--------|-----------------------------|
| M      | Map and interaction with it |

# Tests
| ID | Title | Objective | Preconditions | Test Steps | Expected Results | Pass/Fail Criteria | Actual Results | Test Data | Attachments/Screenshots | Test Status | Comments |
|----|-------|-----------|---------------|------------|------------------|--------------------|----------------|-----------|-------------------------|-------------|----------|
| M01 | Move around the map | Verify a user can interact with the map: move/zoom | --- | \- Open the map landing page `http://localhost/` | \- The map moves/changes according to the gestures of the user | \- The test passes if the user is able to move/zoom the map.<br>- The test fails if the user is unable to move/zoom the map. | User is able to move around the map |  --- | \--- | ✅ | \--- |