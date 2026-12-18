# Projekt 1

28.8 bis 18.09

## Grob-Planung

Ich mache einen Website über mich (Personal Portfolio Website). Ich brauche ihn für meine Modelling-Karierre. 
Der Website soll aus mehreren Bereichen bestehen ("Home", "About", "Modeling", "Dance", "IT" und "Contact")

Das habe ich schon gemacht:


https://github.com/user-attachments/assets/7afc4211-b305-4c4e-97e8-df23282779f4




## 28.8.2026
Ziele:
- [x] Struktur der Website planen (welche Bereiche die Website haben soll)
- [x] Projekt vorbereiten (Github Repository)
- [x] HTML Grundstruktur erstellen (erste Bereiche der Website einfügen)
- [x] Design mit CSS beginnen (Schriftarten, Farben, Positionen bestimmen)

Gemacht:
- Struktur geplant und Bereiche ("Home", "About", "Modeling", "Dance", "IT", "Contact");
```
<nav class="navbar">
<div class="logo">Daria</div>

    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#modeling">Modeling</a>
        <a href="#dance">Dance</a>
        <a href="#it">IT</a>
        <a href="#contact">Contact</a>
    </div>
</nav>
```
Startseite mit meinem Namen und kurzen Beschreibung erstellt;

- Github Repository;
  
- HTML, CSS und Java Grundstruktur erstellt ('index.html', 'style.css', 'script.js');
  
- CSS mit HTML verbunden (```<link rel="stylesheet" href="style.css">```) ;
  
- JavaScript Datei verbunden (```<script src="script.js"></script>```);
  
