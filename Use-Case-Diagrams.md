# Actor Description
**Visitor:** A client, customer or visitor who has created an account with the museum and logged into the system to perform specific actions. (Book tickets and tours, donate and loan artefacts, etc.) 

**Employee:** Person who has been hired by the manager to work for the Museum.

**Manager:** The owner and president of the museum, with full control over the MMSS and its functions.

- - - -

# Login to System (FR2)
As a user, I would like to be able to login into the system using my username and password so that I can access the functions of the system.

## Use Case Diagram
![Login to System](https://user-images.githubusercontent.com/21160813/198730399-d1ab8383-6fb5-4fa0-b475-30656f66260f.png)

## Use Case Description
**Enter Username:** Visitors, employees, and the manager can enter their usernames to log in.

**Enter Password:** Visitors, employees, and the manager can enter their passwords to log in.

**View Visitor Info:** The manager can view only the first name and last name of the visitors.

**View Employee Info:** The manager can view the first name, last name, username, and phone number of the employees.
- - - -

# Create an Artefact (FR3)
As the manager, I would like my employees and me to be able to create artefacts so that they can be added to the Museum.

## Use Case Diagram
![Create an Artefact](https://user-images.githubusercontent.com/21160813/198730415-4c273d8c-297e-444b-bd51-071f25746d3a.png)

## Use Case Description
**Enter Artefact Name:** The manager and the employees can enter an artefact's name.

**Enter Artefact Description:** The manager and the employees can enter an artefact's description.

**Put as Available/Unavailable for Loan:** The manager and the employees can decide if an artefact is available for loan or not.

**Specify fees:** The manager and the employees can specify loan and insurance fees for an artefact.

**Pick Item Room:** The manager and the employees can specify a room for an artefact to be placed in.
- - - -

# Book Tickets (FR6)
As a visitor, I would like to be able to buy tickets so that I can visit the Museum.

## Use Case Diagram
![Book Tickets](https://user-images.githubusercontent.com/21160813/198747794-2a806405-6cb7-4497-aeb2-61b14499914e.png)

## Use Case Description
**Choose an open day:** The visitor can choose a day when the Museum is open.

**Choose a number of tickets to buy:** The visitor can choose a day when the Museum is open.

**Pay for tickets:** The visitor pays for the chosen tickets. Each ticket costs $20. 

**View tickets bought for an open day:** After the transaction is completed, the visitor can view the tickets on the website. Also, the employees and the manager can view the number of tickets bought for a particular day.
- - - -

# Book Tours (FR7)
As a visitor, I would like to be able to book a tour so that I can visit the Museum with a group.

## Use Case Diagram
![Book Tours](https://user-images.githubusercontent.com/21160813/198704821-598383ce-5785-4d06-a641-a08c18cc9c97.png)

## Use Case Description
**Choose to Book Tour:** A visitor can choose to book a tour of the museum through the MMSS.

**Choose Date for Tour:** The visitor can choose a date from the current week when the museum is open for the tour.

**Choose Time Slot for Tour:** The visitor can choose an available time slot either in the morning, afternoon, or evening for the tour.

**Enter Number of People for Tour:** The visitor can enter the number of people to book the tour for, with a maximum of 20 people.

**Pay for Tour:** The visitor can make the total payment for the tour costing $25 per person.

**Manage Tour:** A manager of the MMSS has the ability to add, merge, split, and cancel existing tour group bookings, as well as modify employee assignments to a tour.

**View All Tour Groups:** An employee or a manager can view all the tour group bookings.

- - - -

# Request to Donate an Artefact (FR10)
As a visitor, I would like to be able to request to donate an artefact so that it can be added to the Museum.

## Use Case Diagram
![Request to Donate an Artefact](https://user-images.githubusercontent.com/21160813/198704840-2731befe-cef0-4045-a5b0-fe4d6eed2eae.png)

## Use Case Description
**Request to Donate an Artefact:** A visitor can request an artefact donation by entering its name and description.

**View All Requested Donations:** An employee or manager can view all the donation requests as well as their status in the system.

**Approve Donation Request:** An employee or a manager can approve a donation request after consulting its information.

**Place Artefact Donation in Storage:** An employee or a manager can place an approved artefact donation into storage.

**Decline Donation Request:** An employee or a manager can decline a donation request after consulting its information.

- - - -

# Request to Loan an Artefact (FR9)
As a visitor, I would like to request to loan an available artefact from the Museum so that I can take it home for 7 days.

## Use Case Diagram
![Request to Loan an Artefact](https://user-images.githubusercontent.com/21160813/198747979-500c115c-b360-4f9b-b0b9-dd98b989648c.png)

## Use Case Description
**View Artefact:** A visitor can view the name and description of an artefact, as well as whether it is available to be loaned.

**Select Artefact:** A visitor can select an artefact to see any actions they can take with it. If the Artefact is available for loan, its loan and insurance fees will be displayed.

**Request to Loan an Available Artefact:** A Visitor can submit a request to the MMSS to take an available Artefact on loan. The request is pending approval from an employee or manager.

**Approve/Decline a Loan Request:** An employee or the Manager can approve a visitor's request to take an artefact out on loan.

**Pay for Loan:** A visitor can pay for a loan that has been approved.