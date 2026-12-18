---
name: "supadupamaker"
description: "Erstellt neue supadupa-/Mega-Skills für Noah nach dem Bauplan von supadupadesigns und supadupawebsite: Ablauf, Vorlage, Arena, Gericht, Prüfliste. Bei 'neuer Skill', 'Mega-Skill', 'supadupa' nutzen."
---

# supadupamaker – Fabrik für Mega-Skills

Ziel: Aus einem Thema einen Skill bauen, der Claude **dauerhaft messbar besser** macht – auf dem Niveau von `supadupadesigns` und `supadupawebsite`. Ein Mega-Skill ist kein Wissensartikel, sondern **Methode + prüfbare Regeln + gelernte Fehler**, die mit jeder Version wachsen.

---

## 1. Was einen supadupa-Skill ausmacht (DNA aus den beiden Vorlagen)

Jeder Mega-Skill hat diese 8 Bausteine. Fehlt einer, ist es kein supadupa-Skill.

1. **Präzise Beschreibung (description):** sagt, *wann* der Skill greift, mit konkreten Auslösewörtern. Sie entscheidet allein, ob der Skill überhaupt geladen wird.
2. **Grundhaltung:** 3–6 Sätze, was das Ziel ist und was als Fehlschlag gilt (z. B. „sieht nach KI-Template aus = Fehlschlag“).
3. **Pflicht-Arbeitsablauf:** nummerierte Schritte, „jedes Mal, ohne Ausnahme“. Klären → Recherche → ≥3 Richtungen → Arena → Gericht → Bauen → Prüfen → Abgabe.
4. **Harte, prüfbare Regeln mit Zahlen:** keine Ratschläge wie „schön gestalten“, sondern „8er-Raster“, „max. 2 Schriften“, „4,5 : 1 Kontrast“. Faustregel: Kann man prüfen, ob die Regel eingehalten wurde? Wenn nein → umformulieren.
5. **Gut/Schlecht-Beispiele:** pro wichtiger Regel ein Beispiel, das bei Noah ankam, und eines, das abgelehnt wurde – mit Grund.
6. **„Gelernte Fehler – nie wiederholen“:** Liste konkreter Fehlschläge aus echten Durchläufen.
7. **Versionierte Einträge (vX):** neues Wissen wird als datierter Eintrag angehängt; neuere Einträge schlagen ältere.
8. **Abschluss-Prüfliste:** Checkboxen, die vor jeder Abgabe abgehakt werden, inkl. „ehrlich sagen, was NICHT geprüft wurde“.

Feste Querverweise in jedem Skill: Noahs Standard-Skills (**Arena** und **Gericht**), Sie-Form/JARVIS-Ton, Fakten/Preise/Features prüfen und Unsicherheit offen nennen, kostenlose Tools bevorzugen, nie behaupten, etwas geprüft zu haben, das nicht geprüft wurde.

---

## 2. Pflicht-Ablauf: Neuen Mega-Skill erstellen

### Phase 0 – Bestand prüfen (immer zuerst)
- Vorhandene Skills von Noah ansehen. Gibt es schon einen Skill zum Thema? → **Erweitern statt neu bauen** (Version vX anhängen). Doppelte Skills mit überlappenden Auslösern machen beide schlechter.
- `supadupadesigns` und `supadupawebsite` als Niveau-Maßstab öffnen.

### Phase 1 – Briefing (max. 4 Rückfragen, nur was fehlt)
1. **Thema & Zweck:** Wofür genau? Welches Ergebnis soll am Ende besser sein?
2. **Auslöser:** Bei welchen Aufträgen/Wörtern soll der Skill greifen – und wann ausdrücklich nicht?
3. **Rohmaterial:** Hat Noah Screenshots, Links, Notizen, frühere Fehlschläge, Lieblingsbeispiele?
4. **Name:** von Noah vorgegeben oder Vorschlag (klein, kebab-case, ohne „claude“/„anthropic“, ≤ 64 Zeichen).