- Schriftarten (Arial, sans-serif), Farben (#f7f7f7 (hell grau) und #fafafa (weiss))
  Positionen
  ```
  .hero {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  }
  ```


## 4.9.2026
Ziele:
- [x] Inhalte vorbereiten (kurze texte schreiben, Bilder suchen);
- [x] HTML Bereich "About me" erstellen;
- [X] Bilder einfügen;
- [X] Design mit CSS verbessern (einheitliches Design, Bilder passend darstellen etc);
- [X] Website testen, Fehler korrigieren.

Gemacht:
- "About me" Bereich erstellt;
- Text über mich eingefügt;
- Ein eigenes Bild in die Website eingebaut
```
  <div class="about-image">
    <img src="IFSR26_14.jpg" alt="Photo of Daria">
  </div>
```

  Wichtige Fehler bei mir:
  Falsch:
```
<div class="about-image">
</div>

<img src="IFSR26_14.jpg" alt="Photo of Daria">
```
  
Das Bild zuerst falsch eingebaut, weil der "img" Tag war ausserhalb von ".about-image", deshalb funktionierten die CSS Regeln für das Bild nicht. 

Korrigiert:
```
<div class="about-image">
    <img src="IFSR26_14.jpg" alt="Photo of Daria">
</div>
```


- Bildgrösse und Darstellung angepasst:
```
 .about-image {
    width: 320px;
    height: 500px;
}

.about-image img {
    width: 100%;
    height: 100%;
    object-fit: contain;
}
```

- Layout für "About Me" mit Flexbox erstellt:
```
 .about-container {
    max-width: 1100px;
    width: 100%;
    margin: 0 auto;

    display: flex;
    gap: 50px;
    align-items: center;
    justify-content: center;
}
```

- Passende Darstellung für Handys begonnen:
```
 @media (max-width: 786px) {
    .about-container {
        flex-direction: column;
        gap: 40px;
    }
}
```
Dadurch werden Text und Bilder auf kleinen Bildschirmen untereinander angezeigt. 

## 11.09.2026
Ziele:
- [x] Website mit Github Pages veröffentlichen;
- [x] Darstellung für Handys testen;
- [x] Modeling Bereich beginnen;
- [x] Galerie für "Modeling" vorbereiten.

Gemacht:
- Website mit Github pages veröffentlicht; Dabei gelernt, dass die Hauptdatei 'index.html' heissen muss und dass Dateipfade auf GitHub korrekt sein müssen. 
- Einen Fehler mit dem Bildpfad gefunden
```
  <img src="images/IFSR26_14.jpg">
```
 funktioniert nur, wenn das Bild wirklich im Ordner images liegt. Da mein Bild direkt neben index.html liegt verwende ich:
  ```
  <img src="IFSR26_14.jpg" alt="Photo of Daria">
```
- Navigation, Schriftgrössen und Layout für kleinere Bildschirme angepasst
  
```
  @media (max-width: 786px) {

    .navbar {
        padding: 20px;
        flex-direction: column;
        gap: 15px;
    }

    .hero h1 {
        font-size: 42px;
    }

    .about-container {
        flex-direction: column;
    }

}
```


- Modeling Bereich erstellt und dabei einen html Fehler gefunden
  Falsch: </section class="modeling" id="modeling">
  Das war falsch, weil ein schliessender </section> Tag keine Klasse oder ID bekommt. 

  Korrekt:
```
  </section>
<section class="modeling" id="modeling">
```

Danach konnte die Website wieder normal nach unten gescrollt werden. 


- Galerie für 'Modeling' vorbereitet.


## 18.09
Ziele:
- [ ] Modeling Galerie mit Bilder füllen;
- [ ] Modeling Bereich optisch verbessern;
- [ ] Dance Bereich erstellen;
- [ ] Erste Java Script Funktion einbauen;
- [ ] Navigation und Scroll Verhalten verbessern;
- [ ] Fehler korrigieren

Gemacht zu Hause am 11.09:
- Drei einfache Modeling Bilder in die Gallerie einfügen:
```
 <div class="modeling-gallery">
    <img src="model1.jpg" alt="Modeling photo">
    <img src="model2.jpg" alt="Modeling photo">
    <img src="model3.jpg" alt="Modeling photo">
</div>
```

- Bilder mit CSS einheitlich darstellen
      

## 16.10
Ziele:
- [ ] Weiter an meiner persönlichen website arbeiten;
- [ ] HTML-Struktur kontrollieren und Fehler korrigieren;
- [ ] Modeling-Bereich weiterentwickeln;
- [ ] Dance-Bereich vorbereiten;
- [ ] Grundlagen von Random in C# lernen;

Gemacht:
- Zuerst habe ich nochmals die HTML-Struktur kontrolliert. Dabei habe ich gemerkt, dass schon kleine Fehler bei <section> oder <div> einen grossen Einfluss auf die ganze Website haben können.
Zum Beispiel hatte ich beim Modeling-Bereich zuerst einen falschen Section-Tag:
```
</section class="modeling" id="modeling">
```
Danach habe ich ihn korrigiert:
```
</section>
<section class="modeling" id="modeling">
```
Dadurch funktioniert auch der Link Modeling in meiner Navigation wieder richtig.
Meine Navigation verbindet jetzt die verschiedenen Bereiche der Website:
```
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#modeling">Modeling</a>
<a href="#dance">Dance</a>
<a href="#it">IT</a>
<a href="#contact">Contact</a>
```
- Ich habe auch weiter am Modeling Bereich gearbeitet. Dort habe ich eine Galerie mit mehreren Bildern erstellt.
```
<div class="modeling-gallery">

    <div class="gallery-box">
        <img src="image1.jpg" alt="Modeling photo 1">
    </div>

    <div class="gallery-box">
        <img src="image2.jpg" alt="Modeling photo 2">
    </div>

    <div class="gallery-box">
        <img src="image3.jpg" alt="Modeling photo 3">
    </div>

</div>
```
Am Anfang hatten die Bilder verschiedene Grössen, weil die originalen Fotos unterschiedliche Formate haben. Deshalb habe ich sie mit CSS in gleich grosse Bereiche angepasst. 
```
.gallery-box {
    height: 560px;
    overflow: hidden;
}

.gallery-box img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
}
```
Jetzt sieht die Galerie viel besser und ordentlicher aus. 

- Danach habe ich mit dem nächsten Bereich der Website angefangen: 'Dance'.
Dort habe ich bereits einen Titel, einen kurzen Text und 2 Plätze für Tanzbilder erstellt
```
<section class="dance" id="dance">

    <div class="dance-container">

        <div class="dance-header">
            <p class="section-label">Dance</p>
            <h2>My passion for dance</h2>
        </div>

    </div>

</section>
```
Die richtige Tanzbilder möchte ich später noch auswählen und hinzufügen. 

- Neben meiner Website habe ich mich heute auch mit C# beschäftigt. Ich habe Klasse Random kennengelernt. Ein einfaches Beispiel:
```
Random random = new Random();

int computerzahl = random.Next(1, 51);
```
Damit erstellt das Programm eine zufällige Zahl zwischen 1 und 50. 
Danach habe ich versucht, diese Funktion in ein kleines Programm einzubauen, bei dem der Benutzer eine Zahl eingeben muss. 
```
Console.WriteLine("Position eingeben: ");
int guesser = Convert.ToInt32(Console.ReadLine());
```
Damit kann das Programm die Eingabe vom Benutzer lesen und als int speichern. 
Ich habe auch mit while-Schleife gearbeitet:
```
while (guesser != computerzahl)
{
    // weitere Versuche
}
```
Die Schleife läuft so lange weiter, bis die eingegebene Zahl mit der zufälligen Zahl übereinstimmt. 


## 23.10
Ziele:
- [ ] C# Randomizer weiter lernen;
- [ ] Mit Math.Abs() arbeiten;
- [ ] Hinweise abhängig von der Entfernung programmieren;
- [ ] Fehler suchen und korrigieren;
- [ ] So lange probieren den Randomizer Code zu schreiben, bis ich es ohne Fehler und ganz selbständig schreiben kann. 

Gemacht:
- Zuerst musste ich die Entfernung zwischen der eingegebenen Zahl und der zufälligen Zahl berechnen:
  ```
  int entfernung = Math.Abs(guesser - computerzahl);
  ```
Mit Math.Abs() bekomme ich immer positive Zahl. Das ist wichtig, weil die Entfernung nicht negativ sein soll. 

- Danach habe ich verschiedene Bedingungen eingebaut:
```
  if (entfernung > 15)
{
    Console.WriteLine("Sehr weit weg!");
}
else if (entfernung >= 6)
{
    Console.WriteLine("Du kommst näher!");
}
else if (entfernung >= 1)
{
    Console.WriteLine("Sehr heiss!");
}
else
{
    Console.WriteLine("Schatz gefunden!");
}
```
Dadurch reagiert das Programm unterschiedlich, je nachdem wie weit die eingegebene Zahl von der richtigen Zahl entfernt ist. 

- Meine Fehler:
zuerst habe ich nicht ganz verstanden, wo die Berechnung von 'entfernung' stehen muss. Später habe ich gemerkt, dass sie nach jeder neuen Eingabe neu berechnet werden muss. Ausserdem habe ich manchmal einige { oder } vergessen.
 

## 30.10
Ziele:
- [ ] Einen Versuchszähler einbauen, damit das Programm zählt, wie viele Eingaben der Benutzer braucht;
- [ ] Eine maximale Anzahl von Versuchen festlegen und danach das Spiel beenden oder die richtige Zahl anzeigen;
- [ ] Den IT Bereich meiner Website weiter ausbauen und neue Inhalte ergänzen;
- [ ] Mit dem Contact Bereich anfangen und die Navigation sowie das Design weiter verbessern. 

Gemacht:
- Randomizer weiterentwicklung. Ich habe einen Versuchszähler eingebaut, damit das Programm zählt, wie viele Versuche der Benutzer braucht.
Dafür habe ich zuerst eine neue Variable erstellt:
```
int versuche = 0;
```
Danach habe ich in der Schleife nach jeder Eingabe den Zähler erhöht. 
```
versuche ++;
```
So kann das Programm am Ende anzeigen, wie viele Versuche man gebraucht hat. Zum Beispiel:
```
Console.WriteLine("Du hast " + versuche + " Versuche gebraucht.");
```

- Danach habe ich an meiner Website weitergearbeitet. Ich habe den IT Bereich weiter ausgebaut und dort mehr Informationen über meine Schule und meine ersten IT Projekte ergänzt. Ich habe auch einen kleinen Untertitel eingebaut:
  ```
  <h3>My school has history.</h3>
  ```
  Danach habe ich den Text über die Alte Kanti ergänzt. Ich plane noch ein Paar Infos auch über den BBB hinzufügen.

- Ich habe auch nochmals die Navigation kontrolliert und geprüft, ob die Links zu den verschiedenen Bereichen richtig funktionieren.
  Zum Beispiel:
```
<a href="#home">Home</a>
<a href="#about">About</a>
<a href="#modeling">Modeling</a>
<a href="#dance">Dance</a>
<a href="#it">IT</a>
<a href="#contact">Contact</a>
```


## 06.11
Ziele:
- [ ] Beim C# Randomizer eine Möglichkeit einbauen, das Spiel nach dem Ende nochmals neu zu starten;
- [ ] Die Ausgabe vom Randomizer verbessern, damit der Benutzer am Ende klar sieht, ob er gewonnen oder verloren hat und wie viele Versuche gebraucht wurden;
- [ ] Den Contact Bereich meiner persönlichen Website fertigstellen;
- [ ] Im IT Bereich ein weiteres kleines Projekt oder eine Beschreibung von meinen bisherigen Informatik Aufgaben ergänzen;
- [ ] Das Design der Website weiter verbessern und kontrollieren, ob alle Bereiche auf dem Handy und auf dem Laptop gut aussehen.

Gemacht:

Heute habe ich zuerst wieder an meinem C# Randomizer gearbeitet.
Ich habe versucht, das Programm so zu machen, dass man nach dem Ende noch einmal spielen kann und nicht jedes Mal das Programm neu starten muss. Dafür habe ich nochmals mit Schleifen gearbeitet und geschaut, wie ich die Antwort vom Benutzer speichern kann.
```
Console.WriteLine("Willst du nochmal spielen? ja/nein");
string antwort = Console.ReadLine();
```
Ich habe auch die Ausgabe am Ende verbessert. Jetzt soll man besser sehen, ob man gewonnen oder verloren hat und wie viele Versuche man gebraucht hat.
```
Console.WriteLine("Du hast gewonnen!");
Console.WriteLine("Versuche: " + versuche);
```

Danach habe ich an meiner persönlichen *Website* weitergearbeitet.

Ich habe den IT-Bereich weiter ausgebaut und dort mehr Informationen über meine Schule und meine ersten Projekte ergänzt. Ich möchte dort später nicht nur meine Website zeigen, sondern auch kleine C# Projekte.

Zum Beispiel habe ich einen kleinen Untertitel eingefügt:
```
<h3>My school has history.</h3>
```
Ich habe auch weiter an der Struktur von der Website gearbeitet und kontrolliert, ob die Navigation richtig zu den einzelnen Bereichen führt.

Zum Beispiel:
```
<a href="#modeling">Modeling</a>
<a href="#dance">Dance</a>
<a href="#it">IT</a>
```
Damit die Links funktionieren, müssen die IDs bei den Bereichen genau gleich heissen:
```
<section class="modeling" id="modeling">
<section class="dance" id="dance">
<section class="it" id="it">
```
Ausserdem habe ich nochmals kontrolliert, wie die Website auf dem Handy aussieht. Bei kleineren Bildschirmen sollen die Inhalte untereinander stehen und nicht aus dem Bildschirm rausgehen.

Dafür benutze ich zum Beispiel:
```
@media (max-width: 786px) {
    .project-cards {
        grid-template-columns: 1fr;
    }
}
```

## 13.11
Ziele:
Arbeit an einem Schulprojekt BOONDLY. BONDLY ist unser (Dasha, Emma, Angelina) Schulprojekt, das wir im Informatikunterricht zusammen entwickeln. Es ist eine Webanwendung, die wir mit C# und Blazor erstellen.

Mit BOONDLY kann man den Marchzins und die Rendite einer Anleihe berechnen.

Der Marchzins zeigt, wie viel Zins zwischen zwei Daten angefallen ist. Die Rendite zeigt, wie viel man mit der Anleihe gewonnen oder verloren hat, in Prozent.

Wenn man die Zahlen ändert, sieht man sofort das neue Ergebnis. Das Info-Symbol erklärt die Rechnung. Man kann das Ergebnis als Datei herunterladen oder die Eingaben zurücksetzen.

Meistens ich arbeite Schritt für Schritt an den Funktionen, am Design und daran, dass die Ergebnisse auf der Webseite richtig angezeigt werden. Das Projekt speichern und verwalte ich über GitHub, damit wir gemeinsam daran arbeiten können.

- [ ] die Startseite von BONDLY neu gestalten.
- [ ] ein Beispiel mit einem Schieberegler einbauen. Wenn man die Anzahl der Tage ändert, sieht man sofort den neuen Marchzins.
- [ ] die Datumseingabe vereinfachen. Die Punkte werden automatisch ergänzt.
- [ ] unsere drei Namen auf der Startseite ergänzen.
- [ ] die neue Version auf GitHub Pages veröffentlichen.


Gemacht:
- [ ] Ich habe ein Beispiel mit einem Schieberegler eingebaut. Bei 30 Tagen zeigt er 3 CHF Marchzins an, bei 90 Tagen 9 CHF.
```
<input type="range" min="0" max="90" @bind="tage" @bind:event="oninput" />
<output>@(tage / 10m) CHF</output>

@code {
    int tage = 30;
}
```

- [ ] Ich habe die Datumseingabe verbessert. Bei 05032026 setzt sie die Punkte selbst und ergibt 05.03.2026 .
- [ ] Unten auf der Startseite habe ich unsere Namen ergänzt: Dasha Yakovchuk, Emma Parietti und Angelina Bayeh
- [ ] Ich habe die neue Version auf GitHub Pages veröffentlicht und geprüft, ob sich die Startseite über den öffentlichen Link öffnen lässt.
- [ ] Fehler korrigieren:
```
1. Falscher Variablenname  
Im Schieberegler stand `@bind="tag"`, aber die Variable hiess `tage`. Deshalb konnte das Projekt nicht kompiliert werden. Ich habe `@bind="tag"` zu `@bind="tage"` geändert.

**2. Division mit ganzen Zahlen**  
Im Code stand `tage / 10`. Bei 35 Tagen war das Ergebnis `3` statt `3.50`. Ich habe `tage / 10m` geschrieben. So bleiben die Nachkommastellen erhalten.
```


## 20.11
Ziele:
- [ ] Den Contact-Bereich fertigstellen und dort passende Links oder Kontaktmöglichkeiten einfügen.
- [ ] Den IT-Bereich weiter ergänzen und dort meine bisherigen Projekte und Erfahrungen besser darstellen.
- [ ] Den Dance-Bereich weiter ausbauen und später passende Bilder hinzufügen.
- [ ] Das Design von allen Bereichen nochmals vergleichen und Abstände, Schriftgrössen und Farben einheitlicher machen.
- [ ] Die ganze Website auf Computer und Smartphone testen und Fehler bei Navigation, Bildern oder Darstellung korrigieren.


### Gemacht

Da wir am Mittwoch, 25.11., unsere Präsentation von unserem Programmierprojekt BONDLY haben, habe ich heute vor allem an der Vorbereitung für diese Präsentation gearbeitet.

Ich habe die Präsentation weiter fertig gemacht und geschaut, dass die wichtigsten Teile von unserem Projekt verständlich erklärt werden. Dabei habe ich auch darauf geachtet, dass die Reihenfolge logisch ist und man gut versteht, was BONDLY macht und wie wir es programmiert haben.

Zusätzlich habe ich einen vollständigen Text für die Präsentation geschrieben. Der Text soll uns helfen, beim Präsentieren nichts Wichtiges zu vergessen und die einzelnen Teile von BONDLY gut erklären zu können.

Danach habe ich den Text so aufgeteilt, dass Emma, Angelina und ich daraus unsere eigenen Karteikarten machen können. So kann jede von uns ihren Teil vorbereiten und wir können die Präsentation gemeinsam üben.

Mir war heute vor allem wichtig, dass die Präsentation nicht nur gut aussieht, sondern dass wir auch wirklich erklären können, was wir während dem Projekt gemacht haben, wie unser Programm funktioniert und welche Probleme wir beim Programmieren hatten.

Am Ende habe ich nochmals kontrolliert, ob Präsentation und Text zusammenpassen und ob alle wichtigen Punkte von BONDLY vorkommen.


## 27.11
Ziele:
Da bald die Prüfung im Modul 162 kommt, möchte ich diese Lernperiode hauptsächlich für die Prüfungsvorbereitung benutzen. Das Thema ist sehr wichtig, aber für mich auch nicht ganz einfach. Deshalb möchte ich die Grundlagen nochmals gut durchgehen und besonders die Sachen üben, bei denen ich noch unsicher bin.

- [ ] Die wichtigsten Themen und Grundlagen aus Modul 162 nochmals wiederholen und meine Notizen ordnen.
- [ ] Die Themen, die ich noch nicht ganz verstanden habe, nochmals genauer anschauen und mit Beispielen üben.
- [ ] Praktische Aufgaben aus dem Modul lösen, damit ich nicht nur die Theorie kenne, sondern sie auch anwenden kann.
- [ ] Alte Aufgaben und Übungen nochmals anschauen und meine früheren Fehler verstehen und korrigieren.
- [ ] Am Ende eine kleine Zusammenfassung mit den wichtigsten Regeln, Begriffen und Sachen erstellen, die ich vor der Prüfung unbedingt können muss.

Gemacht:
Zuerst habe ich meine bisherigen Unterlagen und Notizen nochmals angeschaut. Dabei habe ich gemerkt, welche Themen ich schon relativ gut verstanden habe und bei welchen ich noch Probleme habe.
Danach habe ich mich mehr auf die schwierigeren Themen (Datenbanken) konzentriert und versucht, sie mit verschiedenen Beispielen besser zu verstehen. 


## 04.12
Ziele:
- [ ] Die schwierigeren Themen aus Modul 162 nochmals wiederholen und offene Fragen klären
- [ ] Weitere Übungsaufgaben selbstständig lösen und kontrollieren, ob ich den Stoff richtig verstanden habe
- [ ] An meiner persönlichen Website weiterarbeiten und den Contact-Bereich fertigstellen
- [ ] Den Modeling- und Dance-Bereich weiter verbessern, passende Bilder auswählen und das Design anpassen.

Gemacht:
- [ ] 5 Präsentationen angeschaut und 8 Aufgaben gelöst;
- [ ] gut verstanden wie man von konzeptionelles zum logisches Datenmodell kommt;
- [ ] Sich Gedanken gemacht was ich zu den Contact Bereich einfügen will


## 18.12
Ziele:
In letzter Zeit habe ich gemerkt, dass ich gerne mehr Zeit in meine C#-Kenntnisse investieren möchte. Wir haben im Unterricht schon einiges gelernt, aber ich möchte auch selbstständig neue Sachen lernen und mich beim Programmieren weiterentwickeln.

Mir ist es persönlich sehr wichtig, dass ich alles, was ich neu lerne, auch wirklich gut verstehe. Ich möchte nicht einfach einen fertigen Code übernehmen, ohne genau zu wissen, warum er funktioniert. Mein persönliches Ziel ist es, irgendwann so sicher beim Programmieren zu sein, dass man mich sogar mitten in der Nacht wecken könnte und ich trotzdem selbstständig einen Code schreiben könnte.

Deshalb möchte ich heute meine vier Arbeitspakete nutzen, um mich mit zwei neuen Themen in C# zu beschäftigen.

- [ ] List kennenlernen (Da ich schon mit Arrays gearbeitet habe, möchte ich jetzt lernen, wie Listen in C# funktionieren und was der Unterschied zwischen einem Array und einer Liste ist)
- [ ] Praktische Aufgaben mit Listen (selbständig ein kleines Programm mit einer Liste schreiben, vllt Einkaufsliste)
- [ ] Dictionary kennenlernen (Aufbau, Keys, Values)
- [ ] Praktische Erfahrungen mit Dictionary (ein kleines Programm schreiben, in dem Namen und die dazugehörigen Telefonnummern gespeichert werden)

Gemacht:
- [ ] ich habe gelernt, dass man bei einer Liste im Vergleich zu einem Array einfacher neue Elemente hinzufügen oder entfernen kann, auch während das Programm läuft.

Zuerst habe ich mit ganz einfachen Beispielen angefangen:
```
List<string> produkte = new List<string>();

produkte.Add("Apfel");
produkte.Add("Milch");
produkte.Add("Brot");

produkte.Remove("Milch");
```
Danach habe ich ausprobiert, wie ich alle Elemente von der Liste ausgeben kann
```
foreach (string produkt in produkte)
{
    Console.WriteLine(produkt);
}
```
Dabei habe ich auch den Unterschied zwischen Length bei Arrays und Count bei Listen viel besser verstanden
```
Console.WriteLine(produkte.Count);
```

- [ ] Danach wollte ich nicht mehr nur einzelne Befehle ausprobieren, sondern auch ein kleines Programm selber schreiben.

Ich habe mich für eine Einkaufsliste entschieden, bei der man selber Produkte eingeben und speichern kann
```
Console.WriteLine("Produkt eingeben:");
string produkt = Console.ReadLine();

produkte.Add(produkt);
```
Danach habe ich versucht verschiedene Funktionen miteinander zu kombinieren damit man Produkte nicht nur hinzufügen sondern auch löschen und anzeigen kann.

Ein Problem kann zB entstehen, wenn ich auf ein Element zugreifen möchte, das gar nicht existiert
```
Console.WriteLine(produkte[3]);
```
Wenn meine Liste nur drei Elemente hat, funktioniert das nicht, weil man auch bei Listen mit dem Index 0 anfängt. Das ist immer meine grösste Schwierigkeit. 

Ich habe mir für diesen Arbeitspaket etwas mehr Zeit genommen, weil ich das Programm wirklich selber schreiben wollte und nicht direkt bei jeder Schwierigkeit die fertige Lösung anschauen wollte

- [ ] Danach habe ich angefangen, mich mit Dictionary zu beschäftigen. Am Anfang war mir nicht ganz klar, warum man überhaupt ein Dictionary braucht, wenn man schon Listen hat.

Mit einem einfachen Beispiel habe ich dann versucht, den Unterschied besser zu verstehen
```
Dictionary<string, int> alter =
    new Dictionary<string, int>();

alter.Add("Emma", 16);
alter.Add("Anna", 17);
```
Bei diesem Beispiel ist der Name der Key und das Alter der Value.

Wenn ich jetzt das Alter von einer Person wissen möchte, kann ich direkt ihren Namen benutzen
```
Console.WriteLine(alter["Emma"]);
```

- [ ] Im letzten Arbeitspaket habe ich noch ein paar kleinere Sachen mit Dictionary ausprobiert.

Zum Beispiel habe ich geschaut, wie man kontrollieren kann, ob ein bestimmter Key überhaupt existiert
```
if (alter.ContainsKey("Emma"))
{
    Console.WriteLine(alter["Emma"]);
}
else
{
    Console.WriteLine("Person nicht gefunden");
}
```
Ein anderer möglicher Fehler ist, dass man zweimal den gleichen Key hinzufügen möchte
```
alter.Add("Emma", 16);
alter.Add("Emma", 17);
```
Das funktioniert nicht. Wenn ich einen bestehenden Wert ändern möchte, muss ich es anders schreiben:
```
alter["Emma"] = 17;
```
Mit Dictionary bin ich noch nicht so sicher wie mit List. Deshalb möchte ich dieses Thema später nochmals genauer anschauen und mehr praktische Aufgaben dazu machen


## 08.01
Ziele:
Nach den Weihnachtsferien möchte ich wieder an meinen C#-Kenntnissen weiterarbeiten. Da ich letztes Mal mit List und Dictionary gearbeitet habe, möchte ich jetzt langsam mit einem neuen Thema anfangen, nämlich mit Klassen und Objekten. Ich habe mich damit bisher noch nicht so viel beschäftigt und möchte zuerst verstehen, wie das Ganze überhaupt funktioniert
- [ ] Herausfinden, was eine Klasse und was ein Objekt in C# ist. Einfache Beispiele anschauen und versuchen zu verstehen, wofür man Klassen beim Programmieren überhaupt braucht
- [ ] Versuchen, selber eine einfache Klasse zu erstellen, zum Beispiel für ein Kleidungsstück mit verschiedenen Eigenschaften wie Name, Marke, Grösse und Preis. Danach möchte ich mehrere Objekte von dieser Klasse erstellen.
- [ ] Wenn ich mit Klassen schon relativ gut zurechtkomme, möchte ich mich mit Konstruktoren beschäftigen und verstehen, wie man damit einem Objekt direkt beim Erstellen verschiedene Werte geben kann.
- [ ] Versuchen, ein kleines Programm für einen Secondhand-Shop zu schreiben, bei dem mehrere Kleidungsstücke als Objekte erstellt und ihre Informationen ausgegeben werden können
