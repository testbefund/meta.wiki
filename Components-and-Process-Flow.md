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