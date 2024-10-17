# API Documentation
Our project has extensive java documentation that be found in the mmss/javadoc folder, that also describes the way each controller method is RESTfully exposed. The endpoint of every method is described here, with details available under each dropdown. 

# Added for Deliverable 3

## Login

<details> 
<summary> <b> GET: </b> /login </summary>

#### Description
Login a visitor

#### Parameters
```String username```  a request parameter, the username of the visitor <br>
```String password```  a request parameter, the password of the visitor

#### Return Values
A VisitorDto
```json
{ 
"balance" : "double",
"userName": "String",
"personId": "int",
"communicationId": "int"
} 

```
</details>

<details> 
<summary> <b> GET: </b> /login/employee </summary>

#### Description
Login an employee

#### Parameters
```String username```  a request parameter, the username of the employee <br>
```String password```  a request parameter, the password of the employee

#### Return Values
An EmployeeDto
```json
{ 
"phoneNumber" : "String",
"userName": "String",
"personId": "int",
"communicationId": "int"
} 

```
</details>

<details> 
<summary> <b> GET: </b> /login/manager </summary>

#### Description
Allows the manager to login

#### Parameters
```String username```  a request parameter, the username of the manager <br>
```String password```  a request parameter, the password of the manager

#### Return Values
A ManagerDto
```json
{ 
"username" : "string",
"personId": "int", 
"communicationId": "int"
} 

```
</details>

# Deliverable 2

## Loan

<details> 
<summary> <b> GET: </b> /loan/{id} </summary>

#### Description
Gets a loan given its id

#### Parameters
```int id```  a path variable, the id of the Loan

#### Return Values
A LoanDto
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```
</details>


<details> 
<summary> <b> GET: </b> /loan </summary>

#### Description
Gets all the loans in the system

#### Parameters
```none```

#### Return Values
An ArrayList of LoanDtos:
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```


</details>

<details> 
<summary> <b> GET: </b> /loan/submittedDate </summary>

#### Description
Gets all the loans in the system submitted on a given date

#### Parameters
```Date submittedDate```  a request parameter in the format yyyy-MM-dd

#### Return Values
An ArrayList of LoanDtos:
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```

</details>



<details> 
<summary> <b> GET: </b> /loan/dueDate </summary>

#### Description
Gets all the loans in the system due on a given date

#### Parameters
```Date dueDate```  a request parameter in the format yyyy-MM-dd

#### Return Values
An ArrayList of LoanDtos:
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```

</details>

<details> 
<summary> <b> GET: </b> /loan/visitor </summary>

#### Description
Gets all the loans in the system with a given status

#### Parameters
```String username``` a request parameter, the username of the visitor

#### Return Values
An ArrayList of LoanDtos:
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```

</details>

</details>

<details> 
<summary> <b> GET: </b> /loan/status </summary>

#### Description
Gets all the loans in the system with a given status

#### Parameters
```ExchangeStatus status``` a request parameter, the desired status

#### Return Values
An ArrayList of LoanDtos:
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```

</details>

<details> 
<summary> <b> POST: </b> /loan </summary>

#### Description
Creates a loan for a given visitor and artefact, given that artefact is available to be loaned and the visitor is allowed to loan it

#### Parameters
```LoanDto request``` the request body containing the visitor username and artefact Id needed to create the loan:
```json
{ 
"visitorId" : "string", 
"artefactId" : "int"
} 
```

#### Return Values
The created Loan as a LoanDto: 
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```

</details>

<details> 
<summary> <b> PUT: </b> /loan </summary>

#### Description
Updates the status of a Loan

#### Parameters
```LoanDto request``` the request body containing the id of the Loan to update, and the status desired to update to: 
```json
{ 
"exchangeId" : "int",
"exchangeStatus" : "ExchangeStatus"
} 
```
#### Return Values
the updated Loan as a LoanDto: 
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```

</details>

<details> 
<summary> <b> DELETE: </b> /loan/{id} </summary>

#### Description
Deletes a loan of a given Id

