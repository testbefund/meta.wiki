# Component Overview
![](https://raw.githubusercontent.com/testbefund/meta/master/wiki/testbefund_component_overview.png)

| Name       | Technology     | Description     |
| :-| :- | :- |
| Testbefund Database | PostgreSQL | Persistence |
| Testbefund API | Java + Spring Boot   | Persistence Layer + Business Logic |
| Testbefund Generator   | Angular | Creates test containers |
| Testbefund Input UI | Angular | Allows writing single test results into a test container |
| Patient PWA | Vue | Users are redirected here when scanning their QR Code |

# Process
1. Tests are created in `testbefund-generator`. After logging in with Microsoft (OIDC Provider, see https://github.com/testbefund/testbefund-generator/blob/master/README.md), users can generate up to 64 test containers. The result will be sheets of printable PDF containing 4 QR codes for each
test container - 2 read and 2 write codes. 
 * Even if the resulting PDF is not printed, the generated test containers will be created and will be persistently stored!
 * For now, test containers don't have an expiration date.
 * It is not possible to add tests to the test container at a later stage
2. Once the result for a test is known, `testbefund input-ui` is used to set the result of each indivdual test in the test container
  * After the first save operation of a test, a timer of 20 minutes (configurable) is started. During these 20 minutes, the user will see the 
    test result as `Approval pending`. Only after 20 minutes without an edit have passed, the test result will be available to the user
3. Users can now see their test results
  * Users can see their test result at any given time by scanning the provided QR code with a smartphone
