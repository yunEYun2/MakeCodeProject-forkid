1주차: 보물찾기 게임 만들기

Step 1: 내 캐릭터(플레이어) 띄우기

수학 시간에 배운 좌표평면 기억나나요? 오늘 우리가 만들 게임 화면도 가로(X축), 세로(Y축)로 이루어져 있답니다.
먼저 게임의 주인공을 화면에 띄워볼까요?

||sprites:스프라이트|| 서랍에서 캐릭터 생성 블록을 꺼내 시작 블록 안에 넣고, 회색 네모를 눌러 캐릭터를 직접 그려보세요.

let mySprite = sprites.create(img` `, SpriteKind.Player)


Step 2: 방향키로 조종하기

캐릭터가 생겼으니 이제 움직이게 만들어야겠죠?
||controller:컨트롤러|| 서랍을 열고, 내 캐릭터를 버튼으로 움직이게 하는 블록을 꺼내서 방금 만든 블록 밑에 붙여주세요.

(시뮬레이터에서 방향키를 눌러 캐릭터가 잘 움직이는지 확인해 보세요!)

let mySprite = sprites.create(img` `, SpriteKind.Player)
// @highlight
controller.moveSprite(mySprite)


Step 3: 보물(아이템) 숨기기!

이번엔 우리가 찾을 보물을 만들어 볼게요.
다시 ||sprites:스프라이트|| 서랍에서 캐릭터 생성 블록을 꺼내오세요. 이번에는 이름을 treasure로 바꾸고, 종류(Kind)를 Food(음식)로 바꿔주세요.

let mySprite = sprites.create(img` `, SpriteKind.Player)
controller.moveSprite(mySprite)
// @highlight
let treasure = sprites.create(img` `, SpriteKind.Food)


Step 4: 보물의 위치(좌표) 랜덤 배치

보물이 항상 같은 곳에 있으면 재미없겠죠? X좌표와 Y좌표를 랜덤으로 정해줄 거예요.
||sprites:스프라이트|| 서랍에서 ||sprites:mySprite 위치 x 0 y 0|| 블록을 꺼내오세요.

그리고 ||math:계산|| 서랍에서 ||math: 0부터 10까지의 정수 랜덤값|| 블록을 2개 꺼내서 X와 Y 자리에 각각 넣어주세요. 화면 크기에 맞게 X는 10~150, Y는 10~110 사이로 설정합니다.

let mySprite = sprites.create(img` `, SpriteKind.Player)
controller.moveSprite(mySprite)
let treasure = sprites.create(img` `, SpriteKind.Food)
// @highlight
treasure.setPosition(randint(10, 150), randint(10, 110))


Step 5: 충돌(Overlap) 이벤트 만들기!

이제 내 캐릭터(Player)가 보물(Food)에 닿았을 때 점수를 얻어야 합니다!
||sprites:스프라이트|| 서랍을 조금 밑으로 내려서 ||sprites:스프라이트 Player 가 다른 스프라이트 Player 에 겹치면|| 블록을 빈 곳에 꺼내주세요.
뒤쪽의 종류를 Food로 바꾸는 것을 잊지 마세요!

sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
	
})


Step 6: 점수 올리고 보물 옮기기

거의 다 왔어요! 충돌 이벤트 블록(입) 안에 다음 세 가지를 넣어주세요.

||info:정보||: 점수 1점 올리기

||music:음악||: 띵동~ 소리 나게 하기

||sprites:스프라이트||: 먹힌 보물(otherSprite)의 위치를 다시 랜덤값으로 이동시키기 (Step 4와 똑같이 만드세요!)

sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})


Step 7: 플레이 테스트!

완성입니다! 시뮬레이터 창을 크게 띄우고 보물찾기 게임을 즐겨보세요!
방향키로 움직여서 보물을 먹고 점수가 올라가면 성공입니다. 다 한 사람은 공유(Share) 버튼을 눌러 패들렛에 링크를 올려주세요.