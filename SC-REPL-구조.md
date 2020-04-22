## AppManager

AppManager는 자신의 loop을 돌며 다음 규칙에 따라 Application을 관리합니다.

* stack 공간에 app instance 가 하나 이상 쌓여있습니다.
* stack의 가장 아래에는 항상 REPL app이 있습니다.
* stack의 가장 위에 있는 app instance가 foreground app이 됩니다.
* foreground app 은 자신의 loop을 매번 실행하게 됩니다.

***

## Application

* 다른 app에서 startApplication을 호출하여 새로운 instance를 만들어낼 수 있습니다.
* 자신이 foreground가 된다면 설정해둔 method가 실행됩니다.
* 만약 또 다른 app을 실행할 경우 foreground에서 가려진 동안 모든 함수 실행을 멈춥니다.

       ⚠️ instance 가 사라지는 것은 아닙니다. 그 app이 죽는다면 다시 복구됩니다.

## Application loop

Application은 기본 method를 정의해야하며, 새로 정의하지 않을 경우 default 함수가 수행됩니다.
* `onInit`은 처음 실행시 실행됩니다. 대체로 member를 초기화합니다.
* `onDestruct`은 해당 app이 destruct될 때 실행됩니다.
* `onChat`은 superuser가 채팅을 할 시 해당 채팅의 시작점을 input으로 하여 채팅 당 한 번 씩 실행됩니다.
 default behavior: AppCommand 목록을 살펴본 후 맞는 AppCommand가 있다면 실행합니다.
* `loop`은 해당 app이 foreground에 있는 동안 매 번 실행됩니다.
* `print`는 특정 요청받았을 시, EUDByteRW 인자를 받아 text를 출력해야합니다.
* `onResume`은 해당 app이 다른 app을 호출하였고, 그 호출한 app이 죽을 경우 한 번 실행됩니다.

### Order
매 frame마다 foreground app은 다음 method를 순차적으로 실행합니다. `loop`을 제외한 모든 method는 실행을 하지 않는 경우도 있습니다.
```
onResume - onInit - onChat - loop - onDestruct
```
> `onResume` 과 `onInit`은 한 프레임에 같이 실행되는 경우는 없습니다.


***

## Directory structure

```bash
screpl
├── repl
│   ├── core
│   │   │    (very basic objects)
│   │   ├── referencetable.py (ReferenceTable)
│   │   ├── pool.py (DbPool, VarPool)
│   │   ├── encoder.py (ReadName, ReadNumber, ReadString)
│   │   ├── eudbyterw.py (EUDByteRW)
│   │   │    
│   │   │    (app base)
│   │   ├── appmanager.py (AppManager)
│   │   ├── application.py (Application)
│   │   ├── appcommand.py (AppCommand)
│   │   ├── appmethod.py (AppMethod)
│   │   │
│   │   │    (basic apps)
│   │   ├── repl.py (REPL: Application)
│   │   ├── logger.py (Logger: Application)
│   │   ├── static.py (StaticApp: Application)
│   │   │
│   │   │    (supports logger.py)
│   │   └── iocheck.py (= decorator.py)
│   ├── utils (utility functions)
│   │   ├── conststring.py (ConstString, EPDConstString)
│   │   ├── debug.py (f_raiseError, f_raiseWarning)
│   │   ├── keycode.py (getKeyCode)
│   │   └── string.py (f_strlen, f_strcmp_ptrepd)
│   └── resources (more starcraft-ic things, needs much volume)
│       ├── encoder (argEncNumber, argEnc##)
│       └── table (starcraft things..)
└── apps (more app-like applications)
```