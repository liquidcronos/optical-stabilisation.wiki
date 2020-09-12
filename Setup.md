Diese Seite beschreibt das Softwareseitige Setup der Steuereinheit und des Raspberry pi-

## Pixhawk Setup
Die UAV wurde mit Hilfe von [QGroundControl](https://docs.qgroundcontrol.com/en/) konfiguriert.
### Firmware
Unter dem Reiter **Firmware** im **Vehicle Setup Interface** wurde die Arducopter Firmware
auf den Pixhawk Flight Controller gespielt.

### Airframe Auswahl
Unter dem Reiter **Airframe** werden folgende Einstellungen vorgenommen:
[frame_setup](https://github.com/liquidcronos/optical-stabilisation/blob/master/pictures/frame-setup.png)

### Radio Setup
Die Auswahl der Flightmodie sowie die Kontrolle des Hexakopters erfolgt mithilfe einer [Graupner mx 20](https://www.graupner.de/mediaroot/files/33124_mx20_HoTT_1_Web_DE.pdf)die der Pixhawk über den GR 16 Radio Empfänger anspricht (Siehe Kapitel [Hardware Aufbau](https://github.com/liquidcronos/optical-stabilisation/wiki/Hardware-Aufbau)).
Hierbei folge man zunächst einfach den Aufforderungen des **Calibrate** Dialogs.

Die momentane Konfiguration ist mit Aufklebern auf der Fernbedienung markiert:
[fern_1](https://github.com/liquidcronos/optical-stabilisation/blob/master/pictures/fern_1.jpeg)
[fern_2](https://github.com/liquidcronos/optical-stabilisation/blob/master/pictures/fern_2.jpeg)