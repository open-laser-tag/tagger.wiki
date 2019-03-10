# from source
## with Arduino IDE
1. install [Arduino IDE](https://www.arduino.cc/en/Main/Software)
2. follow instructions for installing espressif boards: https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md
3. download tagger firmware source e.g. `git clone https://github.com/open-laser-tag/tagger.git`
4. change directory `cd tagger`
5. type `make` or `./update_git_hash.sh`
6. open tagger_firmware/tagger_firmware.ino in Arduino ide
7. Choose correct Port e.g. `/dev/ttyUSB0`
8. Choose board NodeMCU-32S
9. Press upload and wait until it tries to connect to ESP32
10. Press Button IO0 on ESP32 board

![Button IO0 on ESP32 board](https://raw.githubusercontent.com/wiki/open-laser-tag/tagger/nodemcu_esp32_buttonio0.jpg)

Done!

## with Visual Studio Code 
1. follow steps 1. to 5. from Arduino IDE
2. install [VScode](https://code.visualstudio.com/)
3. install Arduino extension [vscode-arduino](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.vscode-arduino)
4. open folder tagger_firmware in vscode
5. choose file tagger_firmware.ino
6. follow steps 7. to 10. from Arduino IDE, but in vscode

Done!

# with release binary
Dependencies:
* [esptool.py](https://github.com/espressif/esptool)

1. Download newest .bin file from [releases](https://github.com/open-laser-tag/tagger/releases/).
2. Flash ESP with ``