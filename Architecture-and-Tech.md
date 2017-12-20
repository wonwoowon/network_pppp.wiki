## Description

> Explanation of simple project layout and tech we are using.

## Project Layout

### 1. Voting
![voting](https://github.com/wonwoowon/network_pppp/blob/master/img/voting.png)


> This is a simple layout of voting system. 
> If Streamer request to make voting system, server process the voting and send back the result to game.
> Result of the vote will be reflected to the game.


### 2. Chatting keyword
![keyword chatting](https://github.com/wonwoowon/network_pppp/blob/master/img/keyword.png)


> If viewer input specific keyword, event occurs.
> Server sends event contents to the game and reflects it in game.


### 3. Chatting
![chat](https://github.com/wonwoowon/network_pppp/blob/master/img/chat%20content.png)


> If viewers chat in the web, server send chat log to the game screen.


### 4. User selection
![user selection](https://github.com/wonwoowon/network_pppp/blob/master/img/selection.png)


> If viewers provide opinion in the chat, server sends the list to the streamer and choose one.
> The result will be reflected to the game directly.

-------------------------

## Tech we use

![architecture](https://github.com/wonwoowon/network_pppp/blob/master/img/archi.png)


> We'll make contents with Unity(C#).
> We'll make web with javascript.
> Web and contents will communicate with vote protocol we've made.
-------------------------

## Socket Client

### **MainThread**<br/>
Make action of games.
For more details of our game, look [here](https://github.com/wonwoowon/network_pppp/wiki/Game-Contents).
### **ClientThread**<br/>
**sender :** maximum byte is 2000//After the connection is established, it can be called any number of times within the same project.<br/>
**receiver :** it receiving connections from the server within the thread. If a message containing a specific instruction is found, the changes are applied in a way that does not affect the main thread.<br/>