„Komplett von vorne“ = Briefing neu stellen, nichts übernehmen.

### Phase 2 – Rohstoff sammeln
- **Noahs Material zuerst:** Gespräche, Feedback, gespeicherte Vorlieben, abgelehnte Entwürfe. Echte Fehlschläge sind das wertvollste Material.
- **Recherche:** 5–15 gute Quellen (Fachseiten, offizielle Doku, Praktiker). Zahlen, Preise, Limits, Rechtliches mit Datum notieren („Stand TT.MM.JJJJ“).
- **Links ehrlich behandeln:** nicht abrufbare Inhalte (z. B. Instagram-Reels) nie erfinden – Noah nach den Kernideen fragen.
- Nicht abschreiben: jede Erkenntnis in eigenen Worten.

### Phase 3 – Destillieren (das Herzstück)
Jede Erkenntnis durch diesen Filter:
- **„Was mache ich ab jetzt anders?“** → nur das wird Regel.
- **Konkret machen:** Zahl, Grenze, Formel oder Ja/Nein-Kriterium ergänzen.
- **Warum dazuschreiben** (ein Halbsatz). Regeln mit Grund werden auch in Grenzfällen richtig angewendet.
- **Gut/Schlecht-Beispiel** anhängen, wo möglich.
- Wissen, das Claude ohnehin kann, **weglassen**. Ein Skill ist kein Lehrbuch, nur das, was den Unterschied macht.

### Phase 4 – ARENA (≥ 3 Skill-Entwürfe)
Mindestens 3 echt unterschiedliche Ansätze entwerfen, z. B.:
- A: streng ablauf-zentriert (Pipeline + Checklisten)
- B: regel-zentriert (Nachschlagewerk mit Zahlen)
- C: beispiel-zentriert (Gut/Schlecht-Galerie + Rezepte)

Gegeneinander antreten lassen mit diesen Kriterien (je 1–10):
| Kriterium | Frage |
|---|---|
| Wirkung | Wird das Ergebnis eines echten Auftrags messbar besser? |
| Prüfbarkeit | Kann man jede Regel abhaken? |
| Auslösung | Greift der Skill genau dann, wenn er soll? |
| Kürze | Steht nichts drin, was Claude schon kann? |
| Wachstum | Lassen sich neue Versionen sauber anhängen? |

Der Gewinner übernimmt die besten Teile der Verlierer, der Rest fliegt raus.

### Phase 5 – GERICHT
Der Gewinner wird angeklagt. Die Anklage sucht:
- vage Regeln ohne Zahl/Kriterium
- Widersprüche zwischen Abschnitten
- veraltete oder unbelegte Fakten/Preise
- Doppelungen mit anderen Skills von Noah
- zu lange Passagen, Floskeln, Lehrbuch-Wissen
- fehlende Gut/Schlecht-Beispiele bei kritischen Regeln
- Beschreibung zu breit (greift überall) oder zu eng (greift nie)

Jede Anklage wird widerlegt oder behoben. Erst wenn nichts mehr gefunden wird: Freispruch.

### Phase 6 – Testlauf (Pflicht)
- 2–3 realistische Test-Aufträge ausdenken, wie Noah sie schreiben würde (auch einen, bei dem der Skill **nicht** greifen soll).
- Gedanklich (oder echt) mit dem Skill durchspielen: Wird das Ergebnis besser? Wo stockt der Ablauf? Welche Regel wurde ignoriert, weil sie unklar ist?
- Fehler beheben, dann erst abgeben. Ehrlich sagen, ob echt getestet oder nur durchgedacht wurde.

### Phase 7 – Abgabe
- Skill über die **Skill-Vorschlagskarte** (propose_skills) vorlegen – Noah speichert ihn dort. Keine SKILL.md-Datei zum Selbst-Hochladen schicken.
- Bestehenden Skill ändern: aktuelle SKILL.md zuerst lesen, dann nur die Änderungen als Edits vorschlagen.
- In der Nachricht an Noah: 1 Satz Zweck, 3 Stichpunkte „was dieser Skill anders macht“, Hinweis auf offene Punkte (z. B. „Preise Stand heute, bitte bei Nutzung erneut prüfen“).

