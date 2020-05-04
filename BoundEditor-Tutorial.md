# SC-REPL BoundEditor Plugin
SC-REPL BoundEditor Plugin 은 게임 내에서 폭탄피하기를 만들고 직접 테스트해보고, Bridge Client와 조합하여 트리거까지 뽑아내 맵 완성까지 보조하는 플러그인이다.

## 준비물
* SCMDraft2 EUD 지원버전(trigedit에서 MemoryAddr를 지원하는 버전).
    * 마지막 추출단계에서 eud터보기능을 쓰지 않을 것이라면, eud를 지원하는 버전일 필요는 없다.

## 바탕이 될 빈 맵 만들기
* 참고 [영상](https://youtu.be/2jkVFT1eK1M)
* SC-REPL은 인게임에서 폭탄 및 딜레이는 자유로이 조정할 수 있다. 로케이션은 조작이 가능하긴 하지만 조금 불편할 수 있으며 지형은 조작이 불가능하다. 지형과 로케이션을 미리 손봐둔다.
* SCMDraft2를 이용하여 스타트 로케이션을 설치한다.
* 세력설정에서는 다음처럼 Random Start Location을 해제하고, 혼자서 플레이할 수 있게끔 컴퓨터 둘을 추가해둔다.

    <img src="https://user-images.githubusercontent.com/10972723/80910515-dbafc200-8d6a-11ea-9fe9-71708b83583a.PNG" width="50%">

## SC-REPL 설정하고 실행하기
* 참고 [영상](https://youtu.be/z6-5QXkmf8I)
* SC-REPL 설치하기
* [edd 작성법](https://github.com/mighty1231/screpl/wiki/How-to-write-edd-file)을 참고하여 edd파일을 작성한다. `plugins` 옵션에 `boundedit`을 포함시키고, `bridge_mode: on` 옵션도 추가해준다.
* euddraft으로 실행시킨다.

## 인게임에서 폭탄피하기 만들기
* 참고 [영상1](https://youtu.be/gIZiUK0rrIE) [영상2](https://youtu.be/3fQ46-lp9Y8)
* euddraft를 통해 변환된 맵을 게임에서 실행시킨다.
* 바탕 맵에 터보트리거를 넣어두지 않았다면 채팅으로 `delay(0)`또는 `delay(1)`을 입력하여 터보트리거를 작동시킨다.
* 채팅으로 `bound()`를 입력하여 BoundEditor Manager를 작동시킨다.
* Pattern App을 이용하여 패턴을 만든다.

## App들
BoundEditor plugin은 Manager, Option, Pattern, Detail, TestMode, Exporter 총 6개 앱으로 구성되어있다.
### Manager
BoundEditor의 다른 앱을 켤 수 있는 메인 앱이다.
```
Bound Editor Manager
LCTRL + O: Option
LCTRL + P: Pattern
LCTRL + T: Test
LCTRL + E: Exporter
Chat maphack() to turn on maphack
Press DELETE key to remove selected units
```
* `ctrl`키와 조합하여 다른 앱을 작동시킬 수 있다.
* `maphack()`을 입력시 맵 전역에 Map Revealer를 설치한다.
* 게임 내에서 방해가 되는 물체를 클릭 후 `delete`키를 이용하여 삭제할 수 있다.
* manager 앱을 esc를 눌러 껐다가 켜도 여러분의 패턴은 사라지지 않는다.

### Option
세부 옵션을 조정할 수 있는 앱이다.
```
BoundEditor Options
Effect player: P8
Effect unit 1/2/3: Zerg Scourge, Zerg Overlord, Terran Battlecruiser
Obstacle unit: Psi Emitter
Runner force: Force1
Runner unit: Zerg Zergling
Start location: location
On obstacle be created, runner be killed/removed/alive
On obstacle be destructed, kill/remove it
```
* F7, F8키를 이용하여 항목을 이동 후 Insert키를 눌러 각 항목을 조정할 수 있다.
* 아래 두 옵션은 방해물을 만들고 삭제하는 매크로 삽입시 저글링이 어떻게 되어야하는지를 설정할 수 있다.

### Pattern
패턴을 생성하는 앱이다.
```
Bound Editor - PATTERN MODE
[<<(Q)] [<(W)] {focused_pattern_id}/{p_count} [>(E)] [>>(R)]
Append(A), Insert(I), Delete(D), Test(T)
Wait Value(,.): 1

Total {num_actions} actions, press 'P' to detailed action editor
Mode(M): Bomb, Obstacle, ObstacleDestruct
LClick to select location, press 'N' to confirm
Chosen location
```
* 패턴은 50개까지 만들 수 있으며, 각 패턴은 1000개의 액션을 담을 수 있다.
* 좌클릭을 통해 로케이션을 조정한 후 N버튼을 눌러 지정된 Macro에 맞게 액션을 삽입한다.
* 액션은 바이트로 인코딩된 형태로 저장되므로, 이후 Option을 조정해도 이전에 기록된 액션은 수정되지 않는다.
* 잘못된 액션이 들어간 것 같다면 P를 눌러 액션을 삭제할 수 있는 Detail 앱을 실행한다.

### TestMode
테스트할 수 있는 앱이다.
```
Bound Editor Test Mode
Press 'R' to reset, press 'ESC' to end test
Timer = 1
Observed trigger delay = 1
Set trigger delay mode (T): eudturbo turbo no turbo
```
* 시작지점으로 설정된 로케이션에 유저의 유닛을 계속 생성한다.
* R키를 눌러 패턴 처음으로 돌아갈 수 있다.
* 트리거 딜레이를 게임내에서 조정할 수 있는데, 다른 환경에 따라 해당 설정이 적용되지 않는 경우가 있다. 예를들어 맵에 미리 터보트리거를 삽입한 경우이다.
* REPL 메인화면으로 돌아가 `delay` 명령을 통해서도 딜레이 조정이 가능하다.

### Exporter
Bridge Client에게 만든 트리거를 송신하는 앱이다.
```
Bound Editor - Exporter (Bridge Client required)
Death Unit used as timer (U) - {Cave}
Turbo mode (T) - eudturbo, turbo, nothing

Press CTRL+Y to EXPORT
```
* Bridge mode가 켜져있어야 실행할 수 있는 앱이다.
* 추출시 기본적으로 Option 앱의 설정을 따르며, 트리거를 만들기 위해 터보여부와 타이머로 사용할 데스유닛을 설정한다.
* Wait트리거 형태의 폭탄피하기가 아닌, death값을 이용한 트리거를 생산한다.

## 트리거 추출하고 맵 완성시키기
* 참고 [영상](https://youtu.be/QA8tfB5lng8)
* SC-REPL 설정시 bridge mode를 켜두었다면 Exporter App을 게임 내에서 작동시킬 수 있다.
* SC-REPL Bridge Client를 켜고, Exporter에서 `CTRL+Y`를 누른다.
* 만들어낸 폭피를 특정 라운드로 한정시키고 싶다면, `// EXTRA_CONDITION` 부분을 텍스트 찾아 바꾸기 기능을 이용하여 해당 부분을 원하는 조건부로 교체하면 된다.
