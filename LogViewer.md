# Log-Viewer
Der LogViewer ist der Hauptfenster von PIDToolbox und von hieraus werden alle anderen Fenster / Funktionien aufgerfuen.

Sobald du ein oder zwei Logdateien über die Buttons **`select file`** geladen hast und über den Button **`load + run`** importiert hast, wird dir im Hauptfenster die Logdaten als Graph angezeigt.

<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/LogViewer_Overview_Parts.png" width="800" /><br>

(Beispiel zwei Logdateien geladen)

Der Logviewer unterteilt sich in fünf Bereiche, die nachfolgend beschreiben werden
1. [Trace-Selection](#trace-selection)
2. [Log-Traces (A+B)](#log-traces)<br>
...*[Zoom](#zoomen)<br>
...*[Datenpunkte](#datenpunkte)
3. [Selektion der Logdateien](#selection-der-logdateien)
4. [zeitliche Begrenzungen der Log-Timing Anzeige im Log-Trace](#zeitliche-begrenzung-log-Timing-anzeige)
5. [Analyse-Werkzeuge](#analyse-werkzeuge)

## Trace-Selection
Hier kannst du über die Checkboxen einstellen, welche Daten im Graphen angezeigt werden sollen.
* Gyro (prefilt) : Gyro Rowdaten. Hier siehst du, was Dein Gyro alles an den FC sendet
* Gyro : Gyrodaten gefiltern.
* P-Term : PID-Daten des P-Terms - sprich P-Error Werte, I-Term : I-Error, D-Term : D-Error
* D-Term (prefilt) : D-Error Daten ungefiltert
* F-Term : Feedforward Daten
* Setpoint : Zielwerte die erreicht werden sollen (Also das was Du mit dem Gimbal erreichen möchtest)
* PID-Sum : <todo>
* PID-Error : Fehlerwert der vom PID-Controller über P-I-D zum Zeitpunt t anliegt und zur Weiterberechnung genutzt wird
* Motor 1-4 : Motordaten
* Throttle : aktueller Throttlewert (unterer Teil des Graphen als eigenständiger Graph)
* All : Alles einblenden oder ausblenden

Typische Auswertungen sind Gyro + P/D Term in Verbindung mit Setpoint. Throttle wird dir per Default im unteren Bereich angezeigt.

## Log-Traces
Anzeige der beiden Logdateien in der Gesamtansicht. Wenn du mit der Maus auf eine weiße Fläche klickst, wird dieser Graph gezoomt und groß dargestellt. Mit der Maus kannst du nun noch weiter zoomen um weitere Detaillierungen zu erkennen.
Jeder Log-Trace ist unterteilt in ROLL / PITCH / YAW.
Die Y-Achse ist zeigt Deine eingestellten deg/sec. 0 bedeutet die Mittelstellung Deines Gimbals. Die Y-Achse zeigt deine deg/s für diese Achse. Je nach Konfiguration Deines FC können positive Werte einen Auschlag nach links/rechts oder hoch/runter bedeuten.

<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/LogViewer_Axis_vs_throttle.png" width="800" /><br>

Zusätzlich ist jeder Graph in zwei Bereiche unterzeilt. Den eigentlichen Datenbereich (oberer Graph) der ausgewählten Achse als auch den dazu korrespondierenden Throttle-Wert (unterer Graph). Die beiden Graphen sind mit einer Linie getrennt bei 100%.

Motor-Werte als auch Throttle-Werte (alles prozentuale Werte) werden in diesem Graphne dargestellt
(Hier im Beispiel Throttle + Motor 1-4)

<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/Logvierwer_ThrottleMotorGraph.png" width="400" /><br>

### Zoomen
Es besteht die Möglichkeit in den Graphen hinein bzw hinaus zu zooomen. Bewege Deine Maus auf eine weiße Fläche und klicke mit der linken Maustaste. Der Graphe vergrößert sich genau an der Stelle an dem sich der Mauszeiger befand und nun siehst du deutlich mehr Informationen. Gleichzeitig wird ein Zoomwerkzeug (**Windows links oben** und **Mac oben rechts**) angezeigt. Hier kannst du weiter zoomen bzw, mit dem Mausrad vergrößern und verkleinern. 

**Bitte beachten** Wenn man den Zoom-Modus eingeschaltet hat, muss man diesen auch wieder ausschalten (dann ist auch wieder Mauszeiter da). Das kann man tun indem man im Magnifier-Tool **kein** Werkzeug aktiviert hat. Also ein **eingeschaltetes** Werkzeug ist farblich dargestellt. Einfach nochmals darauf klick und es ist ausgeschaltet.

<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/Zoom_ON.png" width="200" />
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/Zoom_OFF.png" width="200" />
<br>(Bild 1: Zoom-aktiviert; Bild 2: Zoom-deaktiviert)

### Datenpunkte
Du hast auch die Möglichkeit dir die Werte für einen bestimmten Datenpunkt anzuzeigen. Hierzu muss der Zoom aktiviert sein. Aktiviere im Zoom-Modus <todo bild einfügen>. Sobald Du den **Data in** Modus aktiviert hast, ändert sich Dein Maus-Cursor in ein Kreuz mit weißem Innenbereich.

Klicke nun auf eine beliebige Stelle auf dem Graph (auf der Linie), es wird dir nun ein einem kleinen Kasten der Zeitpunkt und der Achsenwert angezeigt.
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/Zoom_SelectDataTips.png" width="400" /><br>
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/Zoom_DataTips_ON.png" width="400" />
<br>

## Selektion der Logdateien
Buttons zum selektieren und laden von Logdatein (A+B). Sobald Du **`load & Run`** klickst werden die Daten dekodiert und dargestellt.

**TIP**: Sollte beim Laden ein Fehler auftreten, liegt die Wahrscheinlichkeit sehr hoch, dass **`blackbox_decode`** nicht im dem Verzeichnis liegt, wie die zu ladende Logdatei. Sollte dieser Fehler auftreten, solltest du PIDToolbox beenden und Deine Daten korrekt sortieren. Anschließen die Applikation neu starten.

Typische Fehlermeldungen, wenn Du **`blackbox_decode`** nicht im Logfile-Verzeichnis liegt.
<todo Bilder einfügen>

## zeitliche Begrenzung Log-Timing Anzeige
Das ist eine sehr nützliche Funktion die Du für beide Logfiles einstellen kannst. Du kannst die Zeit (Start & Ende) einstellen die tatsächlich analysiert werden soll. Sehr hilfreich, wenn Du zum Beispiel die Arming-Phase/Lande-Phase ausblenden möchtest oder nur spezifische Bereiche Deines Fluges auswerten möchtest.

Die Angabe ist in Sekunden
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/LogViewer_SelectTime02.png" width="200" />

## Analyse-Werkzeuge
Dir stehen eine Reihe von Auswertungstools zur Verfügung. Bitte beachte, das jedes Tool in einem neuen Fenster dargestellt werden und diese Fenster Dein Hauptfenster überlagen. Um wieder zurück zum Logviewer zu kommen musst du das entsprechende Analysefenster schließen.


The log viewer is the first window you will see when running PIDtoolbox, and is the main control window for the program. After you've selected the file(s) and clicked the green load+run button, the data should begin loading. It's usually fast but will depend on the file log rate and log length (2kHz log rate is recommended). Once the data are loaded, you should see several plots showing the roll, pitch, and yaw axes for log files [A] and [B], respectively (see below). By default the plots are zoomed all the way out showing the entire duration of each flight. At the top is a list of check-boxes that turn on or off a given trace. Each plot is divided into an upper portion that shows the variables coded in degs/s, and the lower portion (separated by a horizontal line at the 100% point) plots the variables that are coded in % output, such as throttle and motor signals (if you are using RPM filters in BF4.0+ and debug mode is set to DSHOT_RPM_TELEMETRY, RPM data will be plotted in black along with each colored motor signal). Generally speaking, you should always set debug mode to GYRO_SCALED which puts scaled unfiltered gyro data in the debug variable, and is what PIDtoolbox expects. Just be aware that the debug mode you choose changes what "gyro unfiltered" means. For a list of debug modes and the data they output see Betaflight's debug mode wiki.