Welcome to the chit-chat wiki!
# Steps to Run the Chit-Chat Application
1. Clone the Project from the repository.
2. Open the **ChitChatWebSolution** from the Visual Studio 2019.
3. Change the connection string (**_DefaultConnection_**) in _**appsettings.Development.json**_.
4. Open the _Package Manager Console_ and select the Default project as _**Chat.Data**_ 
5. Now need to update the database using the code FIRST approach (Please run the following Commands respectively).
      * **_add-migration_** command will create folder as **Migrations** in  Chat.Data  project.       
      * **_update-databse_** command will be responsible for creating the tables accordingly in the database.   

6. Open the Client application from the _Visual Studio Code_ (_chit-chat/ChatClient/chat-client_)
7. Open the terminal in the Visual Studio code and run (_**npm install**_) command to create the node modules.
8. Run the _ChitChat.Api_ from the Visual Studio.
9. use the _**ng serve**_ command to run the client application. ( should run on `http://localhost:4200`).