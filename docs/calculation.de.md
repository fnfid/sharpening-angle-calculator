# Wie SharpAngle rechnet – Schritt für Schritt erklärt

**Deutsch** · [English](calculation.en.md) · [Zurück zur Beschreibung](https://github.com/fnfid/sharpening-angle-calculator/blob/main/README.md)

Diese Seite erklärt, wie SharpAngle aus deinen Eingaben den Abstand für die Bar berechnet und woher die Formel kommt. Du brauchst dafür nur ein bisschen Schulmathematik: den Satz des Pythagoras sowie Sinus und Kosinus. Was die beiden bedeuten, wird unterwegs erklärt.

## Inhalt

1. [Die Frage](#1-die-frage)
2. [Das Bild vereinfachen](#2-das-bild-vereinfachen)
3. [Was genau ist der Schleifwinkel?](#3-was-genau-ist-der-schleifwinkel)
4. [Wo sitzt die Mitte der Bar?](#4-wo-sitzt-die-mitte-der-bar)
5. [Die Bar-Mitte im Koordinatensystem](#5-die-bar-mitte-im-koordinatensystem)
6. [Der Abstand d mit Pythagoras](#6-der-abstand-d-mit-pythagoras)
7. [Warum nur d zählt](#7-warum-nur-d-zählt)
8. [Von d zum Messwert: Topbar, Radial, Frontbar](#8-von-d-zum-messwert-topbar-radial-frontbar)
9. [Ein Beispiel komplett durchgerechnet](#9-ein-beispiel-komplett-durchgerechnet)
10. [Die Gegenprobe: vom Abstand zum Winkel](#10-die-gegenprobe-vom-abstand-zum-winkel)
11. [Wie empfindlich ist das Ergebnis?](#11-wie-empfindlich-ist-das-ergebnis)
12. [Was die Rechnung annimmt](#12-was-die-rechnung-annimmt)

## 1. Die Frage

Das Schleifstück liegt in einem Halter, der Halter liegt auf der Bar, und die Schneide berührt die Schleifscheibe. Je weiter die Bar von der Scheibe weg ist, desto steiler steht das Schleifstück und desto größer wird der Schleifwinkel.

Die Frage lautet also: **In welchem Abstand muss die Bar stehen, damit genau der gewünschte Winkel herauskommt?**

## 2. Das Bild vereinfachen

Für die Rechnung brauchen wir nur ein paar Punkte und Längen:

![Das Modell: Scheibe, Schleifstück, Bar](calc/fig1-model.png)

| Zeichen | Bedeutung |
| --- | --- |
| **O** | Mitte der Schleifscheibe |
| **R** | Radius der Scheibe, also der halbe Durchmesser: R = D / 2 |
| **E** | die Schneide, also der Punkt, an dem das Schleifstück die Scheibe berührt |
| **B** | Mitte der Bar |
| **r** | Radius der Bar (halber Bar-Durchmesser) |
| **L** | Länge von der Innenkante des Hakens bis zur Schneide |
| **α** | der Schleifwinkel |
| **d** | Abstand von der Scheibenmitte O bis zur Bar-Mitte B |

Die Scheibe ist ein Kreis, das Schleifstück eine gerade Linie und die Bar ein kleiner Kreis. Mehr braucht es nicht.

## 3. Was genau ist der Schleifwinkel?

Stell dir eine Linie vor, die die Scheibe im Punkt E nur berührt, ohne in sie hineinzuschneiden. Das ist die **Tangente**. Sie steht immer genau rechtwinklig (90°) zur Linie von der Scheibenmitte O zum Punkt E.

![Tangente und Schleifwinkel](calc/fig2-tangent.png)

Der **Schleifwinkel α** ist der Winkel zwischen dieser Tangente und dem Schleifstück. Genauer: zwischen der Tangente und der Auflagefläche des Halters, denn die bestimmt, wie das Stück liegt.

Ein Vergleich aus dem Alltag: Ein Lineal, das schräg an einen Ball gelehnt wird, steht zur Ballfläche in einem bestimmten Winkel. Je weiter man das hintere Ende anhebt, desto steiler wird der Winkel. Genau das macht die Bar mit dem Schleifstück.

## 4. Wo sitzt die Mitte der Bar?

Der Halter liegt mit seiner Unterseite **oben auf der Bar** und greift mit dem rechtwinkligen Haken **hinter die Bar**. Die Bar berührt den Halter also an zwei Stellen, im Bild die beiden orangen Punkte.

![Haken auf der Bar](calc/fig3-hook.png)

Daraus folgen zwei einfache Verschiebungen:

- **Längs:** Die Hakeninnenkante berührt die Bar. Die Bar-Mitte liegt deshalb um den Bar-Radius r **vor** der Hakeninnenkante. Weil L bis zur Hakeninnenkante gemessen wird, ist der Abstand von der Schneide bis zur Bar-Mitte, entlang des Schleifstücks gemessen, **L′ = L − r**.
- **Quer:** Die Auflagefläche berührt die Bar oben. Die Bar-Mitte liegt deshalb um r **unter** der Auflagefläche. Die Schneide liegt aber oft höher als die Auflagefläche, zum Beispiel weil das Messer auf einem Halter liegt. Diesen Höhenunterschied nennt die App **Versatz quer Δq**. Insgesamt liegt die Bar-Mitte also um **h = r + Δq** unter der Linie durch die Schneide.

Den „Extra-Versatz längs“ Δl aus den Einstellungen rechnet die App bei L′ einfach dazu: L′ = L − r + Δl. Normalerweise ist er 0.

## 5. Die Bar-Mitte im Koordinatensystem

Jetzt legen wir ein Koordinatensystem an: Die Scheibenmitte O ist der Nullpunkt, x zeigt nach rechts und y nach oben. Wir drehen das Bild so, dass die Schneide E genau oben auf der Scheibe liegt. Dann hat E die Koordinaten **(0 | R)**, und die Tangente ist waagerecht.

![Die Bar-Mitte im Koordinatensystem](calc/fig4-coordinates.png)

*(Zeichnung nicht maßstäblich, h ist zur Verdeutlichung übertrieben groß.)*

Von E kommst du in zwei Schritten zur Bar-Mitte B:

1. **Blauer Pfeil:** um L′ entlang des Schleifstücks, also schräg nach rechts oben im Winkel α.
2. **Oranger Pfeil:** um h senkrecht dazu, zur Scheibe hin.

Wie weit ein schräger Pfeil nach rechts und nach oben führt, sagen **Kosinus** und **Sinus**:

- Ein Pfeil der Länge L′ im Winkel α geht **L′ · cos α nach rechts** und **L′ · sin α nach oben**.
- Bei 15° ist cos α ≈ 0,966 und sin α ≈ 0,259. Ein 134 mm langer Pfeil geht also knapp 130 mm nach rechts und knapp 35 mm nach oben.

Der zweite Pfeil (Länge h) steht senkrecht zum ersten und zeigt nach rechts unten. Er geht **h · sin α nach rechts** und **h · cos α nach unten**.

Zählt man alles zusammen, liegt B bei:

```math
x = L' \cos\alpha + h \sin\alpha
```
```math
y = R + L' \sin\alpha - h \cos\alpha
```

Das R in der zweiten Zeile kommt daher, dass wir bei E starten, und E liegt bereits auf Höhe R.

## 6. Der Abstand d mit Pythagoras

Der Weg von O nach B, die Strecke x nach rechts und die Strecke y nach oben bilden ein rechtwinkliges Dreieck. Nach **Pythagoras** gilt deshalb:

```math
d = \sqrt{x^2 + y^2}
```

Eingesetzt ergibt das die Formel, die in der App steht:

```math
d = \sqrt{\left(L'\cos\alpha + h\sin\alpha\right)^2 + \left(R + L'\sin\alpha - h\cos\alpha\right)^2}
```

**Kleiner Sonderfall:** Wäre h = 0, also die Bar-Mitte genau auf der Linie durch die Schneide, würde die Formel zu d² = R² + L′² + 2·R·L′·sin α zusammenschrumpfen. Das ist der aus der Schule bekannte Kosinussatz im Dreieck O–E–B.

## 7. Warum nur d zählt

Bisher haben wir die Schneide oben auf die Scheibe gelegt. An der echten Maschine steht die Bar aber irgendwo: oben, schräg oder seitlich.

Dreht man das ganze Bild um die Scheibenmitte O, ändert sich an Winkeln und Längen nichts. Die Scheibe ist ja rund. Der Schleifwinkel hängt deshalb **nur vom Abstand d** zwischen Scheibenmitte und Bar-Mitte ab. Alle Bar-Positionen auf dem gestrichelten Kreis mit Radius d ergeben denselben Winkel:

![Gleicher Abstand d, gleicher Winkel](calc/fig5-rotation.png)

Deshalb können die drei Messarten Topbar, Radial und Frontbar alle denselben Schliff liefern. Sie unterscheiden sich nur darin, wo die Bar steht und wie man nachmisst.

## 8. Von d zum Messwert: Topbar, Radial, Frontbar

Den Abstand d von Mitte zu Mitte kann man an der Maschine schlecht direkt messen. Die App rechnet ihn deshalb in ein Maß um, das man mit Messschieber oder Lineal greifen kann:

![Die drei Messarten](calc/fig6-measuring.png)

**Topbar:** Die Bar steht senkrecht über einem festen Messpunkt P, der x<sub>P</sub> = 50 mm rechts und y<sub>P</sub> = 20 mm über der Scheibenmitte liegt. Die Bar-Mitte liegt also bei x = x<sub>P</sub>. Wie hoch sie liegt, sagt Pythagoras, denn d ist die schräge Seite des Dreiecks aus x<sub>P</sub> und der gesuchten Höhe: Höhe = √(d² − x<sub>P</sub>²). Gemessen wird senkrecht von P bis zur Oberkante der Bar. Deshalb kommt der Bar-Radius r dazu, und die Höhe des Messpunkts y<sub>P</sub> wird abgezogen:

```math
T = \sqrt{d^2 - x_P^2} + r - y_P
```

**Radial:** Gemessen wird auf der Linie von der Scheibenmitte zur Bar, von der Scheibenoberfläche bis zur Oberseite der Bar. Von O bis zur Oberfläche sind es R, bis zur Bar-Oberseite d + r. Also:

```math
A = d + r - R
```

**Frontbar:** Die Bar liegt waagerecht rechts von einem Messpunkt, der x<sub>F</sub> = 65 mm rechts und y<sub>F</sub> = 30 mm über der Scheibenmitte liegt. Diesmal ist die Höhe bekannt (y<sub>F</sub>) und die Entfernung nach rechts gesucht: √(d² − y<sub>F</sub>²). Gemessen wird waagerecht bis zur rechten Außenkante der Bar:

```math
F = \sqrt{d^2 - y_F^2} + r - x_F
```

Die Lage der Messpunkte gehört zum Gerät und lässt sich in der App unter **Einstellungen** → **Gerät** an deine Maschine anpassen. Vorgegeben sind die Werte für die Tormek T-4.

## 9. Ein Beispiel komplett durchgerechnet

**Eingaben:** Scheibe Ø 200 mm, L = 140 mm, α = 15°, Bar Ø 12 mm, Messerhalter mit Δq = 6 mm, Messart Topbar.

| Schritt | Rechnung | Ergebnis |
| --- | --- | --- |
| Radius Scheibe | R = 200 / 2 | 100 mm |
| Radius Bar | r = 12 / 2 | 6 mm |
| Länge bis Bar-Mitte | L′ = 140 − 6 | 134 mm |
| Abstand quer | h = 6 + 6 | 12 mm |
| Sinus, Kosinus | sin 15° · cos 15° | 0,2588 · 0,9659 |
| x | 134 · 0,9659 + 12 · 0,2588 = 129,43 + 3,11 | 132,54 mm |
| y | 100 + 134 · 0,2588 − 12 · 0,9659 = 100 + 34,68 − 11,59 | 123,09 mm |
| d | √(132,54² + 123,09²) = √(17 567 + 15 151) = √32 718 | 180,88 mm |
| Höhe der Bar-Mitte über O | √(180,88² − 50²) = √(32 718 − 2 500) | 173,83 mm |
| **Topbar** | T = 173,83 + 6 − 20 | **159,8 mm** |

Zum Vergleich mit denselben Eingaben: **Radial** A = 180,88 + 6 − 100 = 86,9 mm, **Frontbar** F = √(180,88² − 30²) + 6 − 65 = 178,38 − 59 = 119,4 mm.

Genau diese Werte zeigt die App bei diesen Eingaben an.

## 10. Die Gegenprobe: vom Abstand zum Winkel

Unter „Mehr“ kannst du einen gemessenen Abstand eingeben und bekommst den Winkel heraus. Rückwärts lässt sich die Formel nicht einfach umstellen. Die App macht es deshalb wie beim Zahlenraten:

1. Sie probiert den Winkel in der Mitte des möglichen Bereichs (0–89°) und rechnet den Abstand dazu aus.
2. Ist der berechnete Abstand zu groß, muss der Winkel kleiner sein. Die obere Hälfte fällt weg. Ist er zu klein, fällt die untere Hälfte weg.
3. Das wiederholt sie 60-mal. Danach ist der Bereich so klein, dass der Winkel auf viel mehr Stellen genau ist, als man je braucht.

Das geht, weil der Abstand mit steigendem Winkel immer größer wird. Zu jedem Abstand gehört also genau ein Winkel.

## 11. Wie empfindlich ist das Ergebnis?

Für das Beispiel oben (Topbar, Ø 200, L 140, 15°, Bar Ø 12, Δq 6 mm):

| Wenn sich das ändert … | … ändert sich der Topbar-Wert T um etwa |
| --- | --- |
| Winkel + 1° | + 1,3 mm |
| Länge L + 1 mm | + 0,9 mm |
| Scheiben-Ø − 1 mm (Abnutzung) | − 0,35 mm |

Bei Topbar wird T kleiner, wenn die Scheibe kleiner wird. Der Messpunkt P sitzt fest zur Scheibenmitte, die kleinere Scheibe braucht aber eine Bar, die näher an der Mitte steht. Deshalb nach dem Abrichten den neuen Durchmesser eintragen.

Und umgekehrt:

- **0,5 mm Messfehler** an der Bar entsprechen rund **0,4°**.
- **1 mm Fehler beim Versatz quer** macht ebenfalls etwa **0,4°** aus. Faustregel: Winkelfehler ≈ Versatzfehler ÷ L × 57°.
- Die **Nachkommastelle** des Ergebnisses (0,1 mm ≈ 0,08°) ist deshalb genau genug. Eine zweite Stelle würde nur Genauigkeit vortäuschen.

## 12. Was die Rechnung annimmt

- Die Scheibe ist rund, und ihr Durchmesser ist aktuell gemessen.
- Die Bar ist rund, und der Halter liegt flach auf ihr und hakt dahinter.
- Die Schneide berührt die Scheibe in einem Punkt, und der Winkel wird dort gemessen. Dass ein runder Stein die Fase leicht hohl schleift, ändert den Winkel an der Schneide nicht.
- α wird gegen die Auflagefläche des Halters gerechnet, pro Seite.
- L und Δq sind so gemessen, wie es die App beschreibt: L von der Hakeninnenkante bis zur Schneide, Δq als Höhe der Schneide über der Auflagefläche.

Stimmt eine dieser Annahmen nicht, zeigt die Filzstift-Probe aus der App sofort, ob der Winkel passt.

---

[Zurück zur Beschreibung](https://github.com/fnfid/sharpening-angle-calculator/blob/main/README.md)