#### Parameters
```int id``` a path variable, the id of the loan to be deleted

#### Return Values
```ResponseEntity<String> result```  containing a message confirming the loan was successfully deleted

</details>





## Manager

<details> 
<summary> <b> GET: </b> /manager </summary>

#### Description
Gets the manager from the system

#### Parameters
```none```

#### Return Values
a ManagerDto:
```json
{ 
"username" : "string",
"personId": "int", 
"communicationId": "int"
} 
```

</details>


<details> 
<summary> <b> PUT: </b> /manager </summary>

#### Description
Updates the managers password

#### Parameters
```String oldPassword```  a request parameter, the managers old password <br>
```String newPassword```  a request parameter, the managers new password    

#### Return Values
The updated manager as a ManagerDto:
```json
{ 
"username" : "string",
"personId": "int", 
"communicationId": "int"
} 
```

</details>




## Ticket
<details> 
<summary> <b> GET: </b> /ticket/{id} </summary>

#### Description
Get a ticket given its Id

#### Parameters
```int id```  a path variable, the id of the Ticket

#### Return Values
A TicketDto
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /ticket </summary>

#### Description
Get all tickets in the system

#### Parameters
```none```

#### Return Values
An ArrayList of TicketDtos:
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /ticket/date </summary>

#### Description
Get all the tickets in the system given a date

#### Parameters
```LocalDate date```  a request parameter in the format yyyy-MM-dd

#### Return Values
An ArrayList of TicketDtos
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /ticket/visitor </summary>

#### Description
Get all the tickets in the system given an username

#### Parameters
```String username```  a request parameter, the username of the visitor

#### Return Values
An ArrayList of TicketDtos
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> POST: </b> /ticket </summary>

#### Description
Create a ticket for a given visitor 

#### Parameters
```TicketDto request``` the request body containing the visitor username and date needed to create the ticket:
```json
{ 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```

#### Return Values
The created Ticket as a TicketDto:
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> PUT: </b> /ticket </summary>

#### Description
Updates the date of a ticket

#### Parameters
```TicketDto request``` the request body containing the ticket Id and the date needed to update the ticket:
```json
{ 
"ticketId" : "int", 
"date" : "Date" 
} 
```

#### Return Values
The updated Ticket as a TicketDto:
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> DELETE: </b> /ticket/{id} </summary>

#### Description
Delete a ticket given its Id

#### Parameters
```int id``` a path variable, the id of the ticket to be deleted

#### Return Values
```ResponseEntity<String> result``` containing a message confirming the ticket was successfully deleted
</details>




## Tour
<details> 
<summary> <b> GET: </b> /tour/{id} </summary>

#### Description
Get a tour given its Id

#### Parameters
```int id```  a path variable, the id of the Tour

#### Return Values
A TourDto
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double",
"numberOfParticipants": "int", 
"shiftTime": "ShiftTime", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /tour </summary>

#### Description
Get all tours in the system

#### Parameters
```none```

#### Return Values
An ArrayList of TourDtos:
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double",
"numberOfParticipants": "int", 
"shiftTime": "ShiftTime", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /tour/date </summary>

#### Description
Get all the tours in the system given a date

#### Parameters
```LocalDate date```  a request parameter in the format yyyy-MM-dd

#### Return Values
An ArrayList of TourDtos
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double",
"numberOfParticipants": "int", 
"shiftTime": "ShiftTime", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /tour/visitor </summary>

#### Description
Get all the tours in the system given an username

#### Parameters
```String username```  a request parameter, the username of the visitor

#### Return Values
An ArrayList of TourDtos
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double",
"numberOfParticipants": "int", 
"shiftTime": "ShiftTime", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /tour/participants</summary>

#### Description
Get all the tours in the system given a number of participants less than

#### Parameters
```int numberOfParticipants```  a request parameter, the number of participants

#### Return Values
An ArrayList of TourDtos
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double",
"numberOfParticipants": "int", 
"shiftTime": "ShiftTime", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /tour/shift </summary>

