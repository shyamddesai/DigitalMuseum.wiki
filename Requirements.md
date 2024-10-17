## MMSS: Museum Management Software System

# Functional Requirements

* **FR1.** The MMSS shall allow only the manager to register an employee with their first name and last name, and create an employee account using a username, which is a valid email address, and a predetermined, randomly generated password with 13 characters. 
* **FR2.** The MMSS shall allow people to log in to the system using a username, which is a valid email address, and a password, which is at least 8 characters, including at least one number and one uppercase character.
* **FR3.** The MMSS shall allow the manager and employees to create an artefact by specifying its name, which is a maximum of 50 characters, its description, which is a maximum of 300 characters, whether it can be loaned, and its loan and insurance fees. 
* **FR4.** The MMSS shall allow employees to move an artefact between rooms, given that the specific room’s capacity has not been reached and the total display capacity of the Museum remains less than or equal to 1000 artefacts
* **FR5.** The MMSS shall allow any website user to view the name, description, corresponding room, and loan status of all artefacts in the museum.
* **FR6.** The MMSS shall allow a visitor to book tickets for a chosen date on which the Museum is open, each for a predefined price of $20.
* **FR7.** The MMSS shall allow a visitor to book a tour for up to 20 people, for a chosen date on which the Museum is open, in either the morning, afternoon, or evening, for a predefined price of $25 per person. Each tour has a maximum capacity of 20 people.
* **FR8.** The MMSS shall allow the manager to assign each employee a morning, afternoon, or evening shift which applies to each of the Museum’s open days that exist in the system.
* **FR9.** The MMSS shall allow a visitor to request to loan up to 5 available artefacts at a time, each for a period of 7 open days, at a cost that covers the loan and insurance fees that are specific to that artefact.
* **FR10.** The MMSS shall allow a visitor to be able to request to donate an artefact to the museum by submitting an artefact’s name, which is no longer than 50 characters, and an artefact's description, which is no longer than 300 characters.

# Non-Functional Requirements
* **NFR1.** The MMSS shall allow a person to log in to the system within 3 seconds of entering a valid username and correct associated password. 
* **NFR2.** The MMSS shall allow any website user to view the name, description, corresponding room, and loan status of all artefacts in the museum within 3 seconds of them accessing the webpage.
* **NFR3.** The MMSS shall display an updated list of pending exchange approval requests to the manager and employees within 3 seconds of the exchange request being submitted by the visitor.
* **NFR4.** The MMSS shall allow a total of 100 users to be logged in at the same time without violating any time constraints documented in the non-functional requirements.
* **NFR5.** The MMSS shall restrict permission to view the first name and last name associated with every account in the system to only the Manager.