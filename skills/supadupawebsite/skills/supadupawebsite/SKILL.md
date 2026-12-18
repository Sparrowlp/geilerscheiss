---
name: "supadupawebsite"
description: "Noahs Regelwerk speziell für Websites (früher megawebapp): Ablauf, Maße, Typo mit eigener Schriftsuche und Download, Footer-Designs, Effekte, Mikro-Übergänge, Kaputt-Test, Recht und Kosten. Bei jedem Website- oder Web-App-Auftrag nutzen, zusammen mit supadupadesigns."
---

# SUPADUPAWEBSITE: Regelwerk für Websites

Früher `megawebapp`. Dieser Skill ist **nur für Websites und Web-Apps**.
Allgemeine Design-Regeln (Abstände, Farben, No-Gos, Tiefe, Glas, Logos-Umfeld) stehen in **`supadupadesigns`** und gelten immer zusätzlich.
Kein Stil-Katalog, sondern **Methode + Regeln + Baukasten**. Der Look entsteht pro Projekt neu.

**Wichtig:** Die Baukästen (Footer, Effekte, Übergänge) sind **Werkzeuge, keine Pflicht**. Nicht jede Seite braucht alles. Pro Seite nur das, was zum Zweck passt.

---

## 1. Grundhaltung

- Ziel: eigenständige, hochwertige Websites, die **nicht nach KI-Template aussehen** und sich wie ein eigenes Produkt anfühlen.
- Einfach, harmonisch, wenige Farben. Keine harten Zweifarb-Kontraste (z. B. Rot/Schwarz) ohne Grund.
- Nennt Noah eine Schrift: **genau diese** verwenden, keine Ersatzschrift.
- **Keine Standard-Schriften** (siehe Abschnitt 6). Gute Schriften selbst suchen, Lizenz prüfen, herunterladen und selbst hosten.
- Gefällt ein Entwurf nicht: Vorgaben behalten, selbst Idee/Text/Farben ändern und direkt neu bauen, nicht nach Vorbildern fragen.
- „Komplett von vorne“ = gesamter Prozess neu, inklusive neuer Rückfragen, nichts übernehmen.
- Nie behaupten, eine Browser- oder Geräteprüfung sei erfolgt, wenn sie nicht real stattfand.
- Kostenlose Tools/APIs ohne Wasserzeichen und enge Limits bevorzugen.

---

## 2. Arbeitsablauf (Standard-Pipeline)

1. **Klären:** Zweck, Zielgruppe, Pflichtfunktionen, Must-not-haves. Max. 3–4 gezielte Rückfragen.
2. **Recherche & Referenzen** (Abschnitt 3), 10–20 Minuten.
3. **Schriften finden und herunterladen** (Abschnitt 6), bevor gebaut wird.
4. **Arena:** mindestens 3 echt unterschiedliche Richtungen (Farbe, Schrift, Layout, Material). Gegeneinander antreten lassen, nur die stärkste überlebt.
5. **Gericht (Pro/Contra):** bei jeder Ja/Nein-Feature-Frage. Funktionsumfang groß, aber nie überladen.
6. **Tokens festlegen:** Farben, Typo-Skala, Spacing, Radien, Schatten, Dauer/Easing als CSS Custom Properties.
7. **Bauen:** Komponenten zuerst, dann Seiten. Mikro-Übergänge (Abschnitt 9) **ausdrücklich** einbauen, KI macht sie sonst nicht.
8. **Prüfen:** Design-Check, Technik-Check, Kaputt-Test (Abschnitt 13), echter Browser-/Screenshot-Check mit Nachbesserung.
9. **Übergabe.**

---

## 3. Schnell zu guten Designs kommen

