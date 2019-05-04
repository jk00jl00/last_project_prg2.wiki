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

**sendMessage();**

Gets the entered message from the GUI and tells the GUI to clear the input area. It then sends the information to the server to be broadcast to the rest of the users in the chat.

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

## ActionListener

## ClientGUI

## Message

## Chat

## Server

## ClientListener

## DBHandler