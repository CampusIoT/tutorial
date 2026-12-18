# Arduino Uno Q

Arduino Uno Q combines on the same board a Qualcomm Dragonwing™ QRB2210 MPU, a STM32U5 MCU and a Wifi/BLE module. Qualcomm Dragonwing™ QRB2210 MPU had 2 or 4 GB RAM and 16 GB or 32 GB eMMC.

* https://docs.arduino.cc/hardware/uno-q/
* https://docs.arduino.cc/tutorials/uno-q/user-manual/

## Pinout

![](https://docs.arduino.cc/static/c4c115ced208022ab43299bda7ea661e/eb6b8/Simple-pinout-ABX00162.png)


## Getting started

Install Arduino App Lab https://docs.arduino.cc/software/app-lab/

> For software update, you should activate time synchronization for avoiding certification expiration

```bash
timedatectl status
sudo systemctl enable --now systemd-timesyncd
sudo timedatectl  set-timezone Europe/Paris
timedatectl show-timesync
sudo systemctl restart systemd-timesyncd
```

## Inspiration(s)

Arduino Uno Q programs are composed of two programs :
* a Python script running on the MPU
* a C/C++ sketch running on the MCU

The script and the sketch can echange data thru a RPC framework called [Router bridge](https://docs.arduino.cc/tutorials/uno-q/routerbridge-multilanguage/).


> The repo from examples is [here](https://github.com/arduino/app-bricks-examples/tree/main/inspirational/)

### Blink LED


### Matrix drawing


### GPIO controlling

https://github.com/arduino/app-bricks-examples/tree/main/inspirational/platform_unoq/unoq-pin-toggle

### Accelerometer


### Detect objects using YOLO

![](images/yolo_traffic_jam.jpg)

### Detect objects using YOLO with your smartphone

### Mascot Jump Game

### Edge Impulse

Train your own model and run it on your Uno Q device

### Video Face Detector

https://github.com/arduino/app-bricks-examples/tree/main/inspirational/platform_unoq/video-face-detection

### Local Chabot (Edge AI Assistant)

https://docs.arduino.cc/tutorials/uno-q/llama-cpp/

https://github.com/arduino/app-bricks-examples/tree/main/inspirational/platform_unoq/edge-ai-assistant

Qwen3.5-0.8B : `mmap` a GGUF (GPT-Generated Unified Format) file


## References

* https://github.com/arduino/arduino-app-lab
* https://github.com/arduino/app-bricks-py


![](https://raw.githubusercontent.com/arduino/arduino-app-lab/refs/heads/main/docs/app-lab-screenshot.png)