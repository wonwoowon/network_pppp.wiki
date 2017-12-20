## **Network Boss game**

![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/MainMenu_bossgame.PNG)

### **Introduction**

![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/boss_clicker.png)
> Streamer becomes hero, viewers become massive boss.
> Massive boss should grab little hero.

> Some of the pattern comes out constantly or randomly.
> Patterns that affect user a lot will be choose in the pattern decision vote.


### **Features**

> Cannot predict difficulty because of streaming rate.
> Viewers cannot know user's movement at once, so they should predict and play.


### **Voting progress**
![voting](https://github.com/wonwoowon/network_pppp/blob/master/img/voting.png)
> When user starts game, game client set connection with [Chat Bot](https://github.com/wonwoowon/network_pppp/wiki/Chat-Bot). Next, every period from game starts, make vote with vote number included in primary key.
> When client notify the start of vote to chatbot server, chatbot server make vote during the designated time.
> Within specific time, the result of vote is sent to game by result packet that server has sent. And game client adapt the result to the game. 


### **primary key(vote)**
>100~199

>Use 100 to 199 value by primary key.


### **Etc**

>[Chat Bot](https://github.com/wonwoowon/network_pppp/wiki/Chat-Bot)을 통하여 스트리밍 사이트와 통신을 진행합니다.

V means pattern by vote, b means basic pattern.<br/>
Pattern 1(v) : Block movement by spreading out water bubbles.<br/>
Pattern 2(v) : Shoot powerful laser, and shock wave spreads.<br/>
Pattern 3(v) : Punch left palm, and make three bouncy balls.<br/>
Pattern 4(b) : Thorns fall from the ceiling.<br/>
Pattern 5(b) : Thorns grow from the ground하단으로부터 가시가 솟아오릅니다.<br/>
Pattern 6(b) : Boss shoot three balls targeted to the user.<br/>
Pattern 7(b) : Boss summons little monster. This will vanish after user attack it.<br/>
<br/><br/>
Look more of our game in this [link](https://github.com/wonwoowon/network_pppp/wiki/Game-Contents)!