**ACHTUNG**: Für die Reparatur werden grundlegende Kenntnisse im Umgang mit elektronischen Baugruppen vorausgesetzt! Ich gehe hier nicht bis aufs kleinste Detail in jeden Arbeitsschritt ein.

-------

## Wenn die Magnetschalter nicht mehr aktiviert werden können, kann dies zweierlei Gründe haben:
- Der Magnetschalter selbst ist defekt
- Die Ansteuerung für den Magnetschalter ist defekt

Die Magnetschalter selbst können ganz einfach überprüft werden, indem du sie von der Steuerplatine der Kittyflap absteckst und an die Kontakte des Magnetschalters eine Spannung von +12V DC anlegst (das verwendete Netzteil sollte mindestens 1A liefern können). Zieht der Riegel vom Magneten an, ist er der Magnetschalter nicht defekt. Der Fehler liegt also wohl an der Ansteuerung des Magnetschalters.

#### Die Ansteuerung ist bei der Kittyflap über die GPIO Pins des Raspberry Pi CM4 gelöst. Kontrolliere in einem ersten Schritt, ob diese noch intakt sind:
1. Stoppe Kittyhack und ggf. Kwork (falls du auf deiner Kittyflap noch die originale Software verwendest)
```bash
systemctl stop kittyhack
systemctl stop kwork
```

2. GPIOs vorbereiten
```bash
sudo /root/setup/commands/gpioConfig.sh
```

#### Nun kannst du über die folgenden Befehle die Magnetschalter manuell steuern:
##### MagLock1 (Außenseite)
  ```bash
  sudo /root/setup/commands/magLock.sh 1
  ```
##### MagLock2 (Innenseite)
  ```bash
  sudo /root/setup/commands/magLock.sh 2
  ```
Dabei wird jeweils nur ein Magnet aktiviert. Falls der andere Magnet noch aktiv war, wird er durch den jeweiligen Befehl automatisch zurückgesetzt.  
##### Zum zurücksetzen beider Magnete den folgenden Befehl ausführen:
  ```bash
  sudo /root/setup/commands/magLock.sh 3
  ```

Wenn sich hier nichts bewegt oder die Magnetschalter nur zucken, ist die Ansteuerung defekt. Prüfe nun mit einem Multimeter, ob sich durch das Schalten der Magnete über die Kommandos oben die Spannung an den folgenden Messpunkten (gegen Masse von der Versorgungsspannung) ändert:

<table>
<tr><b>MagLock1:</b></tr>
<tr>
<td width="50%">
<a target="_blank" href="https://github.com/user-attachments/assets/c638549a-b7e1-426b-88f5-84d1ab0c3c1a"><img src="https://github.com/user-attachments/assets/c638549a-b7e1-426b-88f5-84d1ab0c3c1a" width="400" border="10"/></a>
</td>
<td width="50%">
<a target="_blank" href="https://github.com/user-attachments/assets/665f0dbb-b576-4fb8-be6e-ea0384da87c1"><img src="https://github.com/user-attachments/assets/665f0dbb-b576-4fb8-be6e-ea0384da87c1" width="400" border="10"/></a>
</td>
</tr>
</table>

> Hinweis: MagLock1 müsstest du natürlich von der anderen Seite des PCB kontaktieren. An der Stelle im Foto ist normalerweise ja der Raspberry Pi aufgesteckt.

<table>
<tr><b>MagLock2:</b></tr>
<tr>
<td width="50%">
<a target="_blank" href="https://github.com/user-attachments/assets/cb739f17-9efc-49ea-9b79-e61e9d4a5fc5"><img src="https://github.com/user-attachments/assets/cb739f17-9efc-49ea-9b79-e61e9d4a5fc5" width="400" border="10"/></a>
</td>
<td width="50%">
<a target="_blank" href="https://github.com/user-attachments/assets/9cc60e24-2ba8-4963-94d7-d4d9b7024e23"><img src="https://github.com/user-attachments/assets/9cc60e24-2ba8-4963-94d7-d4d9b7024e23" width="400" border="10"/></a>
</td>
</tr>
</table>

<table>
<tr><b>Beide MagLocks in einem Bild:</b></tr>
<tr>
<td width="100%">
<a target="_blank" href="https://github.com/user-attachments/assets/3c857b46-fef8-416d-8e48-b3132c2b2ab1"><img src="https://github.com/user-attachments/assets/3c857b46-fef8-416d-8e48-b3132c2b2ab1" width="400" border="10"/></a>
</td>
</tr>
</table>

Wenn die Spannung zwischen 0V (Magnetschalter deaktiviert) und +3.3V (Magnetschalter aktiviert) umschaltet, dann kannst du über diese Signale eine externe Schaltung ansteuern.

## Externe Schaltung für Ansteuerung der Magnete:

