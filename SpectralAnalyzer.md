# Spektral-Analyse (Spectral Analyzer)

Eine Sprektral-Analyse führt eine Analyse über einen spektrum an Frequenzen durch. Im Prinzip wird das Frequenzband 0-1000hz aus den Blackbox-Daten extrahiert und als 2D Graph dargestellt.

Der Spectral-Analyzer wird über den Bunnt **`Spectral-Analyze`** aufgerufen. Nachdem das Fenster geöffnet wurde, muss im ersten Schritt eine Konfiguration (also was soll dargestellt werden) erstellt werden.
Das Fenster gliedert sich in 4 Spalten mit je drei Graphen
* Logfile A in Spalten 1+2 getrennt **`roll`**, **`pitch`** und **`yaw`**
* Logfile B in Spalten 3+4 auch wieder getrennt für jede Achse.

Es können beide Logdateien gleichzeitig analysiert werden.

<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/spectral_anaylzer_overview.png" width="800" /><br>

## Konfigurationen:
<br>
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/spectral_Analyzer_adjust.png" width="800" /><br>

1. Auswahlbox PreSet<br>
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/spectral_Analyzer_adjust_1.png" width="250" /><br>
Diese Auswahlbox stellt typische Konfigurationen für die zu generierende Graphen da. Wenn du hier eine Pre-Set auswählst, werden automatisch die vier Auswahlboxen in der nächsten Zeile gefüllt.
Eine typische Auswahl zur Vibrationsanalysie ist [A+B] Gyro prefilt. Die vier Auswahlboxen werden dann wie folgt gefüllt: Logfile (A) 1. Auswahl = ungefilterte Gyrodaten, 2. Auswahl gefilterte Gyrodaten 3+4 entsprechend für File B.

