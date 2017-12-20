![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/wallGame.png)

### **개요**

 확률요소와 통신요소가 추가된 클리커게임 입니다.<br/>
 주인공은 일정 시간 내에 엄청난 속도로 쌓여가는 벽을 뚫고 길을 나아가야 합니다.<br/>
 주인공의 앞길을 막아서는 벽은 **시청자**의 명령어 입력으로 생성됩니다.<br/>

### **특징**

 시청자가 많아지면 많아질수록 기하급수적으로 증가하는 난이도.<br/>
 단순히 다수의 클릭으로 클리어가 불가능한 확률적인 요소의 추가<br/>

### **연결 방식**

[Chat Bot](https://github.com/wonwoowon/network_pppp/wiki/Chat-Bot)의 키워드 통신을 이용하는 방식의 게임입니다.<br/>
게임은 영구적이지 않은, 주어진 시간 내에서 진행됩니다.<br/>
우선 게임 클라이언트가 챗봇 서버에게 투표의 시작을 알립니다. 챗봇 서버는 투표가 시작한다는 것을 소켓통신으로 확인하고,<br/>
스트리밍 채팅창에 이를 알립니다. 채팅창에 주어진 명령어가 입력되면 서버는 이를 확인하고 클라이언트에게 전달해줍니다.<br/>
<br/><br/>
다른 게임은 [여기](https://github.com/wonwoowon/network_pppp/wiki/Game-Contents)를 참조하세요