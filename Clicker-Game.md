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
## **특징**

 * 시청자가 많아지면 많아질수록 기하급수적으로 증가하는 난이도.<br/>
 * 단조로운 플레이를 방지하기 위한 확률적인 요소의 추가<br/>

***

&nbsp;
## **연결 방식**

먼저 게임이 시작되면 게임 클라이언트가 챗봇 서버에게 투표의 시작을 알립니다. 챗봇 서버는 투표가 시작한다는 것을 소켓 통신을 통하여 확인한 후에 스트리밍 채팅창에 이를 알립니다. 채팅창에 주어진 명령어가 입력되면 서버는 이를 확인하고 게임 클라이언트에게 전달해줍니다. 게임 클라이언트를 다시금 소켓 통신을 통하여 서버의 알림을 확인하고 새로운 벽을 생성하게 됩니다. <br/>

<br/><br/>
다른 게임은 [여기](https://github.com/wonwoowon/network_pppp/wiki/Game-Contents)를 참조하세요