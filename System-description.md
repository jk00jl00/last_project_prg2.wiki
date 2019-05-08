# System Description

## Client
The client sends requests to the server and controlls the GUI. The client keeps track of the information that is to be displayed to the user and handles the inputs from the user.

### Methods
**attemptLogin();**

Gets the information from the GUI and requests that the server checks the credetnials against the database. The user is logged in if the credentials are correct else they get a error message.

**attemptNewUser();**

Gets the information from GUI and requests that the server makes a new user using the information gathered. Tells the GUI to display the response from the server.

**setRegister();**

Tells the GUI to switch to the register interface.

**setLogin();**

Tells the GUI to switch to the login interface.

**setChatWindow();**

Tells the GUI to switch the interface to the chat interface.

**sendMessage(Message msg);**

Sends the Message to the server. If the type of the message is to be broadcast to the rest of the users in the chat it is. Other message types are requests.

**addFriend();**

Requests that the server adds the specified user to the current user's friends and then adds the name to the GUI friend list if the server responds with a success.

**addChat();**

Creates a new chat object from the information entered by the user when pressing the new chat button. Sends the information to the server to be saved.

**changeChat();**

Gets the selected chat from the server and tells the GUI to display the new chat. Also saves the new chat to the Client object.

**logout():**

Disconnects the client from the server and returns to the login page.

**addToCurrentChat(Message msg):**

Adds the message provided in the msg argument the currently displayed chat in the GUI. Called by the ServerListener when it recieves a msg.


***


## ServerListener
The serverListener is an embeded class in the the Client class responsible for listening on the server socket and reading incoming information. The information is read and then the appropriate action is taken by the client class. Implements the Thread class.

### Methods
**listen();**

Contains the loop that listens on the server connection and calls the methods in the Client class when needed.


***


## GUIListener
The class extending implementing the ActionListener interface. It is used by the Client class in order to listen for actions in the GUI. Alerts the Client class when actions have been.

### Methods
**actionPerformed(ActionEvent e);**

Called when an action is performed on the GUI. The method checks the origin and calls the appropriate method for handling the action.

**onChatEnter();**

Called when the user has pressed the enter key whilst in the chat window of the GUI. Gets the content of the GUI input area and calls the Client class's sendMessage method with the content of the chat as the message. 

**onLogIn();**

Called when the user has pressed the login button. Calls the atemptLogin method of the Client class. Handles the action by calling the correct Client method

**onNewUser();**

Called when the user presses the new user button. Calls the setRegister method of the Client class. Handles the action by calling the correct Client method

**onBack();**

Called when the user presses the cancel button on the register page. Handles the action by calling the correct Client method


***


## UI
The base class of both the grafical and console based interfaces. This is an abstract class that difines the methods used in both of the interfaces. As the methods are abstract and defined in the extending user interface classes they are listed here without their intended function.

### Methods
**enterLoginPage();**

**enterRegisterPage();**

**enterChatPage()**;

**updateChat(Message msg);**

**setChat(Chat c)**;

**clearText();**


***


## ClientUI
The class containing the GUI. Responsible for creating and changing the GUI. This UI uses the java swing classes.

### Methods
**enterLoginPage();**

Called by the Client class when the user has clicked the back or logout button. Changes the GUI to that of the login page with the login form and ip form.

**enterRegisterPage();**

Called when the user has pressed the new user button on the login page. Changes the GUI to that of the register page with the registration form.

**enterChatPage()**;

Called when the user has logged in to chat system. Changes the GUI to the chat page with the friend and chat lists and the chat area with the input area.

**updateChat(Message msg);**

Called when the Client class has recieved a Message from the server that is to be displayed to the user. Adds the message to the chat area.

**setChat(Chat c)**;

Called when the user has switched active chats. Replaces the current chat content to the new chat.

**clearText();**
Called after the user has sent a message in order to clear the input area.


***


