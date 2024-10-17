# UML Class Diagram
![Domain Model](https://user-images.githubusercontent.com/97904673/198780253-2cb13807-5139-4393-aed6-8615b6b69c29.jpg)

## Key Design Decisions
* The OpenDay class centralizes dates when the Museum is open to facilitate the dates of schedules, bookings and loans (due dates) are days that the manager has decided the museum will be open
* Added Communication and Notification classes to facilitate sending messages to accounts as an inbox-type system. This allows the system to notify Museum staff of pending actions that need to be taken and Visitors of approvals to exchange requests, as well as the Museum staff to send notifications.
* The Exchange generalization encapsulates similarities between donations and loans. Both of these requests need to be approved and thus have a status, as well as a submitted date and Id.
* An artefact that is not associated with a room is necessarily loaned.
* A tour is given by an employee during his shift either in the morning, afternoon, or evening. The number of tours the museum can offer is thus limited by the number of employees working during a particular shift.