### Benötigtes Material:
- 2x 3.3V Relais Board (z.B. [diese hier](https://www.amazon.de/dp/B0CYL5RH9W))
- 1x Einstellbarer DC-DC Step Down Regler (z.B. [AzDelivery LM2596S](https://www.amazon.de/dp/B07YWLCTLK))  
  **ACHTUNG:** Bitte hier nicht einen der vielen Schrott-Regler verwenden, die es zuhauf auf Amazon gibt! Diese verkraften zu 99% den nötigen Strom nicht und werden früher oder später abrauchen!
- Kabel ([Diese hier](https://www.amazon.de/dp/B01EV70C78) sind recht praktisch. Es geht aber auch alles andere, was du noch so im Keller liegen hast)
- Lötkolben, Lötzinn
- Multimeter
- Optional: Labornetzteil

### Vorbereitung
Zuerst solltest du natürlich die Kittyflap komplett stromlos schalten.  
Den [Step Down](https://www.amazon.de/dp/B07YWLCTLK) Regler auf genau 3.3V Ausgansspannung einstellen. Dazu auf der Eingangsseite entweder über ein Labornetzteil mit +12V versorgen oder alternativ mit dem Schaltnetzteil der Kittyflap entsprechend verdrahten - dieses liefert ebenfalls 12V.  
Dann die Spannung der Ausgangsseite mit einem Multimeter beobachten und den Regler über das Poti (siehe Bild) auf 3.3V einstellen.  
Dieser Regler stellt die Versorgungsspannung für die Relais-Module bereit.
> ⚠️ **WICHTIG:** Die GPIO Pins liefern zwar ebenfalls eine Spannung von 3.3V, können aber nur einen sehr kleinen Strom treiben. Dieser würde niemals für die Versorgung der Relais-Boards ausreichen! Die GPIO Ausgänge wären sofort hinüber, wenn du das versuchen würdest. Daher der kleine Umweg über den separaten 3.3V Regler hier.

<table>
<tr>
<td width="50%">
<a target="_blank" href="https://github.com/user-attachments/assets/c4918d28-7f2b-41bd-815c-ddd20f17d1ef"><img src="https://github.com/user-attachments/assets/c4918d28-7f2b-41bd-815c-ddd20f17d1ef" width="400" border="10"/></a>
</td>
<td width="50%">
<a target="_blank" href="https://github.com/user-attachments/assets/a7162a0b-8739-4515-9896-c214f037f2b8"><img src="https://github.com/user-attachments/assets/a7162a0b-8739-4515-9896-c214f037f2b8" width="400" border="10"/></a>
</td>
</tr>
</table>

### Der Umbau

#### 1. Step Down Regler Versorgungsspannung
<table>
<tr><b>Die Eingangsseite Step Down Regler mit den +12V von der DC Hohlstecker-Buchse versorgen:</b></tr>
<tr>
<td width="100%">
<a target="_blank" href="https://github.com/user-attachments/assets/cea5ea12-ffe3-4eef-8f1f-1e52834590d6"><img src="https://github.com/user-attachments/assets/cea5ea12-ffe3-4eef-8f1f-1e52834590d6" width="400" border="10"/></a>
</td>
</tr>
</table>

#### 2. Anschlussschema

Nach folgendem Schema die Baugruppen verdrahten. Entweder du nimmst dir wie ich eine kleine Lochrasterplatine zur Hilfe (siehe Foto unten) oder du verdrahtest die Signale direkt miteinander.
Die einzelnen Module finden gut Platz in den leeren Kammern auf der Unterseite der Kittyflap.

| **Signal In**                   | **Signal Out**                                                                                                                                              |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Kittyflap.Board.+12V`          | `DCDCStepDown.IN+`, `RelaisBoard.MagLock1.COM`, `RelaisBoard.MagLock2.COM`                                                                                  |
| `Kittyflap.Board.GND`           | `DCDCStepDown.IN-`, `DCDCStepDown.OUT-` `RelaisBoard.MagLock1.GND`, `RelaisBoard.MagLock2.GND`, `Kittyflap.Magnet.Außen.GND`, `Kittyflap.Magnet.Innen.GND`  |
| `DCDCStepDown.OUT+`             | `RelaisBoard.MagLock1.VCC`, `RelaisBoard.MagLock2.VCC`                                                                                                      |
| `Kittyflap.Board.GPIO.MagLock1` | `RelaisBoard.MagLock1.IN`                                                                                                                                   |
| `Kittyflap.Board.GPIO.MagLock2` | `RelaisBoard.MagLock2.IN`                                                                                                                                   |
| `RelaisBoard.MagLock1.NO`       | `Kittyflap.Magnet.Außen.+12V`                                                                                                                               |
| `RelaisBoard.MagLock2.NO`       | `Kittyflap.Magnet.Innen.+12V`                                                                                                                               |

<table>
<tr><b>Übersicht der gesamten Verkabelung:</b></tr>
<tr>
<td width="100%">
<a target="_blank" href="https://github.com/user-attachments/assets/49f6ad47-d547-434c-998e-03d552dc1892"><img src="https://github.com/user-attachments/assets/49f6ad47-d547-434c-998e-03d552dc1892" width="400" border="10"/></a>
</td>
</tr>
</table>
