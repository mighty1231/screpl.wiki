# Bridge Client
SC-REPL과 외부와의 통신을 돕는 보조 프로그램

여기서 '외부'의 장점은 대표적으로 복사 및 붙여넣기가 가능하다는 점이다.

## Feature
* 외부에서 foreground app에 command를 넣는 기능
* 현재 display중인 text를 외부로 가져오는 기능
* Logger에 로그되는 모든 log를 외부로 가져오는 기능
* foreground app에서 output을 직접 밖으로 보내는 기능 (아직 일부만이 구현)

## Prerequisite
euddraft project file(\*.edd) 를 고쳐 옵션 `bridge_mode: on`을 추가한 뒤 컴파일한다.

```
[prepl.py]
superuser: ...
plugins: ...
bridge_mode: on
```
* `bridge_mode: blind`도 가능하다. 이는 `wiki/blind` 항목에서 자세히 살펴볼 수 있다.
* `bridge_mode`의 default 값은 `off`이다. 
