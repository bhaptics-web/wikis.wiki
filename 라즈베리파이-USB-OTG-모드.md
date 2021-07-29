## Intro. 
  기존에 [usb to Uart 변환케이블](https://www.eleparts.co.kr/EPXHLTMR)을 이용한 시리얼 통신 대신에 usb c 케이블 연결을 이용한 시리얼 통신이 가능한지를 확인해보자.

## Table of contents
* todo
* todo
  * todo

### 설정
1. config.txt 파일 수정  
  ```nano /Volumes/boot/config.txt```.  
   
    가장 아래에 다음의 코드를 추가하자  
    ```dtoverlay=dwc2```

2. cmdline.txt 파일 수정  
  ```nano /Volumes/boot/cmdline.txt```. 

    rootwait 다음에 아래의 코드를 추가하자  
    ```modules-load=dwc2,g_serial```. 
### 연결
1. 파이에 Usb type C 를 연결하고 터미널에서 ping 테스트를 하자  
  ```ping raspberrypi.local```.   

    ![Image of ping test](https://user-images.githubusercontent.com/16329817/125916199-a9fa73a2-350a-4889-a464-68585c659a07.png). 

2. ssh 를 통해서 연결하자. 과정중에 키가 등록이 안되어 있다면 yes 를 눌러주면된다. 기본 패스워드는 *raspberry* 이다
   ```ssh pi@raspberrypi.local```

3. usb0 네트워크 인터페이스가 있는지 확인  
   ```ifconfig -a``` 


### References. 
- [SSH INTO PI ZERO OVER USB (7 STEPS)](https://desertbot.io/blog/ssh-into-pi-zero-over-usb). 
- [Howto: ethernet gadget on Pi4B USB C](https://www.raspberrypi.org/forums/viewtopic.php?t=245810)