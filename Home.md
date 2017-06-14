# **TETRIS**

## 조작법
- ← : 왼쪽 이동
- → : 오른쪽 이동
- ↑ : 오른쪽으로 회전
- ↓ : 한칸씩 내려감
- 스페이스바 : 바닥으로 내리기
- P 키 : 게임 정지
- Z 키 : 다음 블록으로 바꾸기

## 특성
- ### 메인 메뉴 >
   게임시작, 음소거 기능, 최고점수 알려주기, 조작법 설명, 게임 종료
![](https://github.com/hjoo5/2017OSD_GAME/blob/master/Picture/startscreen.PNG)
   pygame으로 만들어진 메인 메뉴 화면을 수정하여 게임시작 전에 음소거 설정, 최고점수, 조작법을 알 수 있도록 하였다.
- ### 게임 안에서 >
   게임점수, 게임 최고점수, 게임 레벨, 다음 블록으로 바꾸기
![](https://github.com/hjoo5/2017OSD_GAME/blob/master/Picture/gamescreen.PNG)
   게임화면에 현재의 게임점수, 게임 최고점수, 게임 레벨이 나타나고 z 키를 누르면 다음 블록으로 바꾸는 기능이 있다.
- ### 게임 정지 화면 >
![](https://github.com/hjoo5/2017OSD_GAME/blob/master/Picture/pause.PNG)
   p 키를 누르면 게임이 정지된다.
- ### 게임오버 화면 >
![](https://github.com/hjoo5/2017OSD_GAME/blob/master/Picture/gameover.PNG)
   테트리스 창의 맨위까지 블록이 쌓이면 게임이 종료된다.
- ### 음악 > Tell me.mid (음소거 기능)
![](https://github.com/hjoo5/2017OSD_GAME/blob/master/Picture/mute.PNG)
   
- ### 최고 점수 >
![](https://github.com/hjoo5/2017OSD_GAME/blob/master/Picture/highscore.PNG)
- ### 조작법 설명 >
![](https://github.com/hjoo5/2017OSD_GAME/blob/master/Picture/instruction.PNG)

## 부족한 부분
- 메뉴를 선택하고 메인메뉴로 넘어갈 때, 화면에 이전 메뉴 화면이 남아있다.
- 메뉴를 번호로만 선택할 수 있다. 방향키로 이동하여 선택하는 방법을 추가하고 싶다.