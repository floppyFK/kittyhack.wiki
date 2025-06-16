Ab Version 2.0 kannst du ein **eigenes KI-Modell trainieren**, das exakt auf deine Katze – und ihre Beute – abgestimmt ist!

| **Generisches Kittyflap-Modell (bis Kittyhack v1.5.3)**                                                       | **Individuelles Modell ab Kittyhack v2.0**                                                                |
|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| <img src="https://github.com/user-attachments/assets/9d3ec481-6dc6-44c2-91ec-aaf8f799fe72" width="400px"> | <img src="https://github.com/user-attachments/assets/80fa0f48-9831-41e3-9631-eeb73e4205fd" width="400px"> |

---

## Inhalt

- [Was ist neu in Version 2.0?](#was-ist-neu-in-version-20)
- [Vorbereitungen für das Update von v1.x](#vorbereitungen-für-das-update-von-v1x)
- [Update durchführen](#update-durchführen)
- [Label Studio installieren](#label-studio-installieren)
- [Bilder vorbereiten](#bilder-vorbereiten)
- [Label Studio verwenden](#label-studio-verwenden)
- [Die Bedeutung von Negativbeispielen](#die-bedeutung-von-negativbeispielen)
- [Ein neues KI-Modell generieren](#ein-neues-ki-modell-generieren)
- [Das neue KI-Modell anwenden](#das-neue-ki-modell-anwenden)
- [Das KI-Modell nachtrainieren und verbessern](#das-ki-modell-nachtrainieren-und-verbessern)

---

## Was ist neu in Version 2.0?

Kittyhack v2.0 bietet dir die Möglichkeit, **ein eigenes KI-Erkennungsmodell zu trainieren**.  
Das heißt: Die Katzenklappe kann nicht nur deine eigene Katze besser erkennen,  
sondern auch deutlich zuverlässiger unterscheiden, ob sie **Beute** mitbringt.

Damit wird die Erkennungsgenauigkeit **deutlich verbessert** im Vergleich zu den bisherigen generischen Modellen,  
die in der Praxis – wenn überhaupt – nur eingeschränkt funktioniert haben.

> ⚠️ **Wichtig:** Die Klappe **lernt nicht von allein**!  
> Du musst Bilder sammeln und diese selbst labeln. Wie das funktioniert, erfährst du in dieser Anleitung.

---

## Vorbereitungen für das Update von v1.x

Beachte für das Update auf Version 2.0 folgende Punkte:

- Es müssen ca. **250 MB** an Daten aus dem Internet heruntergeladen werden
- Für die Installation wird etwa **1 GB** zusätzlicher Speicherplatz benötigt  
  → Prüfe also vorher, ob ausreichend Speicherplatz vorhanden ist, und lösche ggf. alte Bilder
- Die Installation dauert **10–15 Minuten**
- Das Update sollte möglichst über **SSH** durchgeführt werden.  
  (Per Web-Interface funktioniert es ebenfalls, allerdings ohne sichtbaren Fortschrittsbalken)

---

## Update durchführen

1. **SSH-Zugriff herstellen**  
   Öffne ein Terminal (unter Windows z. B. mit `[WIN]` + `[R]`, dann `cmd` eingeben) und verbinde dich mit folgendem Befehl zur Kittyflap:
   ```bash
   ssh pi@<IP-Adresse-der-Kittyflap>
   ```
   Benutzername: `pi`  
   Standardpasswort: `kittyflap`  
   **HINWEIS:** Du musst das Passwort *blind* eingeben, da beim Tippen keine Zeichen angezeigt werden.

2. **Setup Script ausführen**
   ```bash
   sudo curl -sSL https://raw.githubusercontent.com/floppyFK/kittyhack/main/setup/kittyhack-setup.sh -o /tmp/kittyhack-setup.sh && \
   sudo chmod +x /tmp/kittyhack-setup.sh && \
   sudo /tmp/kittyhack-setup.sh de && \
   sudo rm /tmp/kittyhack-setup.sh
   ```
3. **Update starten**
   Wähle anschließend die Option 3 – *Update auf die neueste Version von Kittyhack*.  
   Der Vorgang dauert ca. 10–15 Minuten.

---

## Label Studio installieren

Nach dem Update auf Kittyhack v2.0 musst du noch **Label Studio** installieren. Mit diesem Tool werden die Bilder deiner Katzenklappe für das Training des KI-Modells vorbereitet.

### Möglichkeit 1: Direkt auf der Kittyflap

1. Klicke im Tab **„KI-Training“** auf den Button **„Label Studio installieren“**.
2. Die Installation startet automatisch und dauert einige Minuten. Währenddessen erscheint eine **„Connection Lost“**-Meldung – das ist normal. Bitte warte einfach ab.
3. Nach erfolgreicher Installation wird die Seite im Browser automatisch neu geladen.
4. Label Studio lässt sich anschließend direkt über das Kittyhack Web-Interface starten.

### Möglichkeit 2: Auf einem PC oder Laptop

Wenn du Speicherplatz auf deiner Kittyflap sparen möchtest, kannst du Label Studio auch lokal auf einem PC oder Laptop installieren.  
Anleitungen findest du z. B. hier: [Install Label Studio](https://labelstud.io/guide/install.html)

---

## Bilder vorbereiten

Damit das KI-Modell sinnvoll trainiert werden kann, musst du geeignete Bilder liefern:

- **Mindestens 100 gute Bilder** deiner Katze – mit **und ohne Beute**
- Am besten bei unterschiedlichen Lichtverhältnissen, Tageszeiten und Wetterbedingungen
- Die Katze und die ggf. mitgebrachte Beute sollten **klar erkennbar** sein
- Verwende **keine** Bilder, auf denen deine Katze verwackelt ist oder sich die Beute nur schwer erahnen lässt!
- Auch mit weniger Bildern (z. B. 50) funktioniert das Training – das Modell ist dann nur noch nicht optimal
- Du kannst jederzeit neue Bilder hinzufügen und das Modell nachtrainieren
- Je mehr **gut gelabelte Bilder**, desto besser wird die **Treffsicherheit**

> 📌 Falls du noch keine Bilder gesammelt hast, starte am besten gleich damit!  
> Du kannst bei jedem gespeicherten Event die zugehörigen Bilder über den Download-Button herunterladen:  
> ![img](https://github.com/user-attachments/assets/5a9393fe-4182-42e7-be29-682bd5b2b574)

---

## Label Studio verwenden

Sobald Label Studio installiert ist:

1. Klicke auf **„Label Studio starten“** im Tab **„KI-Training“**
2. Der erste Start kann einige Minuten dauern – bitte etwas Geduld
3. Anschließend kannst du Label Studio über einen Button im neuen Browser-Tab öffnen (oder über die Adresse: http://ip-deiner-kittyflap:8080 ) 
4. Erstelle dir zunächst ein Benutzerkonto. Die E-Mail-Adresse kann frei erfunden sein – empfehlenswert ist aber dennoch deine echte Adresse - diese lässt sich leichter merken, denn du musst dich beim nächsten mal wieder neu anmelden  
   ![img](https://github.com/user-attachments/assets/d668d6d4-e713-4639-be54-a5094b34e511)
5. Erstelle ein neues Projekt, z. B. mit dem Namen `Kittyhack`  
6. Wähle im Reiter **„Labeling Setup“** den Typ **„Object Detection with Bounding Boxes“**  
7. Entferne die Beispiel-Labels `Airplane` und `Car` über das rote **„X“**  
8. **Wichtigster Schritt:**  
   Lege eigene Labels an – eines für die Beute und je eines für deine Katze(n):  
   - ❗ Das Label für Beute **muss** `Beute` oder alternativ `Prey` heißen – sonst funktioniert die spätere Erkennung nicht!
   - ❗ Für deine Katze **musst** du **exakt** denselben Namen verwenden, den du im Kittyhack-Webinterface vergeben hast, sonst werden später keine Events protokolliert!
   - Die Labels werden später genau so in den ausgewerteten Kamerabildern angezeigt, wie du sie hier schreibst
   - Trage jedes Label in eine eigene Zeile ein  
   - Füge die vorbereiteten Labels mit einem Klick auf **„Add“** hinzu
   - Optional: Vergib eindeutige Farben zur besseren Unterscheidung beim Labeln
9. Klicke auf **„Save“**, um das Projekt zu erstellen  
   ![img](https://github.com/user-attachments/assets/2adbccbe-2851-49cc-89f2-c3763644186c)
10. Gehe zu **„Go to Import“**, ziehe deine Bilder per Drag-and-Drop hinein und klicke oben rechts auf **„Import“**
    - Max. 100 Bilder auf einmal hochladen – sonst kann es zu Fehlern kommen!
11. Beginne mit dem Labeln über den Button **„Label All Tasks“** oder öffne einzelne Bilder
    - Wähle per Klick oder Tastendruck (z. B. `1` oder `2`) das passende Label aus
    - Beginne mit der Beute, dann die Katze – da der größere Katzenrahmen sonst im Weg sein kann
    - Wenn keine Beute im Bild ist: einfach das entsprechende Label weglassen  
    ![img](https://github.com/user-attachments/assets/2fba1cad-fa08-480a-a4c1-04941e799e27)
12. Nach dem Labeln: Gehe im Projekt auf **„Export“** und wähle den Typ `YOLO with Images` aus  
    ![img](https://github.com/user-attachments/assets/d869bcd4-2af2-49aa-9081-0215956be6ce)
13. Wenn Label Studio auf der Kittyflap lief: Beende es über den **„KI-Training“**-Tab, um Ressourcen zu sparen

---

## Die Bedeutung von Negativbeispielen

Um ein effektives KI-Modell zu trainieren, ist es entscheidend, **Negativbeispiele** in deinen Datensatz aufzunehmen.  
**Negativbeispiele** sind Bilder, auf denen **keines deiner Objekte von Interesse** (weder deine Katze noch Beute) zu sehen ist.

**Warum sind Negativbeispiele wichtig?**  
Durch das Einbeziehen von Negativbeispielen lernt die KI, relevante Objekte (deine Katze und Beute) von Hintergrund oder anderem irrelevanten Inhalt zu unterscheiden.  
Idealerweise sollten **etwa 50 % deines Datensatzes Negativbeispiele** sein. So lernt das Modell, was „normal“ ist und ignoriert werden soll.

Es ist sehr hilfreich, Bilder mit typischen anderen Objekten oder Personen einzubeziehen, die im Sichtfeld der Kamera erscheinen könnten.  
Ebenso ist es sinnvoll, Bilder mit anderen Tieren oder Objekten aus deiner Umgebung (z. B. Vögel, Hunde, Spielzeug) aufzunehmen, die **nicht als deine Katze oder Beute erkannt werden sollen**. Achte nur darauf, dass du sie **nicht** labelst!  
> ⚠️ **Die einzigen Labels, die in deinem Modell existieren dürfen, sind das `prey`-Label (bzw. `Beute`-Label) und das/die Label(s) für deine Katze(n)!**

**So labelst du Negativbeispiele in Label Studio:**  
- Für Negativbeispiele (Bilder ohne deine Katze oder Beute) **zeichne keine Bounding Boxes**.
- Du musst diese Bilder aber trotzdem in Label Studio verarbeiten, indem du auf den **„Submit“**-Button klickst.  
  Wenn du diesen Schritt überspringst, werden diese Bilder **nicht** in den exportierten Datensatz aufgenommen und dein Modell lernt nicht daraus.

> 📌 **Tipp:**  
> Achte immer darauf, Negativbeispiele einzubeziehen und korrekt zu verarbeiten. Das verbessert die Genauigkeit deines Modells erheblich und reduziert Fehl-Erkennungen. Immer wenn du eine Fehl-Erkennung in deinem aktuellen Modell bemerkst, füge diese Bilder deinem Datensatz hinzu und trainiere das Modell erneut, damit es gewünschte Objekte besser von irrelevanten Inhalten unterscheiden kann.

---

## Ein neues KI-Modell generieren

Zurück im Webinterface von Kittyhack:  
Wechsle in den **„KI-Training“**-Tab und wähle unter **„Modelltraining“** die ZIP-Datei aus, die du aus Label Studio exportiert hast.

- Gib dem Modell einen Namen – z. B. *„Erster Versuch“* – damit du es später wiedererkennst
- Optional: Gib deine E-Mail-Adresse an, um eine Benachrichtigung zu erhalten, sobald das Training abgeschlossen ist  
  ![img](https://github.com/user-attachments/assets/fe83f982-614e-4a9f-aa8c-048c3351ad3e)

---

## Das neue KI-Modell anwenden

Nach Abschluss des Trainings steht dein Modell automatisch im Dropdown-Menü **„Version des Objekterkennungsmodells“** im Tab **„Konfiguration“** zur Verfügung.

- Wähle dein neues Modell aus und speichere die Konfiguration  
  ![img](https://github.com/user-attachments/assets/76ba6ae7-2ad2-4d92-97d5-babcb1035c38)
- Starte die Katzenklappe über den Tab **„System“** neu, damit das Modell aktiviert wird  
  ![img](https://github.com/user-attachments/assets/3e56fa49-ef0b-4fa3-be73-8425cf8d3924)

#### FERTIG! 🥳

---

## Das KI-Modell nachtrainieren und verbessern

Du kannst dein Modell jederzeit verbessern:

1. Öffne dein Projekt in Label Studio erneut
2. Importiere neue Bilder
3. Label diese wie gehabt
4. Exportiere wieder als `YOLO with Images`
5. Lade den neuen Datensatz im Kittyhack-Webinterface hoch und starte das Training erneut
6. Nach dem abgeschlossenen Training steht ein weiteres Modell unter **„Version des Objekterkennungsmodells“** im Tab **„Konfiguration“** zur Verfügung

---