# Variable Module

SC-REPL의 내장된 module 중 하나인 variable module은 인게임에서 variable 변화를 실시간으로 알려준다.

## 진입점
* REPL 창에서 `var()` 을 입력하면 VariableApp이 실행된다.

## VariableApp
플레이어별 각종 자원 및 variable들의 값을 확인할 수 있다.
* BaseMap이 `Accumulate`조건을 사용했을 경우 해당 경우에 맞는 자원을 보여준다.
* BaseMap이 `Deaths`나 `SetDeaths`를 이용했을 경우 해당 death 값을 보여준다.
* `from repl.apps.variable import watchVariable` 을 통하여 등록된 `EUDVariable`들의 값을 보여준다.

       "from repl import watchVariable" 이 되도록 수정할 예정이다.
* F7, F8키를 통해 페이지를 옮긴다
* `ESC`키를 눌러 종료한다.