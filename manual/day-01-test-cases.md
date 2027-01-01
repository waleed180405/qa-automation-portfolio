# Day 1: Login Flow Test Cases

**App/Flow:** Generic Login Page (Email + Password)

| ID | Scenario | Input / Precondition | Expected Result |
|----|----------|----------------------|-----------------|
| TC-01 | Valid login | Registered email + correct password | User is logged in and redirected to dashboard |
| TC-02 | Wrong password | Registered email + wrong password | Error message shown; user stays on login page |
| TC-03 | Empty email | | |
| TC-04 | Empty password | | |
| TC-05 | Invalid email format | | |
| TC-06 | Password with spaces or wrong case | | |
| TC-07 | Double-clicking the Login button | | |
| TC-08 | Network disconnects mid-login | | |
