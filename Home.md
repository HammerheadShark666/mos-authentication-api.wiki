### Api - Authentication (**mos-authentication-api**)
 
&nbsp;  
 
![Authenticate Api](https://github.com/user-attachments/assets/45ee9b9c-ef0d-4c73-8225-f0589fa9b3b1)
 
&nbsp; 

The Authentication Api provides functionality to authenticate a user.

The endpoints available are:

* Post - **/login**, authenticates the user, if user is valid then a JSON Web Token (JWT) is returned.  

The Authentication Api is based on .NET 8, uses the MediatR design pattern and runs on a docker container.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure App Service.

The workflow that carries out the CI/CD also executes a Postman collection of tests on the deployed api.

### User Microservice Database Design

<img src="https://github.com/user-attachments/assets/0d5bb5c0-2e8f-4a68-8b4e-132208e24429" width="20%"/> 
 
### Code

The code for **mos-authenication-api** can be found at [code](https://github.com/HammerheadShark666/mos-authentication-api)
