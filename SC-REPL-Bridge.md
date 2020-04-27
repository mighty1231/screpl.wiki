# Bridge
스타크래프트는 게임 클라이언트 내부에서는 여러가지 제한이 있다. 대표적으로 복사 및 붙여넣기가 불가능하다. 그래서 SC-REPL과 보다 더 쉽게 상호작용하기 위하여 외부 별도 GUI 프로그램으로 인게임 내와 상호작용할 수 있게 돕는 기능을 만들었다.

## SC-REPL Bridge Client
SC-REPL과 외부와의 통신을 돕는 보조 GUI 프로그램

## Feature
* 외부에서 foreground app에 command를 넣는 기능
* 현재 display중인 text를 외부로 가져오는 기능
* Logger에 로그되는 모든 log를 외부로 가져오는 기능
* foreground app에서 output을 직접 밖으로 보내는 기능 (아직 기능 일부만이 구현되어있다.)

## Prerequisite
* euddraft project file(\*.edd) 를 고쳐 옵션 `bridge_mode: on`을 추가한 뒤 컴파일한다.

```
[prepl.py]
superuser: ...
plugins: ...
bridge_mode: on
```

* 스타크래프트는 32-bit 버전으로 실행하여야 한다.

## Screenshot
![SC-REPL Bridge Client](https://user-images.githubusercontent.com/10972723/80365420-85ea9e00-88c2-11ea-91aa-72c48cfff740.PNG)