#### Description
Get all the tours in the system given a tour time

#### Parameters
```ShiftTime tourTime```  a request parameter, the tour time

#### Return Values
An ArrayList of TourDtos
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double",
"numberOfParticipants": "int", 
"shiftTime": "ShiftTime", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> POST: </b> /tour</summary>

#### Description
Create a tour for a given visitor 

#### Parameters
```TourDto request``` the request body containing the visitor username, date, number of participants, and tour time needed to create the tour:
```json
{ 
"visitorUsername" : "String", 
"date" : "Date", 
"numberOfParticipants" : "int", 
"shiftTime" : "ShiftTime"
} 
```

#### Return Values
The created Tour as a TourDto:
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double",
"numberOfParticipants": "int", 
"shiftTime": "ShiftTime", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> PUT: </b> /tour </summary>

#### Description
Updates the date and number of participants of a tour

#### Parameters
```TourDto request``` the request body containing the tour Id, date, and number of participants needed to update the tour:
```json
{ 
"tourId" : "int", 
"date" : "Date", 
"numberOfParticipants" : "int"
} 
```

#### Return Values
The updated Tour as a TourDto:
```json
{ 
"bookingId" : "int",
"pricePerPerson": "double",
"numberOfParticipants": "int", 
"shiftTime": "ShiftTime", 
"visitorUsername" : "String", 
"date" : "Date" 
} 
```
</details>

<details> 
<summary> <b> DELETE: </b> /tour/{id} </summary>

#### Description
Delete a tour given its Id

#### Parameters
```int id``` a path variable, the id of the tour to be deleted

#### Return Values
```ResponseEntity<String> result``` containing a message confirming the tour was successfully deleted
</details>




## Artefact
<details> 
<summary> <b> GET: </b> /artefact/{id} </summary>

#### Description
Get an artefact by its primary key

#### Parameters
```int id```  a path variable, the artefact's primary key

#### Return Values
An ArtefactDto
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /artefact </summary>

#### Description
Get all artefacts in the system

#### Parameters
```none```

#### Return Values
An ArrayList of ArtefactDtos:
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /artefact/canLoan </summary>

#### Description
Get all artefacts with a specific canLoan value

#### Parameters
```boolean canLoan```  a request parameter, whether an artefact is available for loan

#### Return Values
An ArrayList of ArtefactDtos:
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /artefact/room </summary>

#### Description
Get all the artefacts in a given room

#### Parameters
```int roomId```  a request parameter, a room's primary key

#### Return Values
An ArrayList of ArtefactDtos:
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /artefact/roomAndCanLoan</summary>

#### Description
Get all the artefacts associated with a given room and a given canLoan value

#### Parameters
```int roomId```  a request parameter, a room's primary key <br>
```boolean canLoan``` a request parameter, whether an artefact is available for loan

#### Return Values
An ArrayList of ArtefactDtos:
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
}  
```
</details>

<details> 
<summary> <b> GET: </b> /artefact/display</summary>

#### Description
Get all artefacts in display

#### Parameters
```none```

#### Return Values
An ArrayList of ArtefactDtos:
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /artefact/display/canLoan </summary>

#### Description
Get all artefacts in display with a specific canLoan value

#### Parameters
```boolean canLoan``` a request parameter, whether an artefact is available for loan

#### Return Values
An ArrayList of ArtefactDtos:
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
} 
```
</details>

<details> 
<summary> <b> POST: </b> /artefact </summary>

#### Description
Create a new artefact based on an input request and add it to a room

#### Parameters
```ArtefactDto request``` the request body containing the artefact name, description, canLoan, insurance fee, loan fee, and room id needed to create the artefact:
```json
{ 
"artefactName" : "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "double", 
"loanFee" : "boolean",
"roomId" : "int" 
} 
```

