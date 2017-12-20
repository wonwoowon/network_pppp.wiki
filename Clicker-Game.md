## **Introduce**

![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/wallGame.png)

> *Click madly to break the wall!*

***

&nbsp;
## **Outline**

A clicker game with stochastic elements and communication elements added. The streamer must destroy all the walls that are built at a tremendous rate within a given time.

By blocking the hero's front, the walls are created by typing in the **viewer** command, which uses keyword communication from [Chat Bot](https://github.com/wonwoowon/network_pppp/wiki/Chat-Bot). 

When you break each wall, the remaining time increases slightly. The tools that were holding the two walls in order to break the water surface wall are changed, and the tools are different from each other, so the number of clicks to break even the same wall will change.

***

&nbsp;
## **Special Point**

 * As the number of viewers increases, the difficulty increases exponentially<br/>
 * Adding a stochastic element to prevent monotonous and boring play<br/>

***

&nbsp;
## **Socket Connect**

Clicker Game Use the **Keyword Voting**.

When the game first starts, the game client notifies the chatbot server of the start of the vote. The chatbot server notifies the streaming chat window after confirming the protocol that initiates voting through socket communication. 

While the primary key and keyword are entered in the chat window, the server confirms it and sends it to the game client. The game client will create a new wall by checking the voting result cast by the server. <br/>

***
<br/><br/>
For more information about other games, please see [here](https://github.com/wonwoowon/network_pppp/wiki/Game-Contents).