# TiCLE API

TiCLE 라이브러리란 TiCLE 장비 및 주로 사용하는 주변장치들에 대한 제어를 손쉽게 해줄 수 있는 기본 제공 라이브러리입니다. TiCLE 초기화를 진행시켜주었다면 자동으로 설치됩니다.   
다음 파이썬 구문을 통해 라이브러리를 포함시킬 수 있습니다.

```python
import ticle
```

## MicroPython

TiCLE 보드는 Raspberry Pi 공식 micropython 펌웨어를 커스터마이징한 펌웨어가 내장되어 있기에, 일반적인 Micropython 문법 및 패키지를 사용하여도 완벽하게 호환되어 사용할 수 있습니다.

자세한 Micropython 문법에 대해선 아래 링크를 참조해주세요.

https://docs.micropython.org/en/latest/rp2/quickref.html

## examples

아래 문서들은 TiCLE API의 기본 사용 방법 및 간단한 예제만 작성하였습니다. 좀 더 자세한 예제는 아래 링크에서 확인하실 수 있습니다.

https://github.com/hanback-lab/TiCLE/tree/main/examples/

## help

Python REPL 상에서 help() 함수를 실행시키어 라이브러리의 설명을 확인해볼 수 있습니다.

```
upy repl
```

```
>>> import ticle
>>> help(ticle)
```

## WS2812 제어

WS2812 모듈은 대표적인 NeoPixel 장치입니다. 하나의 신호선을 통해 다수의 RGB LED를 편리하게 조작할 수 있다는 장점을 가지고 있습니다.

### 결선

WS2812 모듈의 빨간선은 5V, 검정선은 GND, 노란선은 GP07 번에 연결합니다.

### 프로그래밍

TiCLE에서 WS2812 모듈은 ticle 라이브러리에 PixelLed 클래스를 사용하여 제어합니다.

다음은 전체 LED 모듈에 빨간 불이 켜지게 끔 하는 예제입니다. VSCode 상에서 새 파일을 생성한 뒤 아래와 같이 작성 후 저장합니다.

```python
import ticle
pl = ticle.PixelLed(7, 10)

pl.on(pl.RED)
```

VSCode 상에 터미널로 이동하여 아래와 같이 명령어를 입력하면, 전체 모듈에 빨간 불이 켜진 것을 확인할 수 있습니다.

```
upy run <저장한 파일>.py
```

다음은 전체 LED 모듈을 각각 개별적인 조도 값을 제어할 수 있게 하는 예제입니다.

```python
import ticle
pl = ticle.PixelLed(7, 10)   # Pin 번호, 총 개수

for i in range(10):
    pl[i] = (i*20, 20, 20)
pl.update()
```

## Servo Motor 제어

Servo Motor란 기본적인 모터와 다르게 모터의 방향을 원하는 각도로 조정할 수 있는 모터입니다.

### 결선

모터의 빨간 선을 5V, 갈색 선을 GND, 노란 선을 GP06번에 연결합니다.

### 프로그래밍

TiCLE에서 Servo Motor 모듈은 ticle 라이브러리에 ServoMotor 클래스를 사용하여 제어합니다.

다음은 모터의 각도를 30도로 회전하는 코드입니다. VSCode 상에서 새 파일을 생성한 뒤 아래와 같이 작성 후 저장합니다.

```python
import ticle
sm = ticle.ServoMotor(6, 50)  # Pin 번호, Frequency

sm.angle(30)
```

VSCode 상에 터미널로 이동하여 아래와 같이 명령어를 입력하면, 모터가 30도로 회전한 것을 확인할 수 있습니다.

```
upy run <저장한 파일>.py
```

## TiCLE 내장 RGB LED 제어

<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/ticle_rgb_led.png" width=25%>

위 사진처럼 TiCLE 우측 중단에 RGB LED가 설치되어 있고, Raspberry Pi Pico 보드의 GP0번에 연결되어 있습니다. 위에서 사용했던 `ticle.PixelLed` 를 활용하여 이 RGB LED를 제어합니다.

### 프로그래밍

다음은 RGB LED의 색상이 서서히 변하게 끔 하는 코드입니다.

```python
import ticle
import utime
pl = ticle.PixelLed(0, 1)

for i in range(255):
    pl.on((i,0,0))
    utime.sleep_ms(10)
for i in range(255):
    pl.on((255-i,i,0))
    utime.sleep_ms(10)
for i in range(255):
    pl.on((0,255-i,i))
    utime.sleep_ms(10)
```

## TiCLE 내장 Switch 제어

<img src="https://github.com/hanback-lab/TiCLE/blob/main/pictures/ticle_sw.png" width=25%>

위 사진처럼 TiCLE 우측 중단에 Switch가 설치되어 있고, Raspberry Pi Pico 보드의 GP2번에 연결되어 있습니다. `machine.Pin` 을 사용하여 Switch의 입력을 받아봅니다.

### 프로그래밍

다음은 Switch의 입력을 확인하고 Switch가 눌려졌을 시 'pressed' 라는 문구가 표시됩니다. 

```python
import machine
import utime

p = machine.Pin(2, machine.Pin.IN, machine.Pin.PULL_DOWN)

while True:
    if p.value() == 1:
        print("You pressed")
        utime.sleep(0.3)
```