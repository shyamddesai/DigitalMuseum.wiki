## Code Conventions
Best code practices have been applied throughout the project.

* As shown in the [Javadoc Documentation](https://github.com/McGill-ECSE321-Fall2022/project-group-09/tree/main/mmss/javadoc) (please download it locally), important methods and classes are adequately documented.
* Unused imports and variables were removed.
* Comments are used throughout the source code to clarify code blocks and standardize processes along the team.
* Clear names are used for variables, methods, and tests.
* Methods are kept short.
  
## Static Testing
Static testing was performed throughout the project. Namely, the code was peer-reviewed continuously during development. Shidan Javaheri was responsible for reviewing code, especially service and controller methods. This ensured all the business logic was implemented and cohesion between team members' part was as expected. Furthermore, feature branches were merged to the long-lived branch, 'dev', using Pull Requests. The team member responsible for a feature branch assigned a reviewer to the PR. Similarly to the continuous reviewing process in development, PRs allowed the team to ensure quality and cohesion.

## Dynamic Testing
### Coverage
The code coverage was measured using Jacoco. The targeted line coverage for service and controller methods is 80%. As shown in the figure below, the actual value of line coverage is between 97% for service methods and 100% for controller methods. The reports are automatically generated when the project is built with Gradle.
### Unit Testing
#### Persistence Layer
As part of the first deliverable, the persistence layer was unit-tested with JUnit to ensure that created objects could be persisted in the database using the repositories.
#### Service Layer
The service methods for each class were white-box unit-tested using Mockito. All interactions with the persistence layer were mocked to verify the validity of the business logic. To achieve as close to 100% line coverage as possible, service methods were tested for success and for each case where an exception was thrown.
### Integration Testing
The controller methods were tested using black-box testing, using Spring's ```TestRestTemplate```. Integration tests verify the complete behaviour of the system, i.e. the persistence layer and business logic working together. Controller methods return response entities containing either a message or a DTO instance and an HTTP status. Generic and need-specific DTOs were created. Integration tests only test for the success of the controller methods. A global exception handler manages custom exceptions of type ```MmssException``` thrown by the service methods.
## Jacoco Test Report
<img width="489" alt="image" src="https://user-images.githubusercontent.com/97904673/202887681-d5d6b289-dbc3-4b55-b03b-faeab9bef245.png"> <br>
<img width="425" alt="image" src="https://user-images.githubusercontent.com/97904673/202887687-d38030a7-6a96-4650-8d23-aeb9459bfd3d.png">

