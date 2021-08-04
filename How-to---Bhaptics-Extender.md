## Table of Contents  
- How to: Setup Guide
- Apis  

### Setup Guide

![image](https://user-images.githubusercontent.com/1837913/128129586-bea59aa2-7bab-4f57-8d89-72dabcb47d61.png)

#### 1. Plug in the power source  from raspberry pi

#### 2. Plugin raspberry pi's blue USB port to the PC.
You can check your Com port from the device manager.

![image](https://user-images.githubusercontent.com/1837913/128110790-070a0505-63b4-4387-b4b8-9d063be7f0aa.png)

#### 3. Run the driver program (bhaptics-pi-driver.exe)
* You can download the file [here](https://github.com/bhaptics/bhaptics-player-windows/releases/download/v1.7.1/bhaptics-pi-driver0.5.zip)
* bHaptics Player should be running at this point

![image](https://user-images.githubusercontent.com/1837913/128111646-ea6a3283-429e-4bf3-a259-265c7916421f.png)



## Apis 
### 1. Getting device list
* Request(Example)
```
http://localhost:15889/v1/api/devices
```
* Response(Example)
```
[
    {
        "enabled": true,
        "status": true,
        "comPort": "COM7",
        "devices": [
            {
                "id": 0,
                "paired": true,
                "connected": "Connected",
                "name": "Tactosy2_V1.02",
                "battery": 76,
                "positionType": "ForearmL"
            },
            {
                "id": 1,
                "paired": true,
                "connected": "Connected",
                "name": "TactosyH_V1.02",
                "battery": 99,
                "positionType": "HandL"
            }
        ]
    }
]

```

### 2. Disable/Enable ComPort

* Request(Example)
```
http://localhost:15889/v1/api/enable?com_port=COM7

http://localhost:15889/v1/api/disable?com_port=COM7
```


### 3. Pair / Unpair
* Request(Example)
```
http://localhost:15889/v1/api/pair?com_port=COM7&device_id=0

http://localhost:15889/v1/api/unpair?com_port=COM7&device_id=0
```

### 4. Ping

* Request(Example)
```
http://localhost:15889/v1/api/ping?com_port=COM7&device_id=0
```
### 5. TogglePosition

* Request(Example)
```
http://localhost:15889/v1/api/position?com_port=COM7&device_id=0
```