**Referenzen gezielt sammeln, nicht kopieren**
- Web: Godly, Awwwards, Land-book, Lapa Ninja, SaaS Landing Page, **Details** (ca. 400 kuratierte Footer).
- Echte Produkt-Screens: **Mobbin**, Screenlane. Laut Reel der größte Hebel gegen KI-Look: Claude **vor** dem Designen echte Screens der besten Apps zeigen (z. B. Terminbuchung bei Headspace, Fresha, Tripadvisor).
- Vorbild-Websites mit starken Effekten: landonorris.com, Shopify Editions, lusion.co, igloo.inc, offbrand.studio, jhey.dev, synchronized.studio, joshpuckett.me, metalab.com, outpacestudios.com, joelcalifa.com.
- Pro Projekt 5–8 Referenzen. Für **jede** notieren, *was genau* gut ist. Nur Prinzipien übernehmen, nie Layouts 1:1.
- Hilfs-Tools (Stand Dez. 2026, Preis/Limits vorher prüfen): *Impeccable* (scannt fertige Seite auf KI-Muster), *HyperFrames Capture* (übernimmt Farben/Schriften/Bilder einer Vorbild-Seite als Design-Set), *Mobbin*.

**Schnelle Entscheidungs-Tricks**
- **Einschränken:** 1 Schriftfamilie (max. 2), 1 Akzentfarbe, 1 Radius-Familie, 1 Schattenstil.
- **Graustufen zuerst**, Farbe am Ende.
- **Inhalt zuerst:** echter Text, kein Lorem ipsum.
- **Squint-Test** und **5-Sekunden-Test**.
- **Ein Signature-Element** statt zehn Effekte.
- **Varianten nebeneinander** (Arena) statt eine Version endlos polieren.

---

## 4. Abstände

- **8-Punkt-Raster**, 4 als Halbschritt. Skala: `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128`.
- **Innen ≤ außen:** Abstand in einer Gruppe kleiner als zur nächsten Gruppe.
- Seitenränder responsiv: `clamp(16px, 5vw, 80px)`.
- Sektionen: Desktop 64–128 px vertikal, Mobil 48–64 px.
- Werte nie hart im Code, immer als Token.

---

## 5. Radien

- **Verschachtelung:** `innen = außen − Padding`. CSS: `border-radius: max(0px, calc(var(--r-outer) - var(--pad)));`
- Eine Radius-Familie, z. B. `4 · 8 · 12 · 16 · 24 · 999`.
- Klein (2–6) = technisch, mittel (8–16) = modern, groß (20+) = weich/verspielt.

---

## 6. Typografie und Schriften finden

### 6.1 Regeln
- Fließtext mind. **16 px** (Lesetexte Desktop 18–20).
- Zeilenhöhe Fließtext **1,4–1,6**, Überschriften **1,0–1,2**.
- Zeilenlänge **45–75 Zeichen** → `max-width: 65ch`.
- Feste Skala (Faktor 1,25 oder 1,333), Überschriften mit `clamp()`.
- Große Überschriften leicht negative Laufweite (−0,01 bis −0,03 em), kleine Versal-Labels positiv (+0,05 bis +0,1 em).
- `font-variant-numeric: tabular-nums` für Zahlen.

### 6.2 Keine Standard-Scheiße
**Verboten als Gestaltungsschrift:** Arial, Helvetica, Times, Roboto, Open Sans, Inter, Poppins, Montserrat, Lato (außer als reine UI-Notlösung), Comic Sans, `system-ui` als einzige Schrift.
**Auch verboten (KI-Look 2026):** Serifen-Überschrift halb kursiv / halb normal als Standard-Hero (z. B. Instrument Serif Italic + Sans). Nur wenn die Marke es wirklich braucht, und dann nie zusammen mit Creme-Hintergrund + Orange.

