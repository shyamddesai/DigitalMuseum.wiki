# Meeting Minutes
## Meeting 1: November 3rd, 2022
### Attendance (6/6)
### Minutes
* Created a roadmap of deadlines to complete the deliverable
* Made changes to the domain model
* Created GitHub issues for each class

TODO:
* Write detailed descriptions on how to tackle every GitHub issue including test cases to check, CRUD methods to use, and potential changes required to the domain model
* Setup Dto classes


## Meeting 2: November 5th, 2022
### Attendance (6/6)
### Minutes
* Went over GitHub issue descriptions
* Raised questions on how to write service and controller classes

TODO:
* Write service and controller classes
* Ask the TA questions regarding DTOs and the domain model


## Meeting 3: November 10th, 2022
### Attendance (6/6)
### Minutes
* Reviewed progress on writing service and controller classes
* Raised questions on how to write service and integration tests
* Clarified when to use @RequestParam and @RequestBody inside controller methods
* Discussed appropriate error handling for inputs
* Created MmssException class to act as global exception handler with messages NOT_FOUND and BAD_REQUEST

TODO:
* Rewrite service class methods to return model instances and not DTOs
* Continue writing service and integration tests for each class
* Setup Jacoco test report to keep track of code coverage


## Meeting 4: November 14th, 2022
### Attendance (6/6)
### Minutes
* Made changes to the domain model between Tours and Employees, and modified how notifications and shift schedules are handled
* Reviewed and debugged service and integration tests for each class
* Refactored method names to follow appropriate naming conventions
* Modified controller method parameters to include {@link DtoClassName} whenever required
* Modified mapping for controller methods to be more RESTful

TODO:
* Populate GitHub wiki for Deliverable 2
* Fix bug relating OpenDay in all required classes
* Ensure JavaDoc for all methods covers all required components
* Create pull requests and close issues for final merge into dev branch

- - -

# Update to UML Class Diagram
![ECSE321 Use Case Diagrams-Domain Model drawio](https://user-images.githubusercontent.com/97904673/202815188-dd7f771f-ba37-409a-92a6-e194463e51a8.png)

## Key Change
* The unidirectional association between Tours and Employees was removed, ie. tours no longer require an assigned tour guide. This functionality seemed inefficient given the way we chose to determine the schedules of employees and the timing of tours. With this implementation, visitors book tours on a given date and time, and the manager and employees see a list of those tours that can help them decide how best to manage them. A visitor cannot book a tour for more than 20 people.

    * This necessarily led to a slight modification to FR #7, addressing creating tours. The functionality of the requirement did not change, but the way the system implemented that functionality was slightly modified.

## Implementation Modifications

Several modifications to our desired way of implementing certain features were chosen 

* Sending Notifications - each account type is automatically instantiated with an association to a communication, which serves as the 'inbox' for that account. Notifications that are 'sent' to the account are attached to its communication. An account can view and delete the notifications it receives. 

    * Notifications are sent by certain methods automatically, to notify users of bookings of tickets and tours, and of updates to the status of their exchange requests. The manager can also send notifications to anyone in the system.

* Scheduling Shifts - the system is created with one instance of the schedule class, with no option to delete it or create more schedules. The system is also created with three predetermined Shifts, that are all linked to this schedule: a Morning, Afternoon and Evening Shift. Then, each OpenDay that the manager creates in the system is automatically associated with the one instance of the schedule class. Thus, employees are given shifts that apply to all the days the museum is open. If their shift changes, the change applies immediately to all future OpenDays as well. 

    * This necessarily led to a slight change in FR #8, addressing creating and assigning shifts. The functionality of the requirement did not change, but the way the system implemented that functionality was slightly modified.

* Changing the status of a donation - changed the implementation so that a donation that is declined is deleted, and a donation that is approved creates an artefact in the system before being deleted. 