#### Return Values
The created Artefact as a ArtefactDto:
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
} 
```
</details>

<details> 
<summary> <b> PUT: </b> /artefact </summary>

#### Description
Update an artefact based on an input request

#### Parameters
```ArtefactDto request``` the request body containing the artefact Id, name, description, canLoan, insurance fee, and loan fee needed to update the artefact:
```json
{ 
"artefactId" : "id",
"name" : "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "double", 
"loanFee" : "boolean"
} 
```

#### Return Values
The updated Artefact as a ArtefactDto:
```json
{ 
"artefactId" : "Integer",
"artefactName": "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "Double", 
"loanFee" : "Double",
"currentlyOnLoan" : "Boolean" 
"roomId" : "Integer" 
} 
```
</details>


<details> 
<summary> <b> PUT: </b> /artefact/move </summary>

#### Description
Move an artefact to another room

#### Parameters
```int artefactId ``` a request parameter, the artefact's primary key
```int roomId```  a request parameter, the room's primary key

#### Return Values
```ResponseEntity<String> result``` containing a message confirming the artefact was successfully moved
</details>

<details> 
<summary> <b> DELETE: </b> /artefact/{id} </summary>

#### Description
Delete an artefact given its primary key

#### Parameters
```int id``` a path variable, the artefact's primary key

#### Return Values
```ResponseEntity<String> result``` containing a message confirming the artefact was successfully deleted
</details>



## Communication
<details> 
<summary> <b> GET: </b> /communication/{username} </summary>

#### Description
Get a communication by a username

#### Parameters
```String username```  a path variable, an account's primary key

#### Return Values
A CommunicationDto and HttpStatus OK
```json
{ 
"communicationId" : "int"
} 
```
</details>



## Notification
<details> 
<summary> <b> GET: </b> /notification/{id} </summary>

#### Description
Get a notification by its primary key

#### Parameters
```int id```  a path variable, the notification's primary key

#### Return Values
A NotificationDto and HttpStatus OK
```json
{ 
"notificationId" : "int",
"message": "String", 
"date" : "Date", 
"communicationId" : "int" 
} 
```
</details>

<details> 
<summary> <b> GET: </b> /notification/username </summary>

#### Description
Get all the notifications associated with a username

#### Parameters
```String username```  a request parameter, an account's primary key

#### Return Values
An ArrayList of NotificationDto
```json
{ 
"notificationId" : "int",
"message": "String", 
"date" : "Date", 
"communicationId" : "int" 
} 
```
</details>

<details> 
<summary> <b> POST: </b> /notification </summary>

#### Description
Create a notification based on an input request

#### Parameters
```RequestNotificationDto request``` the request body containing the username and message needed to create the notification:
```json
{ 
"username" : "String", 
"message" : "String" 
} 
```

#### Return Values
A response entity with a message and the HttpStatus CREATED <br>
```ResponseEntity<String> result``` containing a message confirming the notification was successfully created <br>
</details>

<details> 
<summary> <b> DELETE: </b> /notification/{id} </summary>

#### Description
Delete a notification given its primary key

#### Parameters
```int id``` a path variable, the notification's primary key

#### Return Values
```ResponseEntity<String> result``` containing a message confirming the notification was successfully deleted
</details>



## Room
<details> 
<summary> <b> GET: </b> /room/{id} </summary>

#### Description
Get a room by its primary key

#### Parameters
```int id```  a path variable, the room's primary key

#### Return Values
A RoomDto and HttpStatus OK
```json
{ 
"roomId" : "int",
"roomName" : "String",
"artefactCount" : "int", 
"roomtype" : "RoomType"
} 
```
</details>

<details> 
<summary> <b> GET: </b> /room </summary>

#### Description
Get all rooms in the museum

#### Parameters
```none```

#### Return Values
An ArrayList of RoomDtos and HttpStatus OK:
```json
{ 
"roomId" : "int",
"roomName" : "String",
"artefactCount" : "int", 
"roomtype" : "RoomType"
} 
```
</details>

<details> 
<summary> <b> GET: </b> /room/type </summary>

#### Description
Get all the rooms of a given type

#### Parameters
```RoomType type```  a request parameter, the room type: large, small, or storage

#### Return Values
An ArrayList of RoomDtos and HttpStatus OK
```json
{ 
"roomId" : "int",
"roomName" : "String",
"artefactCount" : "int", 
"roomtype" : "RoomType"
} 
```
</details>

<details> 
<summary> <b> GET: </b> /room/displayCapacity</summary>

#### Description
Get the display current artefact count

#### Parameters
```none```

#### Return Values
A response entity with the display current artefact count and the HttpStatus OK
</details>

## Donation

<details> 
<summary> <b> GET: </b> /donation/{id} </summary>

#### Description
Get a donation given its Id

#### Parameters
```int id``` a path variable, the id of the donation

#### Return Values
A DonationDto

```json
{ 
"exchangeId" : "int",
"submittedDate" : "Date",
"exchangeStatus" : "ExchangeStatus",
"itemName" : "String",
"description" : "String",
"visitorUsername": "String"
}
```
</details>

<details> 
<summary> <b> GET: </b> /donation </summary>

#### Description
Gets all the pending donations

#### Parameters
```none```

#### Return Values
An ArrayList of DonationDto

```json
{ 
"exchangeId" : "int",
"submittedDate" : "Date",
"exchangeStatus" : "ExchangeStatus",
"itemName" : "String",
"description" : "String",
"visitorUsername": "String"
}
```
</details>

<details> 
<summary> <b> GET: </b> /donation/submittedDate </summary>

#### Description
Gets all the donations submitted on a specific date

#### Parameters
```LocalDate date``` a request parameter in the format yyyy-MM-dd

#### Return Values
An ArrayList of DonationDto

```json
{ 
"exchangeId" : "int",
"submittedDate" : "Date",
"exchangeStatus" : "ExchangeStatus",
"itemName" : "String",
"description" : "String",
"visitorUsername": "String"
}
```

</details>

<details> 
<summary> <b> GET: </b> /donation/visitor </summary>

#### Description
Gets all the donations submitted by a specific visitor

#### Parameters
```String``` name of the

#### Return Values
An ArrayList of DonationDto

```json
{ 
"exchangeId" : "int",
"submittedDate" : "Date",
"exchangeStatus" : "ExchangeStatus",
"itemName" : "String",
"description" : "String",
"visitorUsername": "String"
}
```

</details>

<details> 
<summary> <b> POST: </b> /donation </summary>

#### Description
Create a new donation based on an input request

#### Parameters
```DonationDto``` the request body containing the visitor username, item name and item description needed to create the Donation.

```json
{
"itemName" : "String",
"description" : "String",
"visitorUserme" : "String"
} 
```

#### Return Values
A DonationDto

```json
{ 
"exchangeId" : "int",
"submittedDate" : "Date",
"exchangeStatus" : "ExchangeStatus",
"itemName" : "String",
"description" : "String",
"visitorUserme" : "String"
} 
```

</details>

<details> 
<summary> <b> PUT: </b> /donation </summary>

#### Description
Decline a donation

#### Parameters
```int id``` a path variable, the id of the donation

#### Return Values
```String``` message confirming Donation was successfully declined

</details>

<details> 
<summary> <b> PUT: </b> /donation/{id} </summary>

#### Description
Approve a donation

#### Parameters
```int id``` a path variable, the id of the donation <br>
```ArtefactDto``` The request body containing the donation to be declined

```json
{ 
"canLoan": "Boolean", 
"insuranceFee" : "double", 
"loanFee" : "boolean"
} 
```

#### Return Values
An ArtefactDto

```json
{ 
"name" : "String",
"description": "String", 
"canLoan": "Boolean", 
"insuranceFee" : "double", 
"loanFee" : "boolean",
"roomId" : "int" 
}
```
</details>

<details> 
<summary> <b> DELETE: </b> /donation/{id} </summary>

#### Description
Delete a donation

#### Parameters
```int id``` a path variable, the id of the donation

#### Return Values
```String``` message confirming Donation was successfully deleted

</details>

## OpenDay

<details> 
<summary> <b> GET: </b> /openday/{date} </summary>

#### Description
Gets an OpenDay with a certain date

#### Parameters
```Date date``` the date of the OpenDay

#### Return Values
A OpenDayDto
```json
{ 
"date" : "Date",
"scheduleId": "int"
} 
```

</details>

<details> 
<summary> <b> POST: </b> /openday </summary>

#### Description
Create an OpenDay with a certain date

#### Parameters
```OpenDayDto request``` an OpenDayDto with the information for the OpenDay

```json
{ 
"date": "Date"
} 
```

#### Return Values
An OpenDayDto

```json
{ 
"date" : "Date",
"scheduleId": "int"
} 
```

</details>

## Schedule

<details> 
<summary> <b> GET: </b> /schedule </summary>

#### Description
Get a schedule by its primary key

#### Parameters
```none```

#### Return Values
A ScheduleDto

```json
{ 
"scheduleId" : "int"
} 
```
</details>

<details> 
<summary> <b> POST: </b> /schedule </summary>

#### Description
Create new schedule based on an input request

#### Parameters
```none```

#### Return Values
A ScheduleDto

```json
{ 
"scheduleId" : "int"
} 
```
</details>

## Shift

<details> 
<summary> <b> GET: </b> /shift/{shiftTime} </summary>

#### Description
Get shift with a specific shiftTime value

#### Parameters
```Shift.ShiftTime``` a path variable, corresponding to the shift time

#### Return Values
A ShiftDto

```json
{ 
"shiftId" : "int",
"shiftTime": "shiftTime",
"scheduleId": "int"
} 
```
</details>

<details> 
<summary> <b> GET: </b> /shift </summary>

#### Description
Get all shifts available

#### Parameters
```none```

#### Return Values
An ArrayList of ShiftDto

```json
{ 
"shiftId" : "int",
"shiftTime": "shiftTime",
"scheduleId": "int"
} 
```
</details>

<details> 
<summary> <b> GET: </b> /shift/username </summary>

#### Description
Get shift of an employee

#### Parameters
```String username``` username of the employee

#### Return Values
A ShiftDto

```json
{ 
"shiftId" : "int",
"shiftTime": "shiftTime",
"scheduleId": "int"
} 
```
</details>

<details> 
<summary> <b> PUT: </b> /shift/assign </summary>

#### Description
Assign a shift to an employee

#### Parameters
```int shiftId``` the shift's Id <br>
```String username``` username of the employee

#### Return Values
```String``` message saying that the sift has been successfully assigned
</details>

<details> 
<summary> <b> PUT: </b> /shift/assignToAll </summary>

#### Description
Assign a shift to a list of employees

#### Parameters
```int``` the shift's Id <br>
```ArrayList<Employee>``` ArrayList of employees to assign the shift to

#### Return Values
```String``` message saying that the shift has been successfully assigned
</details>

<details> 
<summary> <b> REMOVE: </b> /shift/{username} </summary>

#### Description
Remove a shift from an employee

#### Parameters
```String``` username of the employee

#### Return Values
```String``` message saying that the shift has been successfully removed
</details>

## Employee

<details> 
<summary> <b> POST: </b> /employee </summary>

#### Description
Create an Employee

#### Parameters
An employeee Dto 
```json
{

"username": "String",
"password": "String",
"firstName": "String",
"lastName": "String",
"phoneNumber": "String"

} 
```

#### Return Values
An EmployeeDto
```json
{ 
"phoneNumber" : "String",
"userName": "String",
"personId": "int",
"communicationId": "int"
} 
```
</details>

<details> 
<summary> <b> POST: </b> /employee/addVisitorAccount </summary>

#### Description
Create a visitor account for an exisiting employee

#### Parameters
```EmployeeRequestDto``` Dto containing the employees information

#### Return Values
An VisitorDto
```json
{ 
"balance" : "double",
"userName": "String",
"personId": "int",
"communicationId": "int"
} 
```
</details>

</details>

<details> 
<summary> <b> GET: </b> /employee/{username} </summary>

#### Description
Get an Employee

#### Parameters
```EmployeeRequestDto``` Dto containing the employees information

#### Return Values
An EmployeeDto
```json
{ 
"phoneNumber" : "String",
"userName": "String",
"personId": "int",
"communicationId": "int"
} 
```

</details>

<details> 
<summary> <b> PUT: </b> /employee </summary>

#### Description
Update an employees password and phone number

#### Parameters
```EmployeeRequestDto``` Dto containing the employees information

#### Return Values
An EmployeeDto
```json
{ 
"phoneNumber" : "String",
"userName": "String",
"personId": "int",
"communicationId": "int"
} 
```
</details>

<details> 
<summary> <b> DELETE: </b> /employee </summary>

#### Description
Delete an Employee

#### Parameters
```String``` path variable containing the employees username

#### Return Values
```String``` message saying that employee was successfully deleted

</details>

</details>

<details> 
<summary> <b> GET: </b> /employee </summary>

#### Description
Get all employees

#### Parameters
```none```

#### Return Values
```ArrayList<EmployeeDto>``` an ArrayList containing all the EmployeeDto

</details>


<details> 
<summary> <b> GET: </b> /employee/byShift </summary>

#### Description
Get all employees by a certain shift

#### Parameters
```none```

#### Return Values
```ArrayList<EmployeeDto>``` an ArrayList containing all the EmployeeDto

</details>

## Visitor

<details> 
<summary> <b> POST: </b> /visitor </summary>

#### Description
Create a visitor

#### Parameters
A VisitorRequestDto:
```json
{ 
"username": "String",
"password": "String",
"firstName": "String",
"lastName": "String"
}
``` 

#### Return Values
A VisitorDto
```json
{ 
"balance" : "double",
"username": "String",
"personId": "int",
"communicationId": "int"
} 
```

</details>

<details> 
<summary> <b> POST: </b> /visitor/addAccount </summary>

#### Description
Create an additional visitor

#### Parameters
```VisitorRequestDto``` Dto containing the visitors information

#### Return Values
A VisitorDto
```json
{ 
"balance" : "double",
"username": "String",
"personId": "int",
"communicationId": "int"
} 
```

</details>

<details> 
<summary> <b> GET: </b> /visitor/{username} </summary>

#### Description
Get a visitor

#### Parameters
```VisitorRequestDto``` Dto containing the visitors information

#### Return Values
A VisitorDto
```json
{ 
"balance" : "double",
"username": "String",
"personId": "int",
"communicationId": "int"
} 
```

</details>

<details> 
<summary> <b> PUT: </b> /visitor </summary>

#### Description
Update a visitors password

#### Parameters
```VisitorRequestDto``` Dto containing the visitors information

#### Return Values
A VisitorDto
```json
{ 
"balance" : "double",
"username": "String",
"personId": "int",
"communicationId": "int"
} 
```

</details>

<details> 
<summary> <b> DELETE: </b> /visitor/{username} </summary>

#### Description
Deletes a visitor

#### Parameters
```String``` path variable, the visitors username

#### Return Values
```String``` message saying that the visitor was successfully deleted

</details>

<details> 
<summary> <b> GET: </b> /visitor </summary>

#### Description
Gets all the visitors

#### Parameters
```none```

#### Return Values
```ArrayList<VisitorDto>``` an ArrayList containing all the visiors
```json
{ 
"balance" : "double",
"username": "String",
"personId": "int",
"communicationId": "int"
} 
```
</details>

<details> 
<summary> <b> GET: </b> /visitor/byPerson </summary>

#### Description
Gets all the visitor accounts associated to a person

#### Parameters
```int``` id of the person

#### Return Values
```ArrayList<VisitorDto>``` an ArrayList containing all the visiors
```json
{ 
"balance" : "double",
"username": "String",
"personId": "int",
"communicationId": "int"
} 
```
</details>


