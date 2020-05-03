# SC-REPL BoundEditor Plugin
SC-REPL BoundEditor Plugin 은 게임 내에서 폭탄피하기를 만들고 직접 테스트해보고, Bridge Client와 조합하여 트리거까지 뽑아내 맵 완성까지 보조하는 플러그인이다.

## 바탕이 될 빈 맵 만들기

* SC-REPL은 인게임에서 폭탄 및 딜레이는 바꿀 수 있으나, 로케이션은 조작이 조금 불편할 수 있으며 지형은 조작이 불가능하다. 지형과 로케이션은 미리 만들어두는게 편하다.
* SCMDraft2를 이용하여 스타트 로케이션을 설치한다.
* 세력설정은 다음처럼 Random Start Location을 해제하고, 혼자서 플레이할 수 있게끔 컴퓨터 둘을 추가해둔다.
    ![force](https://user-images.githubusercontent.com/10972723/80910515-dbafc200-8d6a-11ea-9fe9-71708b83583a.PNG){: width="50%" height="50%"}

## SC-REPL 설정하고 실행하기
* SC-REPL 설치하기
* 

## 인게임에서 폭탄피하기 만들기
* 바탕 맵에 

## 트리거 추출하고 맵 완성시키기
* SC-REPL 설정시 bridge mode를 켜두었다면 Exporter App을 게임 내에서 작동시킬 수 있다.
* SC-REPL Bridge Client를 켠다.
* 만들어낸 폭피를 특정 라운드로 한정시키고 싶다면, `// EXTRA_CONDITION` 부분을 텍스트 찾아 바꾸기 기능을 이용하여 교체하면 된다.
