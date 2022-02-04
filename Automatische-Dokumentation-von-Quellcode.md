Im folgenden Tutorial soll der vollständige Ablauf dargestellt werden, wie der gesamte Quellcode eines Java-basierten Projektes automatisch dokumentiert werden kann.


## 1. Erstellen von Kommentaren
Als Grundlage dafür, den erstellten Quellcode automatisch dokumentieren lassen zu können, bedarf es einer Grundlegenden Arbeitsweise beim Schreiben des Quellcodes. Speziell müssen hier die Methoden bzw. Code-Blöcke mit Javadoc-konformen Kommentaren annotiert werden. In IDEs, wie beispielsweise Android Studio, funktioniert dies recht einfach. Hierzu mit dem Cursor in die Zeile über die zu annotierende Methode gehen und die Zeichenfolge `/**` eingeben. Dies gilt als Einstiegspunkt für den Javadoc-Kommentar. Nun muss lediglich Enter/Return auf der Tastatur gedrückt werden, um den Rest des Kommentars vervollständigen zu lassen (siehe nachfolgendes GIF).

_**WICHTIG:** Nur Kommentare, die mit der Zeichenfolge `/**` beginnen, werden später in der Dokumentation automatisch mit aufgezeichnet._

<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/add-javadoc-comment.gif" width="600px"/>

Je nach Aufbau der Methode, werden bereits automatisch die Parameter mit dem Präfix `@param` und, sofern die Funktion einen Wert zurückgibt, `@return` ergänzt.

In der 1. Zeile des Javadoc-Kommentars sollte kurz beschrieben werden, welche Aufgabe die Methode ausführt.
Sofern Parameter vorhanden sind, sollten diese hinter der `@param Parametername` Angabe näher beschrieben werden
Sofern die Methoden einen Wert zurückgibt, sollte dieser hinter der `@return` Angabe ebenfalls kurz beschrieben werden.

_**Ein fertiges Beispiel könnte somit wie folgt aussehen:**_

<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/example-finished-javadoc.png" width="600px" />


***

## 2. Dokumentation erstellen
Um die eigentliche Dokumentation erstellen verwenden wir im Folgenden [Doxygen](https://www.doxygen.nl/index.html). Doxygen ist ein Tool, mit welchem eine Dokumentation aus den hinzufügten Kommentaren erstellt werden kann. Diese Dokumentation kann sowohl als HTML, aber auch als LaTeX oder PDF generiert werden.

Um Doxygen für das Projekt verwenden zu können, bedarf es zunächst lediglich einer Konfigurations-Datei, welche im Wurzelverzeichnis des Projektes angelegt werden sollte (diese Datei besitzt keine Datei-Endung, kann also bspw. mit `Doxyfile` benannt werden). Diese kann entweder händisch, über die Doxygen-CLI oder via Doxywizard erzeugt werden. Wir haben [hier](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/Doxyfile) exemplarisch eine solche Datei angelegt. Um diese und damit die daraus resultierende Dokumentation noch zu personalisieren, kann [hier](https://www.doxygen.nl/manual/config.html) eine Liste an möglichen Konfigurationsparametern gefunden werden.

Da wir die Dokumentation nicht nur für uns selbst, sondern auch z.B. für andere Teammitglieder bereitstellen wollen, soll diese natürlich auch online verfügbar sein. Deshalb werden wir im nächsten Schritt eine Github-Action aufsetzen, mit der eine Github-Page aufgesetzt wird und immer den aktuellsten Stand des Codes dokumentiert.

## 3. Github-Pages einrichten
Damit die Dokumentation auch immer tagesaktuell oder gegebenenfalls sozusagen "Push"-Aktuell zur Verfügung steht, wollen wir uns das Ökosystem von Github zu Nutze machen. Hierfür wollen wir zunächst unser Repository für Github Pages freischalten.

### Dies geschieht wie folgt:
1. Neuen Branch für die Github-Page erstellen bspw. `documentation`
2. In die Repository-`Settings` gehen und links im Menü `Pages`auswählen
<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/github-repo-pages.png" width="450px"/>


3. Als `Source` den zuvor erstellen `documentation` Branch auswählen
<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/github-repo-branch.png" width="650px"/>

_Falls gewünscht kann hier auch eine eigene Domain hinterlegt werden._

## 4. Github Action einrichten
Damit unser kommentierter Quellcode nun auch immer aktuell in der Dokumentation zu finden ist, wollen wir diesen über eine Action automatisch deployen. Das heißt, dass wir bspw. beim Pushen auf den Master oder Dev Branch einen neuen build der Github Page anstoßen wollen.

### Dies kann wie folgt erstellt werden:
1. Zunächst muss im Root-Verzeichnis des Repositories folgendes Verzeichnis erstellt werden: `.github/workflows``
2. In diesem erstellen wir dann eine `.yml` Datei, in der wir die Details unserer Action definieren wollen und nennen diese z.B. `generate-doc.yml`.
3. In dieser Datei muss nun definiert werden, was passieren soll, wenn wir auf einen von uns definierten Branch pushen. Ein Beispiel ist im folgenden angegeben:

```yml
name: Documentation

on:
  push:
    branches: [master]

jobs:
  build-documentation:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2

      # Build the HTML documentation
      - name: Doxygen Action
        uses: mattnotmitt/doxygen-action@v1.1.0
        with:
          doxyfile-path: ./Doxyfile # Path to the previously generated Doxygen-Config file in the root directory
          working-directory: .

      # Deploy the HTML documentation to GitHub Pages
      - name: GH Pages Deployment
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./doc/html/
          enable_jekyll: false
          allow_empty_commit: false
          force_orphan: true
          publish_branch: documentation # Previously created branch used for the projects documentation
```

Mit diesem Setup ist es nun möglich, neue Änderungen im Quellcode auf den master-branch zu pushen und automatisch eine Github-Page mit der Dokumentation zu erstellen. Für folgenden Code-Ausschnitt würde die entstandene Dokumentation dann so aussehen:    
<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/doxygen-code-for-site.png" width="500px"/>


<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/doxygen-site.png" width="750px"/>

## 5. Alternative Javadoc
Doxygen arbeitet zwar auch mit Javadoc-Kommentaren (wie oben beschrieben), jedoch kann es auch sinnvoll sein, Dokumentationen zu erstellen, ohne diese Art zu Kommentieren im Code genutzt zu haben, um beispielsweise Beziehungen zwischen Klassen besser verstehen zu können. Hierfür bietet sich Doxygen an, denn verglichen mit Javadoc kann hier auch eine Dokumentation erstellt werden, ohne die Guidelines der Javadoc-Kommentare eingehalten zu haben. Eine Visualisierung der Klassenhierarchien bietet zudem auch lediglich Doxygen.    
<img src="https://github.com/ASE-Projekte-WS-2021/ase-ws-21-course-matcher/blob/doc-assets/doxygen-hierachy.png" width="750px"/>
  
Neben diesem Feature werden bei Doxygen noch einige weitere bereitgestellt, die die "abgespeckte" Variante Javadoc nicht hat. Darunter zählen unter anderem das Setzen von eigenen Tags, die Berücksichtigung und Integration von @todo-Kommenatren in die Dokumentation oder die individuelle Anpassung des Layouts der Dokumentation. Auch die Möglichkeit zum Export der Dokumentation als PDF oder LaTex wird nur bei Doxygen geboten.