### Api - Authentication (**mos-authentication-api**)
 
The Authentication Api provides a login endpoint to authenticate a user.

If the users credentials are valid user, a JSON Web Token (JWT) is returned.
 
&nbsp;  
 
![Authenticate Api](https://github.com/user-attachments/assets/45ee9b9c-ef0d-4c73-8225-f0589fa9b3b1)
 
&nbsp; 

The Authentication Api is based on .NET 8, uses the MediatR design pattern and runs on a docker container.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure App Service.

The workflow that carries out the CI/CD also executes a Postman collection of tests on the deployed api.

### Code

The code for **mos-authenication-api** can be found at [code](https://github.com/HammerheadShark666/mos-authentication-api)
