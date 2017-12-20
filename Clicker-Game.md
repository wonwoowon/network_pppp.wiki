## **Introduce**

![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/wallGame.png)

> *Click madly to break the wall!*

***

&nbsp;
## **Outline**

 확률적인 요소와 통신요소가 추가된 클리커 게임 입니다. streamer는 주어진 시간 내에 엄청난 속도로 쌓여가는 벽을 모두 뚫고 길을 만들어야 합니다. 

주인공의 앞길을 막아서는 벽들은 **시청자**의 명령어 입력으로 생성됩니다. 이는 [Chat Bot](https://github.com/wonwoowon/network_pppp/wiki/Chat-Bot)의 키워드 통신을 이용합니다. 각각의 벽을 부술 때마다 남은 시간이 조금씩 증가됩니다. 일정량의 벽을 부수면 벽을 부수는 도구가 바뀌게 되며, 도구들은 제각각 공격력이 모두 다르기 때문에 같은 벽이라도 부수기 위한 클릭 횟수가 변하게 됩니다.

***

&nbsp;
## **Special Point**

 * As the number of viewers increases, the difficulty increases exponentially<br/>
 * Adding a stochastic element to prevent monotonous and boring play<br/>

***

&nbsp;
## **Socket Connect**

When the game first starts, the game client notifies the chatbot server of the start of the vote. The chatbot server notifies the streaming chat window after confirming the protocol that initiates voting through socket communication. When the primary key and keyword are entered in the chat window, the server confirms it and sends it to the game client. The game client will create a new wall by checking the voting result cast by the server. <br/>

<br/><br/>
다른 게임은 [여기](https://github.com/wonwoowon/network_pppp/wiki/Game-Contents)를 참조하세요