# Location Plugin

Location plugin은 인게임에서 location 관련 디버깅을 도와준다. LocationManagerApp 과 LocationEditorApp 두 app으로 구성되어있다.

## 진입점
* REPL 창에서 `location()` 을 입력하면 LocationManagerApp이 실행된다.

## LocationManagerApp
여러 location을 살펴볼 수 있다.

* `F7`, `F8` 키를 통해 location을 포커싱한다.
* `toggle_cv()`커맨드를 통해 포커싱한 location으로 화면이 움직이는 옵션을 켜거나 끌 수 있다.
* `E`키를 누르면 포커싱된 location을 기준으로 하여 LocationEditorApp을 실행할 수 있다.
* `ESC`키를 눌러 끈다

## LocationEditorApp
특정 location의 세부사항을 수정할 수 있다.

* `H`키를 꾹 누르는 동안 grab 모드가 되어 로케이션을 옮길 수 있다.
* 프레임 사이 `MoveLocation`등으로 해당 location 위치가 수정되었을 경우 grab 모드는 즉시 해제된다.
* `ESC`키를 눌러 끈다

## 참고
* :warning: 현재는 멀티게임에 적용할 수 없다. superuser만 방이 갈라지게 된다.

       Scanner Sweep을 생성하는 것으로 location의 위치를 표현한다.
       비공유자원인 키인식을 통하여 공유자원의 값을 바꾸므로 방이 갈라지게된다.
