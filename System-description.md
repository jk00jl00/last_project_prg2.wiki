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

Called when the user has pressed the login button. Calls the atemptLogin method of the Client class.

**onNewUser();**

Called when the user presses the new user button. Calls the setRegister method of the Client class.

**onBack();**

Called when the user presses the cancel button on the register page. 


***


## ClientGUI


## Message

## Chat

## Server

## ClientListener

## DBHandler