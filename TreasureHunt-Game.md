# Network TreasureHunt Game

![StartPoint](https://github.com/wonwoowon/network_pppp/blob/master/img/TreasureHunt_startPoint_image.PNG)

> *Watch out bomb! Get the Treasure! Conserve the health!*

***

&nbsp;
## **Outline**

![TreasureHunt_Play_image](https://github.com/wonwoowon/network_pppp/blob/master/img/TreasureHunt_Play_image.PNG)

The Treasure Hunt Game is a game in which streamers control player characters and then dig down the ground to avoid traps that viewers make on maps through vote.

From the top of the map with a limited area, the Player digs into the ground towards the safety zone. By voting with keywords, viewers create bombs in random locations on the map. Players must dig in the ground to avoid bombs that can't be found anywhere. By getting the treasure you see on the map, After you reach the safe zone, you can pay for to recover a little strength.

***

&nbsp;
## **Game Structure**

![Menu_image](https://github.com/wonwoowon/network_pppp/blob/master/img/TreasureHunt_Menu_image.PNG)

It simply consists of two options : Can play a Single Mode without a network, or can play the game with the viewer via communication with the server.

**Single Mode**

Play a map that is automatically created without any vote. In this case, the number of bombs is predetermined.

(when click the _시작_ button)

**Network Mode**

When the game starts, the game client implements without traps. Next, use the ChatBot and protocol to start communication with the network socket. Once connected successfully, bombs are created in random location by the number of votes entered as viewers go through the keyword voting.

(when click the _네트워크_ button)

***

&nbsp;
## **Socket communication**

TreasureHunt Game uses **Keyword voting.**

Viewers can enter their **primary key** and **predefined keywords** within the game client during a given voting time for viewers to chat. The results entered by the viewers during the voting hours are relayed to the game client by the server. The game client check it and creates new bombs on the map.

Network TreasureHunt Game uses 200 primary keys, and the game client's predefined keyword is *bomb*.
 