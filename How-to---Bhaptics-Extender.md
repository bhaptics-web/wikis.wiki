## Table of Contents  
- Prerequisite
- Apis  
- How to: Win App 
- How to: Pi to Pc 
___

## Prerequisite
  - connect pi usb serial port to pc and power on
  - launch the win app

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
## How to: Win App (will prepare soon)
- App
![image](https://user-images.githubusercontent.com/16329817/127858008-585c65b5-7669-4036-8274-c2dcdcdf3f7e.png)

## How to: Pi to Pc (will prepare soon)  
- Connect to pi usb serial port to pc
![image](https://user-images.githubusercontent.com/16329817/127858026-36495e84-1308-450d-85ca-4fb1eaf6fc64.png)

- Check pi usb serial port is added on pc device manager
![image](https://user-images.githubusercontent.com/16329817/127858024-30152b4c-eb34-4645-8c25-4750abed95ab.png)