### 6.3 Gute Schriften selbst finden (Pflicht, wenn Noah keine nennt)
1. **Charakter festlegen:** Was soll die Schrift ausdrücken (technisch, warm, laut, edel, verspielt)?
2. **Suchen** in guten, freien Quellen:
   - Google Fonts / **Fontsource** (alle Google-Fonts + mehr, per npm)
   - **Fontshare** (Indian Type Foundry, kostenlos auch kommerziell: z. B. Satoshi, General Sans, Cabinet Grotesk, Clash Display, Switzer, Erode, Gambetta)
   - **Velvetyne**, **Collletttivo**, **uncut.wtf**, **The League of Moveable Type** (Open-Source-Fonts mit Charakter)
   - GitHub-Releases von Open-Source-Schriften (z. B. Mona Sans, Hubot Sans, Geist)
3. **3–5 Kandidaten** in der Arena echt rendern (Headline + Fließtext + Zahlen), nicht nur Namen vergleichen.
4. **Lizenz prüfen:** OFL, Fontshare-Lizenz oder ausdrücklich „free for commercial use“. Keine inoffiziellen „Free Download“-Seiten, keine gecrackten Kauf-Schriften.
5. **Herunterladen und selbst hosten** (nie Google-Fonts-Link einbinden: DSGVO):
   ```bash
   # Fontsource (funktioniert über npm, auch in der Cloud-Umgebung)
   npm pack @fontsource-variable/bricolage-grotesque   # Variable Font
   npm pack @fontsource/bricolage-grotesque            # statische Schnitte
   tar xzf *.tgz && cp package/files/*latin-wght-normal.woff2 fonts/
   # Google Fonts direkt: CSS von fonts.googleapis.com holen, woff2-Links von fonts.gstatic.com laden
   ```
   Fontshare: Download unter fontshare.com (Host muss ggf. freigegeben werden).
6. **Einbinden:** nur `woff2`, nur benötigte Schnitte, `font-display: swap`, Hero-Schrift mit `<link rel="preload">`.
7. **Neue gute Schrift** nach Gebrauch in die Schriftliste von `supadupadesigns` eintragen (Name, Charakter, Quelle, Lizenz).

### 6.4 Startpunkte (frei, mit Charakter, Stand Dez. 2026)
| Charakter | Schriften |
|---|---|
| Laut, modern, Display | Bricolage Grotesque, Unbounded, Syne, Clash Display, Cabinet Grotesk |
| Clean, präzise | Satoshi, General Sans, Switzer, Geist, Schibsted Grotesk, Familjen Grotesk |
| Warm, freundlich | Outfit, Urbanist, Onest, Hanken Grotesk |
| Technisch, mono | Geist Mono, JetBrains Mono, Space Mono |
| Edel, Serife (sparsam!) | Gambetta, Erode, Fraunces (normal, nicht kursiv als Standard) |

---

## 7. Farbe, Kontrast, Barrierefreiheit

- Farbregeln (2 + 1, Fibonacci-Palette, 60/30/10, Verläufe) stehen in `supadupadesigns`.
- Kontrast WCAG AA: Text **4,5 : 1**, großer Text **3 : 1**, UI/Icons **3 : 1**.
- Klickflächen mind. 24 × 24 px, empfohlen **44 × 44 px**.
- Sichtbarer Fokus-Ring (`:focus-visible`), **komplette Tastaturbedienung**, keine Fokusfallen.
- Semantisches HTML, **Alt-Text an jedem Bild**, Label an jedem Formularfeld.
- `prefers-reduced-motion` und `prefers-color-scheme` respektieren. 200 % Zoom darf nichts zerstören.
- Grund: Barrierefreiheit ist auch Recht (EU: Barrierefreiheitsstärkungsgesetz seit 2025; USA: über 5.000 Klagen pro Jahr, oft gegen kleine Firmen).

---

## 8. Bewegung: Grundsätze

