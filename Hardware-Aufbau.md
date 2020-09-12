Diese Seite beschäftigt sich mit dem Anschluss der einzelnen Steuergeräte, hier wird nicht auf die Verschraubung der Arme oder des unteren Käfigs eingegangen.
Eine Übersicht über die einzelnen im folgenden besprochenen Bauteile und ihre Position bietet:
![aufbau](https://github.com/liquidcronos/optical-stabilisation/blob/master/pictures/aufbau.png)

### Anschluss des ESC an die Motoren
Die ESC (Electronic Speed Controll) ist in der Mitte des "Flamewheels" (Name des Drohnenkörpers) auf Gummiestüzten geschraubt.
Da werden Löcher in die untere Platte gebohrt. Jeder der Ports wird entsprechend des Folgenden Diagramms mit dem entsprechenden Motor verbunden.
![ESC Connection](https://github.com/liquidcronos/optical-stabilisation/blob/master/pictures/esc_connect.png)

### Anschluss des Pixhawk
Bevor die Drone in Betrieb genommen werden kann, muss der mitgelieferte **Hardware Safety Switch** mit dem GPS1 Port des Pixhawk verbunden werden, außerdem muss der Powerbrick an den POWER1 Port angeschlossen werden.
Optional kann auch der Buzzer per USB Port angeschlossen werden.
Der Anschluss der restlichen Komponenten ist der folgenden Abbildung zu entnehmen.
![Pixhawk Connections](https://github.com/liquidcronos/optical-stabilisation/blob/master/pictures/pixhawk-con.png).

### Anschluss des Raspberry Pi
Der Raspberry Pi wird von der selben Batterie gespeist mit der auch der Pixhawk betrieben wird.
Um dies zu ermöglichen muss das StromPi 2 Modul auf dem Raspberry Pi installiert werden. Um das Modul in den korrekten Modus zu bringen, folgt man der oben Anleitung auf [joy-it.net](http://downloads.joy-it.net/send/37-strompi-2/91-strompi-2-anleitung).
