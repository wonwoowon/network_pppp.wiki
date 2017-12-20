## **Network Boss game**

![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/MainMenu_bossgame.PNG)

### **개요**

![gameScreenShot](https://github.com/wonwoowon/network_pppp/blob/master/img/boss_clicker.png)
>스트리머는 용사가, 시청자들은 거대한 보스가 되어 결투를 펼치는 게임.
>거대한 보스는 생쥐처럼 잽싸게 움직이는 스트리머를 붙잡아야 합니다.

>보스의 일부 패턴은 일정 주기로, 랜덤 선택되어 발사됩니다.
>유저에게 큰 영향력을 미칠만한 패턴은 일정 주기로 진행되는 패턴 결정 투표에서 선택됩니다.


### **특징**

>스트리머의 영상이 송출되는 속도가 난이도에 영향을 미치기 때문에 예측할 수 없는 난이도가 형성됩니다.
>보스는 유저의 움직임을 즉각적으로 판단할 수 없기 때문에 유저의 움직임을 파악하고 예측하는 플레이가 필요합니다.
>(유저의 움직임을 즉각적으로 판단할 수 있다면 난이도가 급 상승하게 됩니다.)


### **투표 진행방식**
![voting](https://github.com/wonwoowon/network_pppp/blob/master/img/voting.png)
> 유저가 게임을 시작하면 게임 클라이언트는 [Chat Bot](https://github.com/wonwoowon/network_pppp/wiki/Chat-Bot)에게 연결을 설정합니다. 이어서, 게임 시작부터 정해진 주기마다, primary key에 속하는 투표번호를 선정해 투표를 진행하게 됩니다.
> 클라이언트가 투표의 시작을 챗봇 서버에 알리면, 챗봇 서버는 투표가 설정될 때 포함된 시간동안 투표를 진행합니다.
>정해진 시간동안 진행된 투표의 결과는 서버가 보낸 결과 패킷을 통해여 게임에게 전달되고, 게임 클라이언트가 이를 게임에 적용시킵니다. 


### **primary key(vote)**
>100~199

>투표에서 100 부터 199번의 값을 primary key로 이용합니다.


### **기타**

>[Chat Bot](https://github.com/wonwoowon/network_pppp/wiki/Chat-Bot)을 통하여 스트리밍 사이트와 통신을 진행합니다.

하단의 v는 투표로 진행되는 기술을, b는 기본적으로 발생하는 기술을 의미합니다.<br/>
패턴1(v) : 사방으로 물방울을 흩뿌려 스트리머의 움직임을 봉쇄합니다.<br/>
패턴2(v) : 눈에서 강력한 광선을 쏘고 충격파가 맵에 흩뿌려집니다.<br/>
패턴3(v) : 왼쪽 주먹으로 바닥을 내려치고, 주먹으로 부터 바닥에 튕기는 구체를 3개 생성합니다.<br/>
패턴4(b) : 상단의 천장으로 부터 가시가 떨어집니다.<br/>
패턴5(b) : 하단으로부터 가시가 솟아오릅니다.<br/>
패턴6(b) : 보스가 스트리머를 조준한 3개의 구체를 빠른 속도로 발사합니다.<br/>
패턴7(b) : 보스가 자그마한 소환수를 불러옵니다. 이 소환수는 유저의 공격에 맞으면 소멸합니다.<br/>
<br/><br/>
다른 게임은 [여기](https://github.com/wonwoowon/network_pppp/wiki/Game-Contents)를 참조하세요