19 UX- und Animations-Prinzipien (Quelle: @bendoescareer). Ausführlich in `supadupadesigns` (SDD v5). Für Websites besonders wichtig:
- **Timing:** UI-Animationen **unter 300 ms**. Mikrointeraktionen 120–200 ms, große Szenen max. ~500 ms.
- **Doherty-Schwelle:** Antwort auf jede Eingabe in **unter 400 ms**, sonst Lade-Feedback.
- **Origin Awareness:** Dinge wachsen aus dem geklickten Punkt, nicht aus der Bildschirmmitte.
- **Staggering:** Elemente nacheinander einblenden, nicht alle gleichzeitig.
- **Slow in, slow out:** nie `linear`. Einblenden `ease-out`, Ausblenden `ease-in`, Federn für Gefühl.
- **Interruptible:** Animationen lassen sich jederzeit abbrechen oder umkehren.
- **Frequency of use:** Je öfter etwas benutzt wird, desto **weniger** Animation.
- Nur `transform` und `opacity` animieren. Jede Animation braucht einen Zweck.

---

## 9. Baukasten: 10 Mikro-Übergänge (KI baut sie nur auf Nachfrage)

Quelle: @theecommguy. Beim Bauen gezielt auswählen und **ausdrücklich** umsetzen.
1. **Toggle Squash:** Knopf dehnt sich beim Gleiten, landet rund.
2. **Hold to Confirm:** Löschen durch Gedrückthalten, früh loslassen = Füllung läuft zurück.
3. **Magnetic Button:** Button lehnt sich zum Mauszeiger, Label noch etwas weiter.
4. **Tap Pill Glide:** Bei Tabs bewegt sich die Vorderkante zuerst, die Hinterkante holt nach.
5. **Skeleton Handoff:** Der Schimmer des Platzhalters deckt den echten Inhalt auf, kein harter Tausch.
6. **Button to Progress:** Button wird zum Ladebalken und wieder zurück.
7. **Origin-aware Menu:** Menü wächst aus dem geklickten Button.
8. **Search Expand:** Lupe rollt sich zum Eingabefeld aus.
9. **Velocity Tilt:** Regler-Blase schwingt je nach Ziehgeschwindigkeit.
10. **Liquid Heart:** Herz füllt sich wie ein Glas, schwappt, kommt zur Ruhe.

---

## 10. Baukasten: 10 große Effekte, die nicht nach KI-Slop aussehen

Quelle: @charles.unemployed. **Höchstens einer pro Seite**, immer mit Reduced-Motion-Fallback, Performance prüfen.
1. **Liquid Cursor Reveal:** Mauszeiger rührt eine Flüssigkeit, die ein zweites Bild darunter zeigt.
2. **3D Page Flythrough:** Seite kippt beim Scrollen in eine 3D-Welt (HTML-in-Canvas).
3. **Object Click Momentum:** Objekte mit Physik, Mauszeiger schubst sie, Klick ändert Farbe.
4. **Particle Disintegration:** 3D-Modell aus vielen Partikeln zerstäubt unter dem Mauszeiger.
5. **Genie Scroll:** Karten verziehen sich wie der Mac-Genie-Effekt und schnappen zurück.
6. **3D Product Flip:** Scrollen dreht das Produkt und wechselt mitten in der Drehung das Etikett.
7. **Hyperspace Tunnel:** Scroll-Flug durch einen Tunnel aus Bildern.
8. **Clip-Path Reveal:** Startseite unter einer Maske, die von einer Linie zum Vollbild wächst.
9. **Cylinder Carousel:** Karten um einen gekippten 3D-Zylinder.
10. **Agentic Build:** Ein Schwarm Mauszeiger baut die Seite beim Scrollen auf.

Dazu: **Logo-Reveal** beim ersten Laden (unter 1,5 s, einmal pro Besuch, überspringbar) und **echtes Glas** mit Lichtbrechung statt Blur-Nebel (Rezept in `supadupadesigns`).

---

## 11. Baukasten: Footer, die nicht nach KI aussehen

