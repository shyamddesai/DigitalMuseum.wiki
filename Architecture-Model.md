<img width="784" alt="architecture_model" src="https://user-images.githubusercontent.com/97471446/205732068-136bb03f-8110-4afa-aff7-e9b63e23b52a.png">


The persistence layer consists of the model, the Repositories, and the Postgres database. The code for the model was generated from a class diagram using Umple, and is used to represent the data in our system. The Repositories are provided by spring, and provide us with methods to interact with and store data in the postgres database. <br>


The Service Layer calls the repositories, allowing communication with the database and enabling all CRUD operations. The business logic is implemented in the service methods, who perform both the logic and the validation of input behind all of the functionalities of the system. Then, the REST Controller methods call the service methods. The controllers provide the API endpoints to the frontend, making all business logic accessible to external http requests. <br>


Finally, the frontend is displayed to all users, providing a graphical interface for users to access the functionalities of the system. In our case, the frontend is different for visitors, managers and employees, selectively giving access to the relevant pages only if the person logged in has permission to view that page. The frontend sends requests to the API endpoints in the backend, and then displays the results of these requests as well. 