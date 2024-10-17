# Meeting Minutes & Key Design Decisions
## Meeting 1: October 10th, 2022
### Attendance (6/6)
### Minutes
* Combined notes on projection description shared in class and divided them into six sections

TODO:
* Analyze elicited requirements from notes taken during class
* Write requirements for each assigned section
* Draft the domain model



## Meeting 2: October 11th, 2022
### Attendees (6/6)
### Minutes
* Went over written requirements in each of the 6 sections
* Addressed comments and concerns related to the requirements

TODO:
* Work on the domain model and select the most important requirements
* Ask TA questions regarding requirements and the domain model



## Meeting 3: October 12th, 2022
### Attendees (6/6)
### Minutes
* Decided on final requirements list
* Went over first draft of class diagram
* Raised questions related to the requirements and the class diagram

TODO:
* Ask TA questions regarding requirements and the domain model



## Meeting 4: October 15th, 2022
### Attendees (5/6)
### Minutes
Class Diagram Key Decisions: 
* Abstract class Booking to generalize Tour and Ticket
* Abstract class Exchange to generalize Donations and Loans
* Overhaul of relationship types & multiplicities - make all of them Many to One
* Changed direction of all unidirectional relationships
* Reconsideration over the use of the 'Workday' class

TO-DO:
* Everyone rewrites their requirements into system requirements
* Look at the domain model to see what requirements impact it, and whether it can shape system requirements
* Create use-case diagrams and scenarios
* Ask TA questions


## Meeting 5: October 18th, 2022
### Attendees (6/6)
### Minutes
* Discussed requirements, agreed on the system implementation details
* Discussed domain model: fixed shifts, removed working day class, moved Id to super classes
* Only directed associations between classes (* --> 1), no many to many
* Chose 6 most important requirements and assigned the use cases for them. 

TO-DO: 
 * Everyone complete their use cases and alternate scenarios for assigned requirement



## Meeting 6: October 23rd, 2022
### Attendees (5/6)
### Minutes
* Finalized top 10 functional requirements
* Reviewed use case diagrams
* Reviewed main success scenarios and alternate scenarios: decided to remove external systems from these

TODO:
* Refine requirements, use-case diagrams and specifications



## Meeting 7: October 25th, 2022
### Attendees (6/6)
### Minutes
* Finalised top 5 non-functional requirements
* Reviewed all use-case diagrams
* Reviewed formatting of scenarios
* Added OpenDay class to centralize date management
* Added inbox-type system to domain model

TODO:
* Review and finalize domain model
* Generate Java code
* Add JPA annotations
* Setup the project and database
* Write tests
* Populate Github wiki pages and update README
* Ensure consistent formatting for use-case diagrams


## Meeting 8: October 26th, 2022
### Attendees (6/6)
### Minutes
* Review domain model one last time
* Generate Java code
* JPA annotations
* Setting up the project for all members
* Populate Github wiki pages and update README

TODO:
* Improve JPA annotations
* Write tests
* Complete Github wiki pages
* Ensure consistent formatting for use-case diagrams and scenarios

## Meeting 9: October 27th, 2022
### Attendees (6/6)
### Minutes
* JPA annotations: 
* Added @Column(nullable = false) to necessary fields
* @ManyToOne for (* --> 0..1) associations
* Writing tests
* Create GitHub issues

TODO:
* Standardize test format
* Finish Github wiki pages
* Review use-case diagrams and scenarios one last time

## Meeting 10: October 28th, 2022
### Attendees (6/6)
### Minutes
* GitHub Issues: assignee, milestones, identify with numbers
* Review tests
* Change use-case diagrams
* Improve use-case scenarios (main success and alternate)

- - - -

# Testing Documentation
## Testing the Persistence Layer
The persistence of every class in the model that is instantiable is tested through a ClassNameRepositoryTest.java class, in the src/test/java folder and the ca.mcgill.ecse.mmss.dao package. Each of the these classes and their test methods have java documentation explaining what they do and how they work. Refer to the code for more details, including comments in relevant code blocks. 
