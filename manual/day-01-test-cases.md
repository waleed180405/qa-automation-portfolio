| ID | Scenario | Input / Precondition | Expected Result |
|----|----------|----------------------|-----------------|
| TC-01 | Valid login | Registered email + correct password | User is logged in and redirected to dashboard |
| TC-02 | Wrong password | Registered email + wrong password | Error message shown; user stays on login page |
| TC-03 | Empty email | Blank email + valid password | Validation error ("Email is required"); stays on login page |
| TC-04 | Empty password | Registered email + blank password | Validation error ("Password is required"); stays on login page |
| TC-05 | Invalid email format | `userexample.com` (missing `@`/domain) + password | Inline format error shown; no request sent or stays on login page |
| TC-06 | Password with spaces or wrong case | Registered email + password with extra space or wrong casing | Auth error shown; user stays on login page |
| TC-07 | Double-clicking Login | Registered email + valid password; rapid double-click | Button locks/loads after click 1; single session created; goes to dashboard |
| TC-08 | Network drop mid-login | Registered email + valid password; disconnect right after click | Clear network/timeout error shown; no crash; user can retry |
