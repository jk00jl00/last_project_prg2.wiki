# System Description

##Message
### Description
A helper class for handling messages. It contains the text and the username of the sender. Also knows the chat id associated with it.
### Methods
## Chat
### Description
A helper class that helps in handling the chats of players. Can update itself when provided with a new message. Holds the text of the chat along with the usernames. 
### Methods
Chat(): The constructor for the class that initializes all text and the usernames to null by default.
update(String s, String u):       
## Client
### Description
The client controller that holds the  connection to the server and is responsible for all the communication between the client and server. 
### Methods

## Server
### Description
Responsible for the communication between the clients and responsible for routing the information between database itself and clients. Handles the clients request to log in or send a message. 
### Methods

## DatabaseHandler
### Description
Contains methods that get and save information on the database. 

### Methods