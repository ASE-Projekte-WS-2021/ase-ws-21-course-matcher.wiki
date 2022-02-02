Im Folgenden soll ein Tutorial dargestellt werden, in welchem gezeigt wird, wie von Anfang bis Ende der gesamte Quellcode eines Java-basierten Projektes automatisch dokumentiert werden kann.


## 1. Erstellen von Kommentaren
Als Grundlage dafür, den erstellten Quellcode automatisch dokumentieren lassen zu können, bedarf es einer Grundlegenden Arbeitsweise beim Schreiben des Quellcodes. Speziell müssen hier die Methoden bzw. Code-Blöcke mit Javadoc-Konformen Kommentaren annotiert werden. In IDEs, wie beispielsweise Android Studio, funktioniert dies recht einfach. Hierzu mit dem Cursor eine Zeile über die zu annotierende Methode gehen und die Zeichenfolge `/**` eingeben. Dies gilt als Einstiegspunkt für den Javadoc-Kommentar. Nun muss lediglich Enter/Return auf der Tastatur gedrückt werden, um den Rest des Kommentars vervollständigen zu lassen (siehe nachfolgendes GIF).

_**WICHTIG:** Nur Kommentare, die mit der Zeichenfolge `/**` beginnen, werden später in der Dokumentation automatisch mit aufgezeichnet._

<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/add-javadoc-comment.gif" width="600px"/>

Je nach Aufbau der Methode, werden bereits automatisch die Parameter mit dem Präfix `@param` und, sofern die Funktion einen Wert zurückgibt, `@return` ergänzt.

In der 1. Zeile sollte kurz beschrieben werden, welche Aufgabe die Methode ausführt.
Sofern Parameter vorhanden sind, sollten diese hinter der `@param Parametername` Angabe näher beschrieben werden
Sofern die Methoden einen Wert zurückgibt, sollte dieser hinter der `@return` Angabe ebenfalls kurz beschrieben werden.

_**Ein fertiges Beispiel könnte somit wie folgt aussehen:**_

<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/example-finished-javadoc.png" width="600px" />
