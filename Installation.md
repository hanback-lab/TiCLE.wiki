# 개발환경 구축

## Visual Studio Code

Visual Studio Code(VSCode) 란 MS에서 Electron 프레임워크를 기반으로 개발된 무료 프로그램으로으로 추가로 원하는 확장 기능을 설치해야 IDE로 사용 가능합니다. 윈도우를 비롯해 리눅스 Mac을 모두 지원하며 파이썬을 비롯해 다양한 언어와 부가 기능을 수 많은 확장 기능으로 지원합니다.

### VSCode 설치 및 세팅

TiCLE을 개발하기 위해선 다양한 Extension들을 설치해주어야 합니다. 한백전자에서는 이러한 불편함을 해소시키기 위해 Windows VSCode 및 여러 편리한 개발환경들을 자동으로 설정해주는 스크립트를 제공합니다. 설치하는 방법은 다음과 같습니다.

1. 위 링크에 접속한 후 배치파일들을 다운로드 받습니다.

2. 파일 탐색기를 열어 배치파일을 설치한 위치로 이동한 뒤, 탐색기 주소창에 'cmd' 라고 입력하여 명령 프롬프트 창을 띄웁니다.

![turnon_cmd](https://github.com/hanback-lab/TiCLE/blob/main/pictures/turnon_cmd.png)

<br>

3. 다음 명령어들을 순차적으로 실행합니다.

```
.\PrePkgInst.cmd
.\VSCodeInst.cmd
.\PostPkgInst.cmd
```

![pre](https://github.com/hanback-lab/TiCLE/blob/main/pictures/execute_pre.png)

![vscode inst](https://github.com/hanback-lab/TiCLE/blob/main/pictures/execute_vscodeinst.png)

![post](https://github.com/hanback-lab/TiCLE/blob/main/pictures/execute_post.png)

<br>

이 후, 파일 탐색기를 열어 다음 경로로 이동합니다.

```
C:\VSCode\
```

Code.exe 파일을 실행시켜 VSCode를 실행시킵니다.

## Raspberry Pi Pico 2 W

Raspberry Pi Pico 2 W란 라즈베리파이 재단에서 출시한 차세대 마이크로컨트롤러 보드입니다. 주변장치 제어를 위한 GPIO, PWM 등 기본 기능이 포함됨과 동시에, 2.4GHz 802.11n 무선 LAN 및 블루투스 5.2를 통해 스마트 프로젝트 개발에 있어 막강한 능력을 지니고 있습니다. Raspberry Pi Pico 2 W 보드는 RP2350 칩을 탑재하여 빠른 속도와 MicroPython을 기용함으로써 유연한 기능성을 가지고 있습니다.

자세한 칩 스펙은 다음 사이트를 참조해주세요.

[RP2350 스펙](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)

## upyboard

upyboard 파이썬 패키지는 TiCLE 장비의 Pico 보드를 편리하게 다루기 위하여 프로그램 업로드, 파일 시스템 관리, 프로그램 실행 등의 유용한 기능이 담긴 패키지입니다.  

### 설치
VSCode의 터미널을 열어 다음 명령어를 입력합니다.

```
pip install upyboard
```

### 환경설정 및 펌웨어 업로드

우선, VSCode 상에서 작업할 위치에 폴더를 엽니다.

<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/open_folder.png" width="50%"/>

<br>

장비와 PC간의 연결을 확인합니다. 그 후 터미널에 다음 명령어를 입력하여 장비에 연결된 시리얼 포트를 확인합니다.

```
upy scan
```

![upy_scan](https://github.com/hanback-lab/TiCLE/blob/main/pictures/upy_scan.png)

<br>

시리얼 포트를 확인하였다면 다음 명령어를 입력하여 현재 Workspace에 장비 Serial Port를 등록시킵니다.

```
upy -s <시리얼 포트> env
```

![upy_register](https://github.com/hanback-lab/TiCLE/blob/main/pictures/upy._register_env.png)

<br>

이 후, 다음 명령어를 입력하여 장비를 초기화 및 라이브러리들을 설치합니다.

```
upy init
```

![upy_init](https://github.com/hanback-lab/TiCLE/blob/main/pictures/upy_init.png)

초기화가 끝났다면 다음 명령어를 통해 파일 시스템을 확인해봅니다. 초기화가 잘 끝났다면 'lib' 라는 폴더가 Pico 안에 설치되어 있습니다.

```
upy ls
```
<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/upy_ls.png" width="25%" />

<br>


명령어 인자값으로 폴더명을 넣어준다면 해당 폴더 내에 파일들도 확인할 수 있습니다.

```
upy ls lib
```

<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/upy_ls_lib.png" width="25%" />

<br><br>

## Hello World!

다음은 micropython 프로그램을 작성하고 Pico에 업로드하는 실습입니다. 

먼저 간단한 프로그램을 작성합니다. VSCode 왼쪽 상단에 'New File' Icon을 눌러 새 파일을 생성한 다음, 'main.py' 라고 이름을 지정합니다.

<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/create_file.png" width="40%" />   
<br>
<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/create_file_set_name.png" width="40%" />
<br><br>


파일을 아래와 같이 작성합니다.

```python
for i in range(10):
    print("Hello World!", str(i))
```

<br>

다음 명령어로 프로그램을 업로드 합니다.

```
upy put main.py
```

<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/upy_put.png" width="25%" />

<br><br>

다음 명령어로 repl을 연 다음, Ctrl+D를 눌러 soft reset을 한 뒤, 프로그램 동작 결과를 확인합니다.

<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/upy_repl_and_run2.png" width="35%" />
