# Log-Viewer
Der LogViewer ist der Hauptfenster von PIDToolbox und von hieraus werden alle anderen Fenster / Funktionien aufgerfuen.

Sobald du ein oder zwei Logdateien über die Buttons **`select file`** geladen hast und über den Button **`load + run`** importiert hast, wird dir im Hauptfenster die Logdaten als Graph angezeigt.

![](https://github.com/mrRobot62/PIDtoolbox/blob/master/images/de_img/LogViewer_Overview_Parts_.png)
(Beispiel zwei Logdateien geladen)

Der Logviewer unterteilt sich unterschiedliche fünf Bereiche, die nachfolgend beschreiben werden
* Trace-Selection
* Log-Traces (A+B)
* Selektion der Logdateien
* zeitliche Begrenzungen der Log-Timing Anzeige im Log-Trace
* Analyse-Werkzeuge

## Trace-Selection

## Log-Traces

## Selektion der Logdateien

## zeitliche Begrenzung Log-Timing Anzeige

## Analyse-Werkzeuge




The log viewer is the first window you will see when running PIDtoolbox, and is the main control window for the program. After you've selected the file(s) and clicked the green load+run button, the data should begin loading. It's usually fast but will depend on the file log rate and log length (2kHz log rate is recommended). Once the data are loaded, you should see several plots showing the roll, pitch, and yaw axes for log files [A] and [B], respectively (see below). By default the plots are zoomed all the way out showing the entire duration of each flight. At the top is a list of check-boxes that turn on or off a given trace. Each plot is divided into an upper portion that shows the variables coded in degs/s, and the lower portion (separated by a horizontal line at the 100% point) plots the variables that are coded in % output, such as throttle and motor signals (if you are using RPM filters in BF4.0+ and debug mode is set to DSHOT_RPM_TELEMETRY, RPM data will be plotted in black along with each colored motor signal). Generally speaking, you should always set debug mode to GYRO_SCALED which puts scaled unfiltered gyro data in the debug variable, and is what PIDtoolbox expects. Just be aware that the debug mode you choose changes what "gyro unfiltered" means. For a list of debug modes and the data they output see Betaflight's debug mode wiki.