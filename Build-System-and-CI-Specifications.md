# Build System and CI Specifications
## Backend
The backend folder can be found [here](https://github.com/McGill-ECSE321-Fall2022/project-group-09/tree/main/mmss). The project can be built by running the command ```./gradlew clean build``` or ```gradle clean build```. Once the build is completed and successful, the command ```./gradlew bootRun``` or ```gradle bootRun``` can be run. This will deploy the Spring application locally. More specifically, API requests to the backend are directed to http://127.0.0.1:8080/. 
## Frontend
The frontend folder can be found [here](https://github.com/McGill-ECSE321-Fall2022/project-group-09/tree/main/mmss-frontend). The run the website, <b>node.js</b> and <b>npm</b> must be installed. <b>node.js</b> should be at version 10.21.0 or higher and <b>npm</b> should be at version 6.14.4 or higher. Our Vue.js project was successfully initiated following the instructions described [here](https://mcgill-ecse321-fall2022.github.io/#truegenerate-initial-vue-js-project-content), and the website can now be deployed locally at http://127.0.0.1:8087/ by running the command ```npm run dev```. 

Once the frontend system is running, you are directed to the home page. The Navigation Bar at the top allows you to browse museum artefacts, and create a visitor account to access all of the features for a visitor. To log in as the Manager to setup the museum and its artefacts and employess, enter the following preset details: 

```username:``` marwan.kanaan@mcgill.ca <br>
```password:``` 1VerySecurePassword

Enjoy Marwan's Museum's Online Application!