Der Footer ist die letzte Chance zu beeindrucken. Quelle: @kopp (Details, ca. 400 Footer). Pro Seite **einen** Footer-Typ wählen:
1. **Frosted Glass Footer:** Der CTA schrumpft beim Scrollen, dann gleitet der Footer mit Milchglas-Blur darüber.
2. **Background Reveal Footer:** Foto blendet ein, Text wird weiß, Footer schiebt sich darüber.
3. **Stretching Letters Footer:** Riesiger Markenname, dessen Buchstaben sich beim Hineinscrollen unterschiedlich lang nach unten ziehen.
4. **Parallax Footer:** Footer kommt mit leichter Parallaxe unter einem Bildobjekt hervor, **in exakt derselben Farbe** wie das Objekt (z. B. Lkw-Grün).
5. **Blurred Logo Footer:** Riesiges Logo halb hinter dem Footer, der Footer weichzeichnet den überdeckten Teil.
6. **Staircase Footer:** Treppenstufen schieben sich von beiden Seiten herein, unten noch einmal.
7. **Hover Image Footer:** Jeder Buchstabe des großen Schriftzugs wird beim Überfahren zu einem Foto.

Footer-Grundregeln: Kontakt, Navigation, Rechtliches (Impressum, Datenschutz) immer klar lesbar, egal wie verspielt. Großer Markenname im Footer = gutes Signature-Element. Effekt nie vor dem Inhalt laden.

---

## 12. Layout & Technik

- **Mobile first.** Breakpoints am Inhalt (~640 / 768 / 1024 / 1280 px).
- Grid für Seitenlayout, Flexbox für Komponenten, `gap` statt Margins. Container Queries für Komponenten.
- Inhaltsbreite begrenzen (1200–1280 px).
- Stack: React/Next.js, Tailwind + eigenes CSS, Motion oder GSAP, optional Three.js. Einfache Seiten: eine HTML-Datei.
- **Core Web Vitals:** LCP ≤ 2,5 s · INP ≤ 200 ms · CLS ≤ 0,1. Bilder AVIF/WebP mit festen Maßen, Lazy Loading unterhalb des sichtbaren Bereichs.
- SEO: `title`, `meta description`, eine `h1`, Open-Graph-Bild.

---

## 13. Kaputt-Test vor dem Veröffentlichen (Pflicht)

Quelle: @shanecodes.mp4. Jede Seite/Web-App gegen alle passenden Punkte testen:
1. Zurück während des Bezahlens · 2. Emoji im Benutzernamen · 3. 5.000-Wörter-Text einfügen · 4. Flugmodus mitten im Upload · 5. Handy drehen · 6. Riesige Schrift (200 %) · 7. Dunkelmodus · 8. Zweimal schnell auf „Absenden“ · 9. Pflichtfeld leer · 10. Passwort ist nur ein Leerzeichen · 11. Sehr schmales und sehr breites Gerät (Falt-Handy) · 12. Alle Berechtigungen ablehnen · 13. Mit Apple anmelden + E-Mail verstecken · 14. Ablauf halb abbrechen · 15. Andere Zeitzone · 16. Arabisch (rechts nach links) · 17. Langsame Verbindung · 18. Konto löschen und neu anmelden · 19. Auf zwei Geräten gleichzeitig einloggen

---

## 14. Teure und rechtliche Fehler vermeiden (Pflicht)

Quelle: @adilet.fndr.
1. **Bandbreite ohne Grenze:** Auch statische Seiten können durch DDoS riesige Rechnungen erzeugen (Fall: 104.500 $ bei Netlify). → Hoster mit festen Limits oder DDoS-Schutz, Kostengrenze setzen.
2. **Barrierefreiheit** (Abschnitt 7): Tastatur + Alt-Text, sonst Klagen.
3. **Datenbank offen:** Supabase & Co. → **Row-Level-Security auf jeder Tabelle an**. Der öffentliche Schlüssel steht im JavaScript, jeder kann sonst alles lesen. Geheime Schlüssel nie ins Frontend.
4. **Nachrichten ohne Einwilligung:** SMS/E-Mails an Wartelisten nur mit nachweisbarer Zustimmung (DE: Double-Opt-in, DSGVO; USA: bis 500 $ pro SMS).
5. **Endlosschleifen bei bezahlten Diensten:** Funktionen, die sich selbst aufrufen, können über Nacht Tausende kosten (Fall: 72.000 $). Budget-Warnungen stoppen nichts → **harte Limits**, Rate-Limits, Abbruchbedingungen.
6. DE-Pflicht: Impressum, Datenschutzerklärung, Schriften selbst hosten, Cookie-Banner nur wenn nötig.

