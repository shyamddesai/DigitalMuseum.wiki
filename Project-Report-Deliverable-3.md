# Meeting Minutes

## Meeting 1: November 24th, 2022
### Attendance (6/6)
### Minutes
* Setup Vue project and update frontend in dev branch
* Created a roadmap of deadlines to complete the deliverable
* Created first draft for UI layout of webpages
* Assigned webpages

TODO:
* Fix API documentation to reflect exact parameters needed to create or call methods
* Create and assign GitHub issues for each webpage and write detailed descriptions on how to tackle them as a plan
* Review tutorial notes and attend next tutorial


## Meeting 2: November 25th, 2022
### Attendance (6/6)
### Minutes
* Decided to prioritize functionality over aesthetics
* Planned to create a distinct top component layer reusable on every page with redirect links
* Created global ErrorHandler to send error messages
* Finalized system architecture

TODO:
* Start working on assigned webpages
* Ask the TA questions regarding backend services


## Meeting 3: December 2th, 2022
### Attendance (6/6)
### Minutes
* Discussed how to access login data of user currently logged in using sessionStorage
* All team members close to complete basic functionality, answered questions to fix technical problems
* Finalize 'management' table component for everyone to use
* Review changes to backend methods and DTOs for frontend functionality

TODO:
* Setup top navigation bar component and add link to other webpages
* Finish all webpages and create pull requests


## Meeting 4: December 4th, 2022
### Attendance (6/6)
### Minutes
* Modified controllers for testing webpage functionalities using Postman
* Decided on the visual design of the website
* Created pull requests and closed issues for final merge into dev branch
* Pieced together all the webpages and made modifications for design consistency and working urls
* Created a plan for the presentation: presenters, slide content, webpages to demo

TODO:
* Populate GitHub wiki for Deliverable 3
* Conduct final verification with detailed rubric
* Prepare for the presentation


## Meeting 5: December 5th, 2022
### Attendance (6/6)
### Minutes
* Reviewed final website design and made minor tweaks to fix bugs
* Created presentation slides and performed a mock presentation

- - -

# Key Design Decisions
## Top Navigation Bar
* A top navigation bar component NavBar.vue was globally imported on top of each website's router view within App.vue to ensure a consistent presence of the navigation bar across all pages
* The challenge that came alongside this addition was the necessity to adapt the navigation bar to the current user account type (including a non-existent one)
* This led to the key decision of refreshing the component on every login and logout page operations, which are the only ways an account type can be changed
## Shift
* The page was made with the premise of only being accessible to the manager
* The page was made to list all employees and their assigned shifts successfully
* The page was made to select the desired employees through a scrollable list to be assigned a shift time through a button
## Notification
* The page was made with the premise of being accessible to any account type
* The page was made to list all notifications and their contents (date and message) successfully
* The notifications were sorted in a decreasing order using their unique notification ID, which is always greater for newer notifications
* The page was made to select the desired notifications through a scrollable list to be deleted through a button
## Booking
* The create ticket and tour bookings page was with premise of being accessible only to the visitor
* The manage bookings page was with premise of being accessible to the employee and manager
* The manage bookings page was made to view bookings and allow staff to select the desired ticket or tour bookings through a scrollable list to be deleted using a button
* Used a form bootstrap component to encapsulate all the user selected data to pass to the backend
## Styling
* The logo was made with a color palette and a style that invoke the idea of antiquity
* The styling of the navigation bars was made to be global across all pages using a CSS class to ensure styling consistency
* The styling of certain bootstrap elements was overwritten using the !important keyword to personalize and improve on the website's design
## Room
* Display the rooms and their artefact count in three different tables to simplify the code and make it more appealing.
## Artefact
* List the artefacts as card that when pressed, give a complete overview.
* Button to move, create, update are displayed depending on the type of user.
## Donations
* Large table where the manager and employees can see all the pending donations easily and can select multiple at once to accept/decline
* Form at the bottom of the page if the manager/employee wants to make the accepted donation available for loan right away.
## OpenDay
* Used a calendar component to allow for ease of selection of dates
* Table under the calendar shows the OpenDays in chronological order and can be easily deleted. 
# Additional Features
## The Notification System
* Send notifications upon modification in the system (buying tickets and tours, update in pending requests for loan and donation, etc.)
* The manager can send individual notifications.
## Dynamic top navigation bar
* Includes a welcome message on the top right with the correctly capitalized name of the current user (or stranger if no account is logged in) using string operations on the email obtained from the user's DTO
* Includes unique buttons that appear depending on the account type, making a single component fit all pages of the program
## Selection features aimed at productivity
* Operating on multiple elements at once using the multi-selection of loans, shifts, notifications, etc.
* Operating on all elements using the select-all of loans, shifts, notifications, etc.
* Immediately removing all selections using the clear selection of loans, shifts, notifications, etc.
## Dynamic artefacts page
* Showcase the artefact as a dynamic list depending on the user's input.
# Backend Modifications
## Shift
* Modification to MmssApplication.java to try the creation of shifts and catch any occurring errors
* Modification to the createShifts() service method and its test to take into account the size of the shift arraylist instead of its null status
## Schedule
* Modification to MmssApplication.java to try to get a schedule and catch any occurring errors by creating one to ensure a schedule entity always exists.
* Modification to MmssApplication.java to create the rooms of the museum.
## Room
* Add a roomName field in the Room class to simplify displaying the room names on the website.
## Artefact
* Add an imageUrl field in the artefact class to assign a picture to each artefact in the system.
## OpenDay
* Added a getAll and Delete controller method to allow the manager to see all the OpenDays and delete them.
* Changed request parameter of certain controller methods to take in a String instead of a Date because of a data type issue 
## Visitor and Employee
* Enforced uniqueness check on usernames of different account types