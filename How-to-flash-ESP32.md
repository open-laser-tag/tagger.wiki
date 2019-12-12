# from source
## with Arduino IDE
1. install [Arduino IDE](https://www.arduino.cc/en/Main/Software)
2. follow instructions for installing espressif boards: https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md
3. download tagger firmware source e.g. `git clone https://github.com/open-laser-tag/tagger.git`
4. change directory `cd tagger`
5. type `make` or `./update_git_hash.sh`
6. open tagger_firmware/tagger_firmware.ino in Arduino ide
7. connect ESP32 with USB to your computer
8. Choose correct Port e.g. `/dev/ttyUSB0`
9. Choose board ESP32 Dev Module
10. Press upload and wait until it tries to connect to ESP32
11. Press Button IO0 on ESP32 board

![Button IO0 on ESP32 board](https://raw.githubusercontent.com/wiki/open-laser-tag/tagger/nodemcu_esp32_buttonio0.jpg)

Done!

## with Visual Studio Code 
1. follow steps 1. to 5. from Arduino IDE
2. install [VScode](https://code.visualstudio.com/)
3. install Arduino extension [vscode-arduino](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.vscode-arduino)
4. open folder tagger_firmware in vscode
5. choose file tagger_firmware.ino
6. follow steps 7. to 11. from Arduino IDE, but in vscode

Done!

# with release binary
1. install [esptool.py](https://github.com/espressif/esptool) with their instructions
2. Download both .bin files from newest [release](https://github.com/open-laser-tag/tagger/releases/).
3. Flash ESP with `esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash 0x10000 tagger_firmware.ino.bin 0x8000 tagger_firmware.ino.partitions.bin` (+ press Button IO0)

Done!