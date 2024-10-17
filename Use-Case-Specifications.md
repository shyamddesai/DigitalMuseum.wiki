# Login to System (FR2)

As a user, I would like to be able to login into the system using my username and password.

## Main Success Scenario
1. The user enters his username.
2. The user enters his password.
3. The user is logged into his account and can proceed to do things in their account like book tours, request loans, etc.

## Alternate Scenarios
1a. The user entered a username which is not a valid email address.
 - 1a.1 An error message is displayed to the user, “The username must be a valid email address. Please enter another username.” 

 - 1a.2. The user is prompted to enter another username. 

2a. The user entered an incorrect password. 
 - 2a.1 An error message is displayed to the user, “The password associated with the username is not valid. Please enter another password.” 

 - 2a.2. The user is prompted to enter another password.

2b. The user has entered an incorrect password 4 times in a row.
 - 2b.1 An error message is displayed to the user, “The account associated with this username has been blocked. Please contact the Museum.” 

3a. The user is not logged into their account.
 - 3a.1 The user must contact the Museum directly to set up new account credentials.

- - - -

# Create an Artefact (FR3)

As the manager, I would like my employees and me to be able to create artefacts so that they can be added to the Museum.

## Main Success Scenario
1. The manager or an employee navigates to the create artefact menu.
2. The manager or an employee decides to create a new artefact for the museum.
3. The manager or an employee specifies the name, description, loan availability, fees and room location of the new artefact.
4. The MMSS verifies the validity of the fields.
5. The MMSS adds the new artefact to the museum.

## Alternate Scenarios
4a. The MMSS determines that the artefact name is longer than 50 characters.

 - 4a.1. An error message is displayed to the staff member, “The artefact name shall be 50 characters or less. Please remove characters."

 - 4a.2. The manager or an employee is prompted to modify the name.

4b. The MMSS determines that the artefact description is longer than 300 characters.

 - 4b.1. An error message is displayed to the staff member, “The artefact description shall be 300 characters or less. Please remove characters."

 - 4b.2. The manager or an employee is prompted to modify the description.

4c. An artefact with the same name already exists in the system.

 - 4c.1. An error message is displayed to the staff member, “The artefact name already exists in the system. Please enter another name."

 - 4b.2. The manager or an employee is prompted to enter another name.

4d. An artefact available for loan has no loan fee and no insurance fee.

 - 4d.1. An error message is displayed to the staff member, “An artefact available for loan must have loan and insurance fees. Please provide the fees."

 - 4d.2. The manager or an employee is prompted to provide fees.

- - - -

# Book Tickets (FR6)

As a visitor, I would like to be able to buy tickets so that I can visit the Museum.

## Main Success Scenario
1. The visitor chooses a day when the Museum is open.
2. The visitor chooses a number of tickets to buy for that particular day.
3. The visitor pays for the tickets.
4. The visitor is able to see the bought tickets on its main website page.

## Alternate Scenarios
1a. The visitor chooses a date when the Museum is closed.

 - 1a.1 An error message is displayed to the visitor, “The Museum is closed for the chosen date. Please make another selection.”

 - 1a.2 The visitor is prompted to choose another date.

1b. The visitor chooses a day in the following week.

 - 1b.1 An error message is displayed to the visitor, “Bookings are not yet open for this date. Please try again later, or choose another date.”

 - 1b.2 The visitor is prompted to choose another date.

2a. The visitor chooses 0 tickets to buy for the particular day.

 - 2a.1 An error message is displayed to the visitor, “At least one ticket must be chosen. Please make another selection.”

 - 2a.2 The visitor is prompted to choose a valid number of tickets.

3a. The payment is not processed.

 - 3a.1 An error message is displayed to the visitor, “The payment was not processed. Please try again.”

 - 3a.2 The visitor is prompted to re-enter his payment information.

4a. The visitor is not able to see the bought tickets on its main website page.

 - 4a.1 The visitor contacts the Museum directly.

- - - -

# Book Tours (FR7)

As a visitor, I would like to be able to book a tour so that I can visit the Museum with a group.

## Main Success Scenario
1. The visitor chooses to book a tour.
2. The visitor chooses a date for the tour. 
3. The visitor chooses a time slot given 3 options: morning, afternoon, and evening.
4. The visitor enters the number of people for the tour.
5. The MMSS finds no other tours at this date and time which have space to accommodate the given number of people.
6. The MMSS Verifies that there is an employee available at this time to guide a new tour. 
7. The visitor pays for the tour.
8. The MMSS creates a new tour and assigns an employee to be its guide. 

## Alternate Scenarios
2a. The visitor chooses a date when the Museum is closed.

 - 2a.1 An error message is displayed to the visitor, “The Museum is closed for the chosen date. Please make another selection.” 

 - 2a.2. The visitor is prompted to choose another date.

2b. The visitor chooses a day in the following week. 

 - 2b.1. An error message is displayed to the visitor, “Bookings are not yet open for this  date. Please try again later, or choose another date.” 

 - 2b.2. The visitor is prompted to choose another date.

3a. The visitor chooses a time slot that is not available.

 - 3a.1. An error message is displayed to the visitor, “All tours are full during the chosen time slot. Please make another selection.” 

 - 3a.2. The visitor is prompted to choose another time slot.

