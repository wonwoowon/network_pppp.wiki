## Description
> Talk about the explanation and structure of the game.

## 1. What is this game.
![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/shoot.png)
It is a game that requires viewers to destroy the object with the objects they have identified. When the game starts, the viewer votes to determine which objects the player will use. And the player plays the game with this result. The stage consists of five.

## 2. Game structure
![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/MainMenu_bossgame.PNG)
A game consists essentially of a tool and objects to be thrown at, structures, and objects to be intended. 
The tools are set. 
There are three objects to throw at : a bowling ball, a bomb and a meteorite. A bowling ball is a common ball. Bombs affect a wide range when they burst. After throwing the meteor, it is divided into three. 
The structure is installed to protect the object and interfere with the player's balls. Different structures are installed for each stage.
There are several objects for each stage and the stage will be clear when all objects for the purpose are destroyed.

## 3. Networking with Chat-Bot
Start the socket communication with the Chatbot at the start of the game. At the start of each stage the game transmits three object votes to be thrown. After the Chatbot notifies the viewers of the voting, it begins. After the votes are finished, an object is created to throw and the stage begins.
