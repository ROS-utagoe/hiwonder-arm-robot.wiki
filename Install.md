# Installation Notes

## Development Environment
- [ArmPi | Hiwonder](https://www.hiwonder.hk/collections/new-arrivals/products/hiwonder-armpi-raspberry-pi-4b-ai-vision-robotic-arm-python-program)
- Raspberry Pi 4 Model B
- Raspberry Pi OS with desktop

## Components
| Name | Picture |
|---|---|
| Arm Robot | <img src="fig/arm.jpg" width=200> |
| Raspberry Pi 4 |  |
| Raspberry Adapter |  |
| AC Adapter (7.5V/6A) | <img src="fig/ac-adaptor-7.5.jpg" width=200> |
| AC Adapter (USB-C) | <img src="fig/ac-adaptor-usb-c.jpg" width=200> |
| USB Camera | |
| USB Memory | |

# Installation
## Install OpenCV
```
sudo apt update
sudo apt upgrade
sudo pip install --upgrade pip

sudo apt install libavutil56 libcairo-gobject2 libgtk-3-0 libqtgui4 libpango-1.0-0 libqtcore4 libavcodec58 libcairo2 libswscale5 libtiff5 libqt4-test libatk1.0-0 libavformat58 libgdk-pixbuf2.0-0 libilmbase23 libjasper1 libopenexr23 libpangocairo-1.0-0 libwebp6 libatlas-base-dev

sudo pip3 install opencv-python==4.1.0.25
```

## Install Realsense SDK
See [Install Realsense](InstallRealsense)