4a. The visitor enters more than 20 people for the tour.

 - 4a.1. An error message is displayed to the visitor, “A tour has a maximum capacity of 20 people. Please make a new selection, and book an additional tour if necessary.” 

 - 4a.2 The visitor is prompted to re-enter the number of people for the tour.

5a. The MMSS finds a tour which has space to accommodate the given number of people. 

 - 5a.1. The group of people is added to the existing tour

6a. There are no other employees available at this time to guide the tour

 - 6a.1. The MMSS displays the error message, "There are no more tours available at this time. Please select another date and time"

 - 6a.2. The Visitor is prompted to select another date and time for the tour. The use case continues from step 5. 


- - - -

# Request to Donate an Artefact (FR10)

As a visitor, I would like to be able to request to donate an artefact so that it can be added to the Museum.

## Main Success Scenario
1. The Visitor initiates the donation process by requesting to donate an artefact on the website.
2. The MMSS displays a donation form to the Visitor.
3. The Visitor enters the name of the artefact to be donated.
4. The Visitor enters the description of the artefact to be donated.
5. The MMSS verifies the validity of the input fields.
6. The MMSS adds the donation request to the pending donation list.
7. The Manager or an Employee approves of the donation request and places the artefact into the storage room.
8. The Manager or an Employee sets the insurance and loan fee of the artefact.

## Alternate Scenarios
2a. The Visitor no longer wishes to donate the artefact and closes the donation form.

3a. The MMSS determines that the entered name length is invalid.

 - 3a.1. The MMSS displays an error message, "The artefact’s name cannot be empty or longer than 50 characters. Please enter a valid name."

 - 3a.2. The Visitor enters an artefact name of 50 characters or less.

3b. The MMSS determines that the entered artefact name corresponds to a preexisting artefact in the database.

 - 3b.1. The MMSS displays an error message, "The artefact with the entered name already exists in the Museum. Please enter a different name."

 - 3b.2. The Visitor enters a different artefact name.

4a. The MMSS determines that the entered description length is invalid.

 - 4a.1. The MMSS displays an error message, "The artefact’s description cannot be empty or longer than 300 characters. Please enter a different description."

 - 4b.2. The Visitor enters a new artefact description

7a. The Manager or an Employee decline the donation request.

 - 7a.1. The use case terminates and the artefact is not added to the museum.

7b. The Manager or Employees leave the donation request pending for more than 3 days after its submission.

 - 7b.1 All the employees and the manager receive a notification that there are pending donation requests that have not been approved or declined.

- - - -

# Request to Loan an Artefact (FR9)

As a visitor, I would like to request to loan an available artefact from the Museum so that I can take it home for 7 days.

## Main Success Scenario
1. The Visitor selects an available artefact that they would like to request to take on loan.
2. The insurance fee and loan fee associated with the artefact are displayed to the Visitor.
3. The Visitor requests to loan the artefact from the Museum.
4. The MMSS verifies that the visitor has not reached their limit of 5 loaned artefacts at a time, and does not have any outstanding loaned artefacts, before proceeding.
5. The MMSS adds the loan request to the list of loan requests pending approval, that is visible to all employees and the manager.
6. The Manager or an Employee approves the loan request. The return date of the loaned artefact is set to 7 open days after approval is received.
7. The Visitor is sent a notification confirming the receival of approval to loan the artefact.
8. The MMSS removes the artefact from the room it was in, but keeps the artefact in the system.
9. The visitor takes the artefact on loan.
10. The visitor returns the artefact before the return date.
11. The Artefact is placed in the storage room in the Museum.

## Alternate Scenarios
1a. The selected artefact is not available to take on loan

 - 1a.1. The use case terminates

3a. The Visitor decides not to request to loan the artefact from the Museum.

 - 3a.1. The visitor can go back to browse through available artefacts, and the use case terminates.

4a. The MMSS finds that the Visitor already has 5 artefacts on loan.

 - 4a.1. An error message is displayed to the Visitor, "A maximum of 5 artefacts can be loaned at a time. Please return your artefacts before requesting other loans."

4b.  The MMSS finds that the Visitor has an outstanding artefact still on loan.

 - 4b.1. An error message is displayed to the Visitor, "An outstanding loan needs to be returned before requesting other loans. An outstanding fee of 5% of the cost of the loan will be charged everyday until the artefact is returned."

6a. The loan request remains on the list of pending requests for more than 3 days after it was submitted.

 - 6a.1. All the employees and the manager receive a notification that there are pending loan requests that have not been approved or declined.

6.b The Manager or an Employee denies the loan request.

 - 6b.1. The visitor is sent a notification that their loan request has been denied, and the use case terminates.

10a. The Visitor keeps the loaned artefact beyond the return date.

 - 10a.1. The Visitor is sent a notification on the day after the return date, indicating that they have an outstanding loan, and that they will be charged 5% of the cost of the loan for every day it continues to be outstanding.

 - 10a.2. The Visitor returns the loaned artefact late.

 - 10a.3. The final late fee is charged to the visitor’s account and the use case continues from step 11.