# Network TreasureHunt Game

![StartPoint](https://github.com/wonwoowon/network_pppp/blob/master/img/TreasureHunt_startPoint_image.PNG)

&nbsp;
## 개요

![TreasureHunt_Play_image](https://github.com/wonwoowon/network_pppp/blob/master/img/TreasureHunt_Play_image.PNG)

TreasureHunt Game은 스트리머가 플레이어 캐릭터를 조종하여 시청자들이 투표를 통해서 맵에 만드는 함정을 피해 땅을 파고 내려가는 게임입니다.

제한된 영역(tile)으로 구성된 맵의 꼭대기부터 플레이어는 안전 지대(ground)를 향해서 땅을 파고 내려갑니다. 이때 키워드 투표를 통해서 시청자들은 랜덤한 위치에 폭탄을 생성시킵니다. 플레이어는 어디에 생성됬는지 알 수 없는 폭탄들을 피해서 무사히 안전 지대에 도착해야 합니다. 중간중간 맵에서 보이는 보물(coin)을 얻으면 안전 지대에 도착하여 돈을 지불하고 체력을 회복할 수 있습니다. 
 
&nbsp;
## 게임 구조

![Menu_image](https://github.com/wonwoowon/network_pppp/blob/master/img/TreasureHunt_Menu_image.PNG)

간단하게 두 가지의 선택지로 구성됩니다. 네트워크 없이 싱글플레이를 즐기던가, 혹은 서버와의 통신을 통하여 시청자들과 함께 게임을 플레이할 수 있습니다.

**싱글 플레이**

투표의 관여 없이 자동적으로 만들어지는 맵을 플레이합니다. 이 경우에는 폭탄의 개수가 미리 정해져 있습니다.

**네트워크 통신 플레이**

게임이 시작되면 함정 외에 다른 요소들만 구현된 상태에서 ChatBot을 이용하여 네트워크 소켓 통신을 시작합니다. 정상적으로 연결된 이후에 시청자들이 키워드 투표를 진행하며 입력된 투표수만큼 폭탄들이 랜덤한 위치에 생성됩니다.

&nbsp;
## 소켓 통신

TreasureHunt Game은 Keyword 투표를 사용합니다. 

시청자들은 주어진 투표 시간 동안 primary key와 게임 내에서 미리 정한 keyword를 시청자들이 채팅으로 입력할 수 있습니다. 투표 시간 동안 시청자들이 입력한 결과들은 서버가 게임 클라이언트에게 전달해주게 되며 이를 확인한 게임 클라이언트는 새로운 폭탄들을 생성합니다.  

Network TresureHunt Game은 200번대의 primary key를 사용하며, 게임 클라이언트에서 미리 정한 keyword는 *bomb*입니다.
 