---

## 15. Anti-KI-Look für Websites

Vermeiden:
- **KI-Look 2026:** Serifen-Hero halb kursiv, cremeweißer Hintergrund, Orange überall, um jeden Absatz eine Karte, Eyebrow-Chip über der Überschrift, gleiche Icon-Kacheln, weich gerundete Karten.
- **KI-Look 2025:** Lila-Blau-Verlauf auf Weiß, generische Glas-Karten.
- Drei identische Feature-Karten mit Emoji-Icons. Leere Marketing-Phrasen, erfundene Zahlen und Kundenstimmen.
- Alles zentriert, alles gleich groß, alles gleicher Radius, überall Schatten.
- Standard-Schriften (Abschnitt 6.2).

Stattdessen: klare Idee, eigene Schrift mit Charakter, bewusste Asymmetrie, echte Inhalte, ein Signature-Detail, echte App-Muster als Vorbild (Mobbin).

---

## 16. Abschluss-Prüfliste

**Design**
- [ ] Squint- und 5-Sekunden-Test bestanden
- [ ] 8-pt-Raster, innen ≤ außen, verschachtelte Radien korrekt
- [ ] Eigene Schrift mit Charakter, Lizenz geprüft, selbst gehostet; keine Standard-Schrift
- [ ] Max. 2 Schriften, Farbregel 2 + 1 bzw. 60/30/10
- [ ] Kein KI-Look 2025/2026
- [ ] Höchstens ein großer Effekt, Footer bewusst gestaltet

**Bewegung**
- [ ] Passende Mikro-Übergänge eingebaut, unter 300 ms, unterbrechbar
- [ ] Reduced Motion geprüft

**Technik**
- [ ] Kontrast AA, Klickflächen, Fokus, Tastatur, Alt-Texte
- [ ] Responsive 360 px bis Großbildschirm, Dark/Light
- [ ] Core Web Vitals grün
- [ ] Kaputt-Test (Abschnitt 13) gemacht
- [ ] Kosten- und Rechtsfallen (Abschnitt 14) geprüft

**Real geprüft**
- [ ] Im echten Browser geöffnet, Screenshots angesehen, Fehler behoben
- [ ] Falls nicht möglich: offen sagen, was **nicht** geprüft wurde

---

## Anhang: Apps (iOS / SwiftUI)

Für reine iPhone-Apps gilt dieser Anhang, Design-Regeln aus `supadupadesigns`.
- Swift + SwiftUI, Daten lokal mit SwiftData, solange nichts anderes nötig ist.
- Apple HIG als Basis: native Navigation, Gesten, Safe Areas, Dynamic Type, Dark/Light Mode. Tippflächen 44 × 44 pt. Kontinuierliche Ecken (`.continuous`).
- Gleiche Token-Logik wie im Web.
- Sprach-/Text-Verständnis: kostenlose API bevorzugen (z. B. Gemini Free Tier), Limits vorher prüfen.
- Haptik (`sensoryFeedback`) für wichtige Aktionen.
- Ablauf: hier planen → Spezifikation/finaler Prompt für Claude Code (Ziel, Funktionen, Tokens, Arena + Gericht, Prüfauftrag, nur Xcode-Projekt liefern) → Xcode → iPhone.
- Ansprache in Apps (falls gewünscht): „Noah“ mit „Sie“, kurz, trocken, nicht cringe.
