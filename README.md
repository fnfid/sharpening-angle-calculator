# SharpAngle

**Deutsch** · [English](README.en.md)

*Schleifwinkel-Rechner für Schleifmaschinen mit Bar · sharpening angle calculator for grinders with a tool rest bar*

Rechner für Schleifmaschinen mit einer Bar als Auflage. Du gibst ein, wie lang dein Schleifstück ist und welchen Winkel du willst. Die App sagt dir, wie weit die Bar eingestellt werden muss, und zeigt alles in einer maßstäblichen Zeichnung.

SharpAngle gibt es auf zwei Wegen. Beide rechnen gleich, laufen ohne Internet und speichern Steine, Geräte, Halter und Winkel auf dem Gerät:

- **Im Browser:** **[fnfid.github.io/sharpening-angle-calculator](https://fnfid.github.io/sharpening-angle-calculator/)**. Das klappt ohne Installation auf iPhone, iPad, Android, Tablet und PC und lässt sich wie eine App auf den Startbildschirm legen. Siehe [Im Browser nutzen](#im-browser-nutzen).
- **Als Android-App:** Die APK gibt es unter [Releases](../../releases), siehe [Installieren](#installieren-und-aktualisieren).

<p>
  <img src="docs/screen-main.png" width="280" alt="Hauptansicht der App">
  &nbsp;
  <img src="docs/drawing.png" width="360" alt="Maßzeichnung mit Detail des Hakens">
</p>

## Inhalt

- [Wofür die App da ist](#wofür-die-app-da-ist)
- [Schnellstart](#schnellstart)
- [Die Zeichnung lesen](#die-zeichnung-lesen)
- [Die drei Messarten](#die-drei-messarten)
- [Bedienung im Detail](#bedienung-im-detail)
  - [Gerät (Schleifmaschine)](#gerät-schleifmaschine)
- [Begriffe und Maße](#begriffe-und-maße)
- [So wird gerechnet](#so-wird-gerechnet)
- [Speichern](#speichern)
- [Im Browser nutzen](#im-browser-nutzen)
- [Installieren und aktualisieren](#installieren-und-aktualisieren)
- [Projektaufbau](#projektaufbau)
- [Hinweise](#hinweise)
- [Lizenz](#lizenz)

## Wofür die App da ist

Das Schleifstück liegt in einem Halter. Der Halter liegt oben auf der Bar und greift mit einem rechtwinkligen Haken hinter die Bar. Die Schneide berührt die Scheibe. Der Winkel, unter dem geschliffen wird, hängt von vier Dingen ab:

1. dem Durchmesser der Scheibe, der sich durch Abnutzung ändert,
2. der Länge L vom Haken bis zur Schneide,
3. wie hoch die Schneide über der Auflagefläche des Halters liegt (Versatz quer, Δq),
4. dem Durchmesser der Bar.

Aus diesen Werten berechnet die App, in welchem Abstand die Bar stehen muss, damit der gewünschte Winkel herauskommt.

## Schnellstart

0. Einmalig: unter **Einstellungen** → **Gerät** prüfen, ob die Werte zu deiner Maschine passen. Vorgegeben ist die Tormek T-4, siehe [Gerät](#gerät-schleifmaschine).
1. **Stein** antippen, auf dem du schleifst (z. B. Normal, Japan oder Abziehleder).
2. **Halter** antippen (z. B. Messerhalter 6 mm).
3. **Länge L** eingeben: von der Innenkante des Hakens bis zur Schneide.
4. **Schleifwinkel** antippen (15°, 20°, 25° oder frei eingeben).
5. Den großen orangen Wert ablesen und die Bar auf diesen Abstand einstellen.

## Die Zeichnung lesen

<img src="docs/drawing.png" width="420" alt="Zeichnung">

| In der Zeichnung | Bedeutung |
| --- | --- |
| Graue Scheibe, „Ø 200 mm“ | Schleifscheibe mit ihrem aktuellen Durchmesser |
| Kleiner Kreis oben | die Bar, hier bei Topbar senkrecht über dem Messpunkt |
| Dunkles Teil mit Haken | der Halter. Er liegt auf der Bar und hakt dahinter. |
| Blaues Teil mit Spitze | das Schleifstück. Seine Spitze hat genau den Winkel α. |
| Oranger Punkt an der Scheibe | die Schneide, also der Berührpunkt |
| α | Schleifwinkel zwischen Schleifstück und Scheibentangente |
| L | Länge von der Innenkante des Hakens bis zur Schneide |
| T, A oder F (orange) | der Abstand, den du an der Maschine einstellst: T bei Topbar, A bei Radial, F bei Frontbar |
| **Detail Haken** (Kreis) | Vergrößerung von Bar und Haken: Die beiden orangen Punkte sind die Berührpunkte, der orange Ring ist die Stelle, bis zu der gemessen wird, und das dünne Maß Δq ist der Versatz quer zur Kontrolle. |

## Die drei Messarten

Oben links in der Zeichnung schaltest du um zwischen **Topbar**, **Radial** und **Frontbar**. Alle drei ergeben denselben Schliff. Sie unterscheiden sich nur darin, wo du an der Maschine misst.

![Die drei Messarten](docs/modes.png)

| Messart | Wo die Bar steht | Was gemessen wird | Beispiel* |
| --- | --- | --- | --- |
| **Topbar** | senkrecht über dem Messpunkt P (50 mm rechts, 20 mm über der Scheibenmitte) | senkrecht von P bis zur **Oberkante** der Bar | **159,8 mm** |
| **Radial** | beliebig um die Scheibe | von der Scheibenoberfläche bis zur **Oberseite** der Bar, auf der Linie zur Scheibenmitte | 86,9 mm |
| **Frontbar** | waagerecht rechts vom Messpunkt P (65 mm rechts, 30 mm über der Scheibenmitte) | waagerecht von P bis zur **rechten Außenkante** der Bar | 119,4 mm |

\* Scheibe Ø 200 mm, L = 140 mm, α = 15°, Messerhalter Δq = 6 mm, Bar Ø 12 mm.

Unter dem großen Ergebnis stehen klein die Werte der beiden anderen Messarten. Die Lage der Messpunkte gehört zum jeweiligen Gerät und lässt sich unter **Einstellungen** → **Gerät** ändern.

## Bedienung im Detail

<img src="docs/controls.png" width="320" alt="Bedienfeld">

**Ergebnis.** Der große orange Wert ist der Abstand für die gewählte Messart, mit einer Nachkommastelle. Mehr Genauigkeit ist nicht sinnvoll: 0,1 mm entsprechen etwa 0,08°.

**Länge Schleifstück L.** Ins Feld tippen und neu eingeben, der alte Wert ist dabei schon markiert. Mit − und + änderst du L um 1 mm. Kommazahlen wie 137,5 sind erlaubt.

**Schleifwinkel.** Die drei Knöpfe sind deine Lieblingswinkel. Im Feld rechts kannst du jeden anderen Winkel eintragen.

**Halter · Versatz quer.** Jeder Knopf ist ein Halter mit seinem Versatz Δq. Im Feld rechts trägst du einen Wert einmalig ein, ohne einen Halter anzulegen. Mit **Bearbeiten** legst du Halter an, benennst sie um, änderst ihren Wert oder löschst sie (×).

<img src="docs/holders-edit.png" width="320" alt="Halter bearbeiten">

**Stein.** Ein Tipp wechselt den Stein. Dabei ändert sich nur der Durchmesser, Länge, Winkel und Halter bleiben stehen. So kannst du dasselbe Stück nacheinander auf Normal, Japan und Leder bearbeiten.

### Einstellungen

<img src="docs/settings.png" width="320" alt="Einstellungen">

Hier stellst du alles ein, was du selten brauchst:

- Steine anlegen (**+ Neu**), umbenennen, löschen und den **Scheiben-Ø D** eintragen. Den Durchmesser nach jedem Abrichten neu messen.
- **Lieblingswinkel**: die drei Schnellknöpfe.
- **Extra-Versatz längs**: nur nötig, wenn du L nicht ab der Innenkante des Hakens misst.
- **Gerät**: Bar-Ø und Messpunkte deiner Schleifmaschine, siehe den nächsten Abschnitt.

### Gerät (Schleifmaschine)

Alles, was zu deiner Schleifmaschine gehört, ist als **Gerät** gespeichert: der **Bar-Ø** und die Lage der Messpunkte für **Topbar** und **Frontbar**. Du findest es unter **Einstellungen** → **Gerät**.

<p>
  <img src="docs/device.png" width="300" alt="Gerät: Anzeige">
  &nbsp;
  <img src="docs/device-edit.png" width="300" alt="Gerät: Bearbeiten">
</p>

- **Vorgabe:** Eingerichtet ist die **Tormek T-4** mit Bar-Ø 12 mm, Topbar-Punkt 50 mm rechts und 20 mm über der Scheibenmitte und Frontbar-Punkt 65 mm rechts und 30 mm hoch.
- **Gerät wechseln:** Den Knopf mit dem Gerätenamen antippen. Der Wechsel ändert nur Bar-Ø und Messpunkte. Länge, Winkel, Halter und Stein bleiben, wie sie sind.
- **Schutz vor versehentlichem Ändern:** Name und die fünf Werte sind normalerweise nur lesbar (linkes Bild).
- **Bearbeiten:** Nach Tippen auf **Bearbeiten** lassen sich die sechs Einträge ändern, und **Löschen** erscheint (rechtes Bild, gestrichelt umrandet). Das Bearbeiten endet mit **Fertig** oder von selbst, sobald du etwas anderes antippst, ein anderes Gerät wählst oder die Einstellungen schließt. Die Änderungen sind dann gespeichert.
- **Neues Gerät:** Mit **+ Neu** legst du ein weiteres Gerät an, z. B. eine zweite Maschine. Alle Werte stehen dann auf 0, und das Gerät öffnet sich gleich zum Bearbeiten. Solange der Bar-Ø 0 ist, zeigt die App statt eines Ergebnisses den Hinweis, dass der Bar-Ø fehlt.

### Mehr

<img src="docs/more.png" width="320" alt="Mehr: Gegenprobe und Einstellhilfe">

- **Gegenprobe:** einen gemessenen Abstand eintragen. Die App zeigt, welcher Winkel dazu gehört, z. B. um eine vorhandene Fase zu bestimmen.
- **So stellst du richtig ein:** die Einstellung in sechs Schritten, mit dem Filzstift-Test zur Kontrolle.
- **Richtwerte nach Werkzeug:** Messer, Japanmesser, Beitel, Hobeleisen, Drechseleisen, Beil, Scheren, Abziehleder.
- **Gut zu wissen beim Schleifen:** Grat, Reihenfolge der Steine, Hitze, Drehrichtung, Mikrofase, Schärfetest.
- **So wird gerechnet:** die Formeln.

### Sprache

Ganz unten in der App wählst du die Sprache: Deutsch, English, Français, Español, Italiano, Português, Nederlands, Polski, 日本語 oder 中文. Die App merkt sich die Wahl. Beim ersten Start nimmt sie die Sprache des Handys, sonst Englisch. Zahlen werden passend angezeigt (z. B. 87,9 oder 87.9), eingeben kannst du beides. Selbst angelegte Namen von Steinen und Haltern werden nicht übersetzt.

## Begriffe und Maße

| Zeichen | Name | Erklärung |
| --- | --- | --- |
| Gerät | Schleifmaschine | speichert Bar-Ø und Messpunkte (Topbar, Frontbar); Vorgabe Tormek T-4 |
| D | Scheibendurchmesser | aktueller Durchmesser des Steins; R = D/2 |
| L | Länge | Innenkante des Hakens bis zur Schneide, parallel zum Halter |
| α | Schleifwinkel | Winkel pro Seite zwischen der Auflagefläche des Halters und der Scheibentangente an der Schneide |
| Δq | Versatz quer | Höhe der Schneide über der Fläche, mit der der Halter auf der Bar liegt. Messen: Halter mit Stück so an eine Tischkante legen, wie er auf der Bar liegt, und die Höhe der Schneide über dem Tisch messen. |
| r | Bar-Radius | halber Bar-Durchmesser |
| Δl | Extra-Versatz längs | Korrektur, falls L nicht ab Hakeninnenkante gemessen wird, normalerweise 0 |
| T / A / F | Einstellmaß | Ergebnis für Topbar, Radial oder Frontbar |

## So wird gerechnet

> **Ausführlich und anschaulich erklärt**, mit Zeichnungen und einer kompletten Beispielrechnung: [Wie SharpAngle rechnet – Schritt für Schritt](docs/calculation.de.md)

Der Halter liegt auf der Bar und hakt dahinter. Deshalb liegt die Mitte der Bar um r unter der Auflagefläche und um r vor der Hakeninnenkante:

```math
L' = L - r + \Delta l \qquad h = r + \Delta q
```

Abstand d zwischen Scheibenmitte und Bar-Mitte:

```math
d = \sqrt{\left(L'\cos\alpha + h\sin\alpha\right)^2 + \left(R + L'\sin\alpha - h\cos\alpha\right)^2}
```

Daraus ergeben sich die drei Einstellmaße. P ist der jeweilige Messpunkt relativ zur Scheibenmitte, x nach rechts und y nach oben:

```math
T = \sqrt{d^2 - x_P^2} + r - y_P \quad\text{(Topbar)}
```
```math
A = d - R + r \quad\text{(Radial)}
```
```math
F = \sqrt{d^2 - y_F^2} + r - x_F \quad\text{(Frontbar)}
```

Der Winkel hängt nur von d ab. Wo die Bar um die Scheibe herum steht, spielt keine Rolle. Deshalb führen alle drei Messarten zum gleichen Schliff.

**Faustregeln** (Topbar, Ø 200, L 140, 15°): 1° mehr Winkel macht etwa 1,3 mm mehr Abstand. 0,5 mm Messfehler entsprechen etwa 0,4°. 1 mm Fehler beim Versatz quer macht etwa 0,4° aus.

## Speichern

Alles wird automatisch gespeichert, sobald du etwas änderst: Steine, Geräte, Halter, Lieblingswinkel, die letzten Werte und die Messart. Die Daten bleiben auf deinem Gerät, es wird nichts ins Internet geschickt.

- **Android-App:** Beim **Deinstallieren** gehen die Daten verloren, beim **Aktualisieren** bleiben sie erhalten.
- **Browser:** Jeder Browser speichert seine eigenen Werte, siehe [Im Browser nutzen](#im-browser-nutzen).

## Im Browser nutzen

Adresse: **[fnfid.github.io/sharpening-angle-calculator](https://fnfid.github.io/sharpening-angle-calculator/)**

Die Webseite kann alles, was die Android-App kann: die Zeichnung, die drei Messarten, Steine, Geräte, Halter, Lieblingswinkel und die 10 Sprachen. Sie ist kostenlos und zeigt keine Werbung. Es gibt keine Anmeldung und keine Cookies.

**Ohne Internet:** Nach dem ersten Aufruf merkt sich der Browser die Seite. In der Werkstatt ohne Netz öffnest du sie einfach wieder. Hast du wieder Internet, lädt sie beim nächsten Öffnen automatisch die neueste Version.

**Wie eine App auf den Startbildschirm legen:** Dann startet sie mit eigenem Symbol und ohne Adressleiste.

- **iPhone und iPad (Safari):** Seite öffnen, unten auf das Teilen-Symbol (Quadrat mit Pfeil) tippen, dann **Zum Home-Bildschirm** und **Hinzufügen**.
- **Android (Chrome):** Seite öffnen, oben rechts auf das Menü **⋮** tippen, dann **Zum Startbildschirm hinzufügen** oder **App installieren**.
- **PC (Chrome oder Edge):** In der Adressleiste rechts auf das Symbol **Installieren** klicken.

**Gespeicherte Werte:** Jeder Browser auf jedem Gerät speichert seine eigenen Steine, Geräte und Winkel. Webseite und Android-App teilen ihre Daten nicht. Löschst du die Browserdaten („Verlauf und Websitedaten löschen“), sind die Werte weg. Im privaten Modus bzw. Inkognito-Modus wird nichts dauerhaft gespeichert.

**Ganz unten auf der Seite** findest du Links zur Android-App, zum Quellcode und zur [Erklärung der Berechnung](docs/calculation.de.md).

## Installieren und aktualisieren

**Installieren:** Unter [Releases](../../releases) die neueste `SharpAngle.apk` aufs Handy laden und öffnen. Android fragt einmal, ob du Apps aus dieser Quelle zulassen willst.

**Aktualisieren:** Die ganze Oberfläche steckt in einer Datei, `app/src/main/assets/index.html`. Neue Version dort hochladen (Add file → Upload files → Commit changes). GitHub baut die App automatisch unter [Actions](../../actions) und legt sie unter Releases ab. Die neue APK über die alte installieren, nicht vorher deinstallieren.

**Webseite aktualisieren:** Die Browser-Version steckt in `docs/index.html`. Neue Version dort hochladen. GitHub Pages veröffentlicht sie nach 1–2 Minuten automatisch. Änderungen nur in `docs/` oder an Beschreibungen (`.md`) bauen keine neue APK.

## Projektaufbau

```
app/
  src/main/assets/index.html   Rechner, Zeichnung, Bedienung (HTML + JavaScript)
  src/main/java/…/MainActivity.java   zeigt die Seite in einer WebView an
  src/main/res/                App-Symbol, Farben, Name
  build.gradle                 Bau-Einstellungen, Versionsnummer
  debug.keystore               fester Schlüssel, damit Updates über die alte Version passen
.github/workflows/build-apk.yml   baut die APK, wenn sich die App ändert
docs/
  index.html                   Browser-Version (GitHub Pages), mit Beschreibung für Suchmaschinen
  sw.js                        sorgt dafür, dass die Webseite ohne Internet läuft
  manifest.webmanifest, icon*  Name und Symbol für den Startbildschirm
  sitemap.xml                  Seitenliste für Suchmaschinen
  calculation.de.md / .en.md   Erklärung der Berechnung
  *.png, en/, calc/            Bilder für die Beschreibungen
```

## Hinweise

- Die Winkelangaben unter „Mehr“ sind übliche Richtwerte. Angaben des Werkzeugherstellers gehen vor.
- Prüfe neue Einstellungen mit dem Filzstift-Test, bevor du viel Material abnimmst.
- Die Berechnung setzt voraus, dass die Schneide an der Scheibe anliegt und L, Δq und D richtig gemessen sind.
- Nutzung auf eigene Verantwortung, ohne Gewähr.
- SharpAngle ist ein privates Projekt und nicht mit Tormek AB verbunden. Tormek ist eine Marke der Tormek AB.

## Lizenz

Veröffentlicht unter der [MIT-Lizenz](LICENSE). Kurz gesagt: Jeder darf die App kostenlos nutzen, kopieren, verändern und weitergeben, solange der Lizenztext mitgegeben wird. Die Software wird ohne jede Gewährleistung bereitgestellt. Maßgeblich ist der englische Originaltext in der Datei LICENSE.

---

Dieses Projekt wurde mit [Claude](https://claude.ai) von Anthropic erstellt.