## ConsoleUI
The class containing the . Responsible for creating and changing the UI. This version is console based and reads the inputs through a scanner in the run method. The same actionlistener is used. As the swing GUI runs on a different thread from the main thread this class also needs its own thread which is created and started in the start method.

### Methods
**enterLoginPage();**

Called by the Client class when the user has logged out or canceled making a new user. Prints out the necessary information and awaits user input. When all the information needed is filled in the actionlistener is alerted.

**enterRegisterPage();**

Called when the user has asked to make a new user. Prints out the necessary information and awaits user input. When all the information needed is filled in the actionlistener is alerted.

**enterChatPage()**;

Called when the user has logged in to chat system. Prints out friends and availible chats and the commands that can be issued, such ass adding chats or friends and logging out. The current chat is written with a star next to it. When the user enters the command to enter a selected chat the chat text will be displayed instead untill the user exits the chat.

**updateChat(Message msg);**

Called when the Client class has recieved a Message from the server that is to be displayed to the user. Adds the message to the chat area.

**setChat(Chat c)**;

Called when the user has switched active chats. Replaces the current chat content to the new chat.

**clearText();**
Does nothing in the console interface but is left in order to reduce checks for wether the user is using the console or grafical interface.


***


## Message
The class for the object that the server and Client comunicate whith. It contains information of what time it was sent along with the text message and who sent it. The class also defines the TYPE enum whith the states TXT, ALRT, REQ. TXT is a text message, ALRT is an alert and, REQ is a request. The class only has getters and the constructor and is immutable.


***


## Chat
The Chat class helps keep track of which users are listening on a chat and what new messages have been posted. It knows its id which is user to keep track of it in the database aswell as helping with the management in the server.

### Methods
**addMsg(Message msg);**

Adds a message to the messages sent after getting the chat from the database. The last 100 messages are kept when saving them to the database. 

**addUser(ClientListener usr);**

Adds a clientListener thread to the list of clients active in the chat. This helps when the server later decides what clients that need to recieve an update.

## Server
The class describing the server object. The server is listens passively for client requests and handles them. The responses and recieved requests should be of the Message class, else error are thrown. It is responsible for all comunication with the database. Keeps track of connected clients and active chats.

###Methods
**handleUnexpectedDisconnect(ClientListener);**

Tries to disconnect a user that is not responding.

**run();**

The method containing the loop that checks for new connections. When new connections are made a new ClientListener is made for the socket and they are added to the client list.

**close();**
Closes all active connection and saves active chats before closing the server. 

**broadcastToChat(Message msg, int chat);**

Sends the message to all active users in the specified chat. 

**sendPrivateMessage(Message msg, String usr, int chat);**

Sends a private message to the speciefied user if they are active in the same chat as the sender.


***


## ServerConsole
The class used by the server in order to recieve inputs by the server operator. It runs on its own thread and alerts the server class when something has been input.


***


## ClientListener
The class that listens for client Messages. The class also keeps track of which action should be taken whith the recieved information. The class also sends messages to the connected client when instructed to by the server. It keeps track of its username and id.

### Methods
**sendToClient(Message msg);**

Sends the message to the client conencted to this ClientListener.

**listen();**

The loop that listens to the connected client. Takes care of the incoming messages and takes action based on the content.

**close()**

Disconnects the user and stops the thread running the listener.


***


## DBHandler
Handles the connection to the database where the login information is stored together with the chats. 

### Methods
**requestPassword(String usr);**

Requests the password of the specified user from the database.

**requestChatId(String name);**

Requests the id of a named chat.

**addUser(String[] params);**

Checks if a user with the username and email in the paramaters exists. If not a new one is made.

**addChat(Chat chat);**

Adds a chat to the database.

**editUser(String[] params);**

Checks the diferenses between the user in the database and the specified information. It then replaces old information.

**editChat(Chat chat);**

Checks the diferenses between the chat in the database and the specified information. It then adds new messages and users if missing. When the there are more than 100 messages in the saved chat old ones are removed in order to fit new ones.

**requestChat(int id);**

Requests a chat using the id instead of the name.