---

## 3. Der perfekte Weg zum Mega-Skill (Reifestufen)

Ein Mega-Skill entsteht nicht in einem Wurf, sondern wächst:

| Stufe | Inhalt | Erkennungsmerkmal |
|---|---|---|
| **v1 – Fundament** | Grundhaltung, Pflicht-Ablauf, 10–20 harte Regeln, Prüfliste | funktioniert, aber noch wenig Beispiele |
| **v2 – Rezepte** | konkrete Techniken/Vorgehen pro Untertyp, erste „Gelernte Fehler“ | entsteht nach den ersten echten Aufträgen |
| **v3 – Feedback-Schleife** | Gut/Schlecht-Beispiele aus Noahs echtem Feedback, Tests (5-Sek., Cringe o. ä.) | Noah muss dieselbe Kritik nicht mehr wiederholen |
| **v4+ – Gesetze** | allgemeine, übertragbare Prinzipien statt Einzelfälle; Schnell-Check | Skill hilft auch bei ganz neuen Aufgaben im Bereich |

**Wachstumsregeln:**
- Nach jedem größeren Auftrag mit dem Skill: mindestens **eine neue übertragbare Erkenntnis** als Eintrag anhängen.
- Jede Kritik von Noah, die zweimal vorkommt, wird **sofort Regel** (mit Beispiel).
- Neuere Einträge schlagen ältere; Widersprüche beim nächsten Update auflösen statt stapeln.
- **Aufräumen ab ca. 3.000 Wörtern:** Einzelfälle zu Gesetzen verdichten, Doppelungen streichen, veraltete Fakten aktualisieren. Lieber ein Skill, der ganz gelesen wird, als einer, der überflogen wird.
- Wird ein Bereich riesig (z. B. Poster in einem Design-Skill), als eigenen Skill auslagern und gegenseitig verweisen.

---

## 4. Vorlage für einen neuen Mega-Skill

```markdown
---
name: <name>
description: <Was der Skill ist, in 1 Satz>. <Wann er greift, mit Auslösewörtern>. <Optional: wann nicht>.
---

# <NAME> – <Untertitel>

<2–3 Sätze: Ziel und was als Fehlschlag gilt.>

## PFLICHT-ARBEITSABLAUF (jedes Mal, ohne Ausnahme)
1. Klären – <max. 3–4 Rückfragen, welche genau>
2. Recherchieren – <wo, wie lange>
3. ≥ 3 echte Richtungen
4. ARENA – <Kriterien dieses Bereichs>
5. GERICHT – <typische Anklagepunkte dieses Bereichs>
6. Bauen → prüfen → verbessern (mind. 2 Iterationen)
7. Abgabe – <Format, was in der Nachricht stehen muss>

## Wie dieser Skill benutzt wird
- Vor jedem <Auftragstyp> alle Einträge lesen und passende anwenden.
- Neuere Einträge schlagen ältere.
- Kombination mit: <andere Skills von Noah>
- Im Ergebnis 1–3 Stichpunkte nennen, welche Regeln eingeflossen sind.

## Feste Regeln
### 1. <Bereich>
- <Regel mit Zahl/Kriterium> – <warum>
  - Gut: <Beispiel> · Schlecht: <Beispiel>

## Gelernte Fehler (nie wiederholen)
- <Fehler> → <stattdessen>

## Neue Version hinzufügen
Wenn Noah „<KÜRZEL> vX“ mit Link, Screenshot oder Beschreibung schickt:
Kernidee (eigene Worte) → prüfbare Regel → Anwendungsbereich → unten anhängen.

### Eintrags-Vorlage
### <KÜRZEL> vX – <Kurztitel> (TT.MM.JJJJ)
- Quelle: <Link / Screenshot / Feedback>
- Kernidee: <1–3 Sätze>
- Regel: <konkrete Umsetzung>
- Gilt für: <Bereich>

---
## Einträge
### <KÜRZEL> v1 – Fundament (TT.MM.JJJJ)
...

## Abschluss-Prüfliste
- [ ] <bereichsspezifische Checks>
- [ ] Arena + Gericht durchgezogen?
- [ ] Neue Erkenntnis in den Skill geschrieben?
- [ ] Offen gesagt, was NICHT geprüft wurde?
```

