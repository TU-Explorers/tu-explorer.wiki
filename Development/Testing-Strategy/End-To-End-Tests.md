## Description
This file contains all documented end-to-end tests.

### IDs
The IDs are structured as follows:
* `[A-Z]-\d+` 
  * The uppercase letter identifies the major component/functionality that is tested. Used in order to keep a better overview. 

| Letter | Component/Functionality     |
|--------|-----------------------------|
| M      | Map and interaction with it |

# Tests
| ID | Title | Objective | Precond. | Test Steps | Expected Results | Pass/Fail Criteria | Actual Results | Test Data | Attachments/Screenshots | Test Status | Comments |
|----|-------|-----------|---------------|------------|------------------|--------------------|----------------|-----------|-------------------------|-------------|----------|
| M-01 | Move around the map | Verify a user can interact with the map: move/zoom | --- | \- Open the map landing page `http://localhost/` | \- The map moves/changes according to the gestures of the user | \- The test passes if the user is able to move/zoom the map.<br>- The test fails if the user is unable to move/zoom the map. | User is able to move around the map |  --- | \--- | ✅ | \--- |
| M-02 | Place a pin on the map | Verify a user can place a pin on the map | --- | \- Open the map landing page `http://localhost/` | \- A pin is place on the position the user clicked | \- The test passes if the user is able to place a pin in the position he clicked<br>- The test fails if the user is unable to place a pin on the desired position. | User is able to place a pin on the map |  --- | \--- | ✅ | \--- |