2. Auswahlbox [%Throttle oder %Motor](#X-Axis). (Einheit für die X-Achse)<br>
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/spectral_Analyzer_adjust_2.png" width="250" /><br>
in der Regel werden die Vibrationsfrequenzen mit %Throttle ins Verhältnis gesetzt aber dies hat einen entscheidenden Nachteil, bei Flugmanövern in denen Trottel 0% ist (z.B., bei Flips/Rolls) können trotzdem Vibrationen auftreten, diese sieht man dann nicht in der Analyse. Hier hilft die %Motor Einstellung.

**`linearREDcmap`** und **`linearGREYcmap`** sind vernünftige Optionen für eine eher linear wirkende Farbkorrektur. 
3. Auswahlbox Farbgebung der Graphen im 3D (Heatmap)<br>
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/spectral_Analyzer_adjust_3.png" width="250" /><br>
**`hot`** ist eine sehr angenehme und gut interpretierbare Farbgebung. **`viridis`** ist die Darstellung die auch in Plasmatree verwendet wird.

4. Auswahlbox Smoothness (Glättung)<br>
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/spectral_Analyzer_adjust_4.png" width="250" /><br>
hier kann die Qualität der Graphik eingestellt werden. Je feiner, je länger dauert der Aufbau. Ein guter Wert ist **`smooting medium`**

5. Auswahlbox Subsampling<br>
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/spectral_Analyzer_adjust_5.png" width="250" /><br>
ideal für Logdateien die klein sind. Hier liegen nicht soviele Daten vor und das sampling kann problemlos verfeinert werden (zu Lasten der Laufzeit), gleiches gilt natürlich bei großen Logdateien.


CheckBox 2D: Anstatt einer Heatmap (3D) wird ein 2D Spektrogramm angezeigt. Orange für Logfile A, blau für Logfile B. Die 2D Ansicht ist eine typische Ansicht für eine FFT-Transformation eines Frequenzbandes. Die X-Achse beschreibt die Frequenz, die Y-Achse die Amplitude (der Vibration). Je höher die Amplitude, je höher die Vibration.

### fcut1, fcut2, RClim (nur interessant wenn zeitglich die Checkbox **`<100Hz`** aktiviert ist)
**RCLim** (Einheit: deg/s) ist ein Limiter für die Berechnung des **`mean`** und **`peak`** vaues in einem Graphen. Er limitiert den zu Berechnung herangezogene RC-Eingangswert (deg/s). Beispiel: RCLim = 100, dann werden für die Berechnung nur RC-Wert bis 100deg/s verwendet

**fcut1, fcut2 (Einheit Freq-Steps, default 6 + 30)**
In der aktuellen Version von PIDToolbox kann hier ein oberer und unterer Cuttingwert für die Berechnung des **`mean`** und **`peak`** Wertes angegeben werden. Eine Einheit entspreicht einem Frequenzstep von 3.33hz (Beispiel 6 + 7 liegen 3.33hz auseinander). Default Einstellung ist fcut1 = 6 und fcut2 = 30. Folglich wird nur der Frequenzbereich von 20-100hz für die Berechnung genutzt. Die Eingabe sind Dezimalwerte. Bei einer Eingabe von z.B. 7.5 in **fcut1** wird ab 25hz gerechnet.

**fcut1** und **fctu2** werden mit einer gelben gestrichelten Linie im Graphen dargestellt (nur wenn Checkbox **`<100hz`** aktiviert ist)

### CheckBox <100hz
Typischerweise wird diese Einstellung verwendet, um Propwash-Vibrationen oder Vibrationen rund um 50%-Throttle zu analysieren(z.B. bei Gyro/Pterm/PIDerror)

### separate Auswahlboxen pro Spalte
wenn kein PreSet verwendet wird, kann hier auch manuell ausgewählt werden, welche Daten man analysieren möchte.
Diese vier Auswahlboxen werden durch PreSet (Auswahlbox oben links) automatisch gefüllt.

### scale (Werte von 0.1 - 1.0, default 0.5)
jeder Graph pro Spalte kann mit einem Skalierungsfaktor nochmals detailreicher eingestellt werden. Ein guter Wert ist 0.5, stellst du 0.1 ein siehst du eine detailreicheren Bereich aus Deinem Spektrum. 
**Bitte beachte:** um zwei Plots miteinander zu vergleichen, sollten die Skalierungs-Faktoren gleich sein sonst kann man schnell Äpfel mit Birnen vergleichen.

Heatmap-Skalierung. Beachten, dass die Voreinstellung so eingestellt ist, dass ein optimal gefilterter Gyro sollte wenig bis gar keine Aktivität zeigen, mit Ausnahme eines Sub-100Hz-Bandes (Checkbox <100Hz) bezogen auf %Throttle. Dterm und Motorsignale sind typischerweise "lauter", so dass manchmal Skalenanpassungen nützlich sind, um Details zu sehen. 

## X/Y Achsen
**X-Achse** repräsentiert einen prozentualen Wert zwischen 0 und 100 für Throttle oder Motor. Siehe Auswahlbox #XAxis
**Y-Achse** repräsentiert das Frequenzband von 0-1000hz

# Auswertungsmöglichkeiten (Presets)
## Informationen oben rechts (estimated filter delay...)
Anzeige für Logfie A+B. Geschätzte Phasenverzögerung basierend auf Kreuzkorrelationstechnik.
Die Schätzung ist am zuverlässigsten bei ausreichender Stick-Eingabe, um Gyro und Dterm zu modulieren.
Erfordert auch, dass Betaflight Debug-Mode auf ''GYRO_SCALED'' gesetzt ist.

## [A+B] Gyro prefilt vs Gyro
Kann für die Analyse von Vibrationen verwendet werden. Es werden die Gyro-Rowdaten mit den gefilterten Gyro-Daten verglichen. Anhand dieses Ergebnisses können LowPass-Filter/Notch-Filter/... in BF angepasst werden.
Ausgewertet werden zwei Logfiles (A+B)

## Andere PreSets
## Pterm
Diese Spektralanalyse kann dafür gentutzt werden um PTerm-Oszillation zu erkennen. PTerm ist auch ein Indikator für den primären Fehler (aus dem PID-Controller). PTerm und PIDError sind häufig identisch

## Dterm
DTerm Fehler können kritisch sein, denn der DTerm Fehler zahlt sehr in Vibrationen ein und kann zu überhitzten Motoren und bis zur Zerstörung des ESCs sorgen.


## weitere Details Baustelle<br>
<img src="https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/baustellenzeichen.png" width="250" /><br>


**PREV => <a href="https://github.com/mrRobot62/PIDtoolbox/wiki/BasicSetup" target="blank">Basic-Setup</a>**
**NEXT => <a href="https://github.com/mrRobot62/PIDtoolbox/wiki/StepResponseTool" target="blank">Step-Response-Tool Analyse</a>**