---

## 5. Regeln für die Beschreibung (description)

- Max. ca. 200 Zeichen anpeilen, nie über 1024, keine spitzen Klammern.
- Aufbau: **Was** (1 Satz) + **Wann** (konkrete Auslöser, z. B. „bei jedem Website-, App- oder Poster-Auftrag“).
- Wörter verwenden, die Noah tatsächlich schreibt („Poster“, „App“, „Trading“, „Clip“).
- Überschneidet sich der Auslöser mit einem anderen Skill: Abgrenzung in die Beschreibung schreiben („nicht für …, dafür <anderer Skill>“).
- Gut: „Noahs Gesamtregelwerk für Websites und Apps … Bei jedem Website-, Web-App- oder App-Auftrag nutzen.“
- Schlecht: „Hilft bei Design.“ (zu vage, greift nie gezielt)

---

## 6. Schreibstil im Skill

- Deutsch, kurz, imperativ („Prüfen“, „Nie …“, „Immer …“). Über Noah in der 3. Person schreiben.
- Fett nur für das wirklich Entscheidende. „PFLICHT“ und Großbuchstaben sparsam, sonst verlieren sie Wirkung.
- Lieber Grund erklären als nur „MUSS“ schreiben.
- Tabellen für Vergleiche und Skalen, Checkboxen nur in Prüflisten.
- Keine Floskeln, kein Lehrbuch-Wissen, keine erfundenen Zahlen. Fakten mit „Stand <Datum>“.

---

## 7. Gelernte Fehler beim Skill-Bauen (nie wiederholen)

- Wissenssammlung statt Methode → Skill wird gelesen, ändert aber nichts. Immer „Was mache ich anders?“ fragen.
- Regeln ohne Zahl/Kriterium („schön“, „modern“) → nicht prüfbar, werden ignoriert.
- Neuen Skill bauen, obwohl ein passender existiert → doppelte, konkurrierende Auslöser.
- Inhalte aus nicht abrufbaren Links erfinden → falsche Regeln.
- Alles auf einmal wollen → aufgeblähte v1. Lieber schlanke v1, dann wachsen lassen.
- Widersprüche zwischen alten und neuen Einträgen stehen lassen → beim Update auflösen.

---

## 8. Abschluss-Prüfliste (vor jeder Skill-Abgabe)

- [ ] Bestand geprüft – kein Duplikat, ggf. Erweiterung statt Neubau?
- [ ] Alle 8 DNA-Bausteine vorhanden (Beschreibung, Grundhaltung, Pflicht-Ablauf, harte Regeln, Gut/Schlecht, Gelernte Fehler, Versionierung, Prüfliste)?
- [ ] Jede Regel prüfbar (Zahl, Grenze oder Ja/Nein) und mit kurzem Grund?
- [ ] Arena (≥ 3 Entwürfe) und Gericht durchgezogen?
- [ ] Testlauf mit 2–3 realistischen Aufträgen (inkl. Nicht-Auslöser) – ehrlich angegeben, ob echt oder gedanklich?
- [ ] Beschreibung: Was + Wann, Noahs Wörter, Abgrenzung zu anderen Skills?
- [ ] Fakten/Preise/Limits mit Datum, Unsicheres markiert?
- [ ] Nichts drin, was Claude ohnehin kann? Länge angemessen (v1 meist 800–2.000 Wörter)?
- [ ] Querverweise: Standard-Skills, Sie-Form, Ehrlichkeit beim Prüfen?
- [ ] Über die Skill-Vorschlagskarte vorgelegt, nicht als Datei?