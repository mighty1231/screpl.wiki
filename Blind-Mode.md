# Blind Mode
SC-REPL의 모든 text UI를 SC-REPL Bridge Client로 넘기는 mode이다.

## Feature
* SC-REPL Bridge Client은 게임 내 text를 보는 기능이 제공된다. 그런데 `blind mode`가 켜져있다면 SC-REPL의 text UI는 인게임에서 볼 수 없고, SC-REPL Bridge Client로는 볼 수 있게 된다.

## Prerequisite
* SC-REPL Bridge Client가 필요하다.
* `prepl.py`의 옵션으로 `bridge_mode:on` 이나 `bridge_mode:blind`를 설정한다.
* `bridge_mode:on`으로 해놓았다면, 처음엔 `blind mode`가 꺼져있다. 이후 REPL에서 `blind()` 커맨드 입력으로 해당 기능을 켤 수 있고, 또 입력시 꺼진다.
* `bridge_mode:blind`라면 처음부터 `blind mode`가 켜져있다. 이 때 마찬가지로 `blind()` 커맨드 입력으로 해당 기능을 끌 수 있고, 다시 입력시 켜진다.

## Screenshot
![blind mode](https://user-images.githubusercontent.com/10972723/80367070-60ab5f00-88c5-11ea-9793-eaae8106d193.PNG)

## 참고
* `blind mode`가 활성화된다면 text UI만 모두 넘어갈 뿐, 커맨드 입력이 인게임에서 불가능한 것은 아니다.
