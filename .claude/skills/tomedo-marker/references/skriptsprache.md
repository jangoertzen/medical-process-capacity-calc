# Skriptsprache der Marker: einfach und erweitert

Beide Modi sind **Python 3.9** (Client-Interpreter, an der Referenzinstallation `3.9.7` per
`sys.version` am 12.10.2026 ermittelt). Quellen: Handbuch „Automatische Patientenmarker“ (Stand
08.10.2026) `[Hersteller]`, Skripte der Referenzinstallation `[RI]`, eigene Tests an Demo-Markern
mit Demo-Akten `[Test 12.10.2026]`, Forum (Thread-ID), Abgleich mit dem Quellcode des Clients
(Stand 07.10.2026) `[Code]`. **[ungeprüft]** = aus dem Code geschlossen, in der Oberfläche noch nicht nachgestellt.

---

## 1 · Wie tomedo ein Skript ausführt (belegt über „Skript kopieren“)

„Skript kopieren“ legt genau den Code in die Zwischenablage, den tomedo ausführt. Für den Modus
**erweitert** sieht er so aus `[Test 12.10.2026]`:

```python
# -*- coding: utf-8 -*-
import datetime

def long(x):                      # Py2-Altlast, damit alte Skripte mit long() laufen
	return int(x)

kvdiagnosen = [{ 'datum' : '…', 'quartal' : 4, 'jahr' : 2026, 'code' : '''F45.41''', … }, …]
def select(array, startDatum = '', endDatum = '', startQuartal = 0, endQuartal = 0): …
heuteQuartal = datetime.datetime.now().year + 0.25*int((datetime.datetime.now().month-1)/3)
p_nachname = 'Demo-…'

def testTag():
    returnvalue=0
    try:
      <IHR SKRIPT, jede Zeile um 6 Leerzeichen eingerückt>

    except Exception as e:
      return str(e)

    try:
      return int(returnvalue)
    except Exception as e:
      return str(e)
print(testTag())
```

Für den Modus **einfach**:

```python
def testTag():
    try:
        return eval('''int(<IHR AUSDRUCK>)''')
    except Exception as e:
        return str(e)
```

Für den Modus **modular** kopiert „Skript kopieren“ nichts und meldet „In diesem Modus kann das Skript
nicht kopiert werden.“ Ohne Testpatient: „Kein Patient, dessen Daten gesetzt werden sollen, ausgewählt.“ `[Code]`

**Unterschied zum echten Lauf** `[Code]`: Im Alltag rechnet tomedo alle automatischen Marker eines
Patienten in **einem** Python-Lauf. Zuerst kommt ein gemeinsamer Block mit allen Variablen, deren Name in
**irgendeinem** der Skripte vorkommt, danach je Marker `testTag()`. „Skript kopieren“ zeigt nur den
Ausschnitt für den gewählten Marker.

### Was daraus folgt

| Tatsache | Konsequenz |
|---|---|
| **Nur Variablen, deren Name als Teiltext in einem Skript vorkommt, werden definiert** (auch `select`, `heuteQuartal`, `jahre` …). Gesucht wird in den Skripten aller Marker des Laufs, auch in Kommentaren `[Code]` | `globals()['kvleistungen']` geht nur, wenn `kvleistungen` irgendwo im Text steht. Dynamische Namen aus Strings bauen funktioniert nicht. Der Nebeneffekt ist erwünscht: Ein Skript lädt nur, was es braucht. Auch der **Datenbedarf** (welche Scheine, Rechnungen … nachgeladen werden) richtet sich nach diesen Namen |
| Ihr Code läuft **in einer Funktion** | `returnvalue` ist lokal. Eigene `def` sind verschachtelte Funktionen. `global` ist unnötig |
| Der Rahmen setzt `returnvalue=0` vor | „referenced before assignment“ (Forum 2018) kann heute nicht mehr auftreten. Trotzdem `returnvalue = 0` selbst schreiben, das macht die Absicht lesbar |
| Ergebnis = `int(returnvalue)` | `True`/`False`/`1`/`0` sind erlaubt. **Nur `1` setzt; `0` und jede andere Zahl entfernen** den Marker `[Code]`. Ein String oder `None` wird zum Fehler |
| Jede Exception wird **zum Rückgabetext** | tomedo meldet sie beim Test als „Python Fehler in Tag <Name>: <Text>“. In der Kartei bleibt der Fehler still, und der Marker bleibt **unverändert**: ein vorher gesetzter Marker bleibt stehen `[Code]` |
| einfach = `eval('''int(…)''')` | Nur ein **Ausdruck**, keine Anweisung. `'''` im Ausdruck bricht den Rahmen. Das Ergebnis muss in `int` umwandelbar sein |
| Die eingefügten Zeilen werden mit 6 Leerzeichen vorangestellt | Tab-Einrückung im Skript funktioniert (Herstellerbeispiel mit Tabs läuft), aber nicht mischen. Empfehlung: 4 Leerzeichen |
| `datetime` ist importiert | ohne `import` nutzbar. Weitere Module der Standardbibliothek per `import` (belegt: `re`, `sys`) |
| Ausgaben werden umgeleitet | `print()` landet in einem unsichtbaren Puffer `[Code]` |

## 2 · Modus einfach — ein einziger Ausdruck

- Genau **eine Zeile**. Ergibt sie `True`/`1`, wird der Marker gesetzt, sonst nicht bzw. entfernt.
  `[Hersteller]`
- Mehrzeiler → `invalid syntax (<string>, line 2)` (Forum 31691).
- ↩ übernimmt den Ausdruck und speichert sofort. `[Test]`

```python
p_arztDirektStatus == 4                                    # arzt-direkt-App gekoppelt   [RI]
p_geschlecht == 'W' and 12 <= jahre(p_geburt) <= 17        # Altersband
p_privatpatient == 1 and p_email == ''                     # Privatpatient ohne E-Mail
'Schmerzpatient' in markerliste                            # Folgemarker
any(d['code'].startswith('F45.4') and d['typ'] == 'G' for d in kvdiagnosen)
```

Der letzte Ausdruck zeigt: Auch im Modus einfach lassen sich Listen über `any()`/`all()`/`sum()`
auswerten, denn es ist echtes Python-`eval`. Geprüft ist das im nachgebauten Rahmen
(`scripts/marker_skript.py`).

## 3 · Modus erweitert — ein Python-Programm

```python
# Parameter
pruefziffer = '03220'
fenster = 0.75            # laufendes + 3 Quartale zurück

# Code
returnvalue = 0
for l in select(kvleistungen, startQuartal=heuteQuartal - fenster, endQuartal=heuteQuartal):
    if l['code'] == pruefziffer:
        returnvalue = 1
        break
```

- Ergebnis in **`returnvalue`**: `1` setzt, `0` entfernt. `[Hersteller]` Auch jede andere Zahl (z. B. `2`)
  entfernt. `[Code]`
- Gliederung „# Parameter“ oben, „# Code“ darunter. So arbeiten alle Herstellerbeispiele. `[RI]`
- In Schleifen nur **auf 1 setzen** und mit `break` abbrechen. Kein `else: returnvalue = 0`,
  sonst zählt nur das letzte Element (Forum 28295).
- Beim Umschalten auf *erweitert* trägt tomedo `returnvalue = 0` als Vorlage ein. Im Editor fügt ↩
  einen Zeilenumbruch ein. Gespeichert wird, wenn das Feld den Fokus verliert. `[Test]`
- `print()` ist erlaubt, die Ausgabe erscheint aber **nirgends** in tomedo. `[Test]`

## 4 · Datentypen und Zeit

| Typ | Form im Skript | Hinweis |
|---|---|---|
| string | `'Text'` | leer = `''`. Codes, PZN und GOP sind **immer Strings** (`'03220'`) |
| integer, float | `3`, `2.5` | |
| bool | `0` / `1` (int) | mit `== 1` prüfen |
| date | String `'TT.MM.JJJJ'` | rechnen über `datetime.datetime.strptime(x, '%d.%m.%Y')`. **Leer = `'(null)'`**, nicht `''`; auch leere Datumsschlüssel in Listen (`druckDatum`, `bezahltDatum`, `ende` …) **[ungeprüft]** |
| Jahr+Quartal | Float `jahr + 0.25 × (quartal − 1)` | Q4/2026 = `2026.75` `[Test]` |
| Listen | Liste von Dicts | Schlüssel siehe Abschnitt 6 |

- `heuteDatum` = `'12.10.2026'` (mit führenden Nullen), `heuteQuartal` = `2026.75` `[Test]`.
- **Quartalsfenster:** laufendes Quartal = `startQuartal=heuteQuartal, endQuartal=heuteQuartal`.
  Letzte 4 Quartale inklusive laufendem = `heuteQuartal - 0.75`. Die Herstellerbeispiele schreiben
  `heuteQuartal-1`: das sind **5** Quartale.
- `jahre(p_geburt)` liefert ganze Jahre (int). `[Test]` Ohne Geburtsdatum scheitert es an `'(null)'`
  („time data '(null)' does not match format“) **[ungeprüft]**.
- `float`-Variablen kommen mit 6 Nachkommastellen, `bool` als `0`/`1`. `[Code]`

## 5 · Hilfsfunktionen (Quelltext in `variablen.md`)

| Funktion | Zweck |
|---|---|
| `select(liste, startDatum='TT.MM.JJJJ', endDatum='TT.MM.JJJJ')` | Einträge im Datumsbereich, Grenzen inklusive. Braucht `'datum'` |
| `select(liste, startQuartal=x, endQuartal=y)` | Einträge im Quartalsbereich, inklusive. Braucht `'jahr'` und `'quartal'` |
| `jahre('TT.MM.JJJJ')` | Alter in ganzen Jahren |
| `mutterschutz(datum)` | Datum 42 Tage vor dem Termin |
| `schwangerschaftstage(geburtstermin, zyklusdauer)` | Schwangerschaftstag |

**Fallen in `select`:** Werden beide Paare übergeben, gewinnt das Datum. Fehlt eine Grenze oder ist
sie `0`, gibt `select` **die ganze Liste** zurück, ohne Fehlermeldung. Die Datumsgrenzen müssen
Strings sein, kein `datetime` (Forum 31788). `select` braucht den Schlüssel `datum` bzw. `jahr`/`quartal`:
`kvscheine` und alle Rechnungslisten haben **kein `datum`**; Rechnungen, `orgCaves`, Guthaben und
Teilnahmen haben **kein `jahr`/`quartal`** → `KeyError` **[ungeprüft]**. Dort selbst filtern, z. B. über
`druckDatum`, `erstelltAm` oder `datumLetzteLeistung`.

## 6 · Schlüssel der Listenelemente

Belegt aus „Skript kopieren“ an Demo-Akten `[Test]` und vollständig aus dem Quellcode `[Code]`.

| Liste | Schlüssel (Typ) | Quelle |
|---|---|---|
| `karteieintraege` | `typ` (Kürzel; bei Formularen das Formulartyp-Kürzel) `datum` `jahr`(int) `quartal`(int) `eintrag` (Klartext, Zeilenumbrüche als Leerzeichen) `doku` (Kürzel des Dokumentierenden) `betriebsstaette` (Kürzel) `medientyp`. Enthält **Karteieinträge, Formulare und Caves** | Test, Code |
| `kvdiagnosen`, `hzvdiagnosen`, `karteidiagnosen` | `code` `bezeichnung` `typ` (A/G/V/Z) `datum` `jahr` `quartal` `dauerdiagnose`(0/1) `abgesetzt`(0/1) **`'manuell abgesetzt'`** (mit Leerzeichen!) `meldepflicht`(0/1) `ort` (L/R/B) `freitext` | Test, Code |
| – `abgesetzt` | 1, wenn die Diagnose zu Beginn des **Vorquartals** nicht mehr aktiv ist (von tomedo berechnet, umfasst manuell und automatisch abgesetzte) | Code |
| – `'manuell abgesetzt'` | 1, wenn die Diagnose ausdrücklich abgesetzt ist | Code |
| `medikamentenplan`, `verordnungen` | `name` `atc` (z. B. `'N06AA09 (Amitriptylin)'`, mit Klartext!) `pzn` `autIdem`(0/1) `abgesetzt`(0/1, inkl. abgelaufener Zeitraum) `datum` `jahr` `quartal` `freitext` (Dosierungsfreitext) | Test, Code |
| `kvscheine` | `jahr` `quartal` `freitext` `sachkosten`(float) `vermittlungsart`(int 0–6) `scheinart`(int) — **kein `datum`** | Test, Code |
| `kvleistungen` | `code` `datum` `jahr` `quartal` `anzahl` `kurztext` `steigerungsfaktor` (immer 1.0) `betriebsstaette` `leistungserbringer` `abrechner` (je Kürzel) — **kein `langtext`** | Code |
| `hzvleistungen` | wie `kvleistungen`, `kurztext`/`langtext` immer leer | Code |
| `privatleistungen`, `bgleistungen`, `bgfacharztleistungen`, `bgunfallleistungen` | wie `kvleistungen` + `langtext`, echter `steigerungsfaktor` | Code |
| `bebleistungen`, `belleistungen`, `bemaleistungen`, `materialleistungen` (Zahnarzt) | `code` `bezeichnung` `datum` `jahr` `quartal` `anzahl` `betriebsstaette` `leistungserbringer` `abrechner` | Code |
| `privatrechnungen` (ohne BG) | `druckDatum` `erstelltAm` `bezahltDatum` `datumLetzteLeistung` `mahnDatum1` `mahnDatum2` `mahnDatum3` (Datumstexte) `kostenvoranschlag` `bezahlt` `teilbetrag` `versandt` `pvs` (0/1) `kosten` `bezahlterTeilbetrag` `sachkosten` (float) `mahnstufe` (int) `festbetrag` (**Text**, z. B. `'0.000000'`) `freitext` `bemerkung` `versicherungsname` `tariftyp` — **kein `datum`, `jahr`, `quartal`** | RI, Code |
| `bgrechnungen`, `bgfacharztrechnungen`, `bgunfallrechnungen` | wie `privatrechnungen`, ohne `versicherungsname` und `tariftyp` | Code |
| `guthabenEinzahlungen`, `guthabenAuszahlungen` | `datum` `freitext` `betrag` (ohne Stornos) | RI, Code |
| `hzvTeilnahmen` | `beginn` `ende` `vertragsname` (alle Teilnahmen, auch beendete) | Code |
| `orgCaves` | `datum` `text` | Code |
| `markerliste` | Liste von **Strings** (Beschreibungen der **vor** diesem Lauf gesetzten Marker) | Test, Code |
| ~~`svTeilnahme`~~ | steht im Katalog, ist aber **nicht definiert** → `name 'svTeilnahme' is not defined`. Der Client kennt intern nur `svTeilnahmen` und füllt die Katalogvariable deshalb nicht | Test, Code |

Unbelegte Schlüssel **nicht raten**. Lieber vorher an einer Demo-Akte nachsehen, siehe Abschnitt 7.

**Sortierung:** `karteieintraege` ist absteigend nach Datum sortiert, `[0]` ist der jüngste
Eintrag. Diagnosen kommen nicht streng sortiert. `[Test]`
**`kvdiagnosen` enthalten die Diagnosen aller Scheine**, auch alter, deshalb filtern. `[Test]`
Achtung bei Dauerdiagnosen: Liegt das Diagnosedatum nicht im Scheinquartal, setzt tomedo `datum` auf den
**ersten Tag des Scheinquartals**, `jahr`/`quartal` bleiben aber beim **eigenen Diagnosedatum** `[Code]`.
Folge: `select(kvdiagnosen, startQuartal=heuteQuartal, endQuartal=heuteQuartal)` findet eine aus einem
Vorquartal übernommene Dauerdiagnose **nicht**, `select(kvdiagnosen, startDatum=…, endDatum=…)` über das
laufende Quartal dagegen schon **[ungeprüft]**.

## 7 · Testen und Debuggen

1. **Offline zuerst:** `python3 scripts/marker_skript.py testlauf skript.py` baut den
   tomedo-Rahmen nach, prüft die typischen Fallen und führt das Skript gegen einen synthetischen
   Patienten aus. `--daten x.json` spielt eigene (synthetische) Werte ein.
2. **In tomedo:** Testpatienten über das Suchfeld oben in der Mitte laden, **nur eine Demo-Akte**.
   „Skripte testen“ führt **alle automatischen** Marker an diesem Patienten aus und setzt sie dort
   sofort; Marker, deren Automatik an diesem Patienten abgeschaltet ist, bleiben außen vor. Ohne
   Testpatient: „Kein Patient zum testen der Skripte ausgewählt.“ Rückmeldung in Hinweis-Fenstern:
   - „Die Analyse aller automatisierten Tags hat N Millisekunden gedauert.“ (ab 0,5 s „… N Sekunden …“)
   - „Die Automatisierung der Marker X ist deaktiviert.“, wenn am Testpatienten Marker abgeschaltet sind `[Code]`
   - bei Fehlern zusätzlich „Das Skript zur Automatisierung des Tags X ist fehlgeschlagen.“ und
     „Python Fehler in Tag X: <Exception-Text>“; bei modularen Markern statt dessen „Der Marker X kann
     nicht ausgewertet werden. Bitte überprüfen Sie die logische Verknüpfung der Elemente. …“ `[Code]`
   - **Keine** Meldung gibt es, wenn schon der gemeinsame Variablenblock scheitert (z. B. Apostroph in
     einem Textfeld des Patienten): dann bleibt nur die Laufzeitmeldung, und kein Marker ändert sich
     **[ungeprüft]**.
3. **Debug-Kanal:** Da `print` unsichtbar ist, bringt `raise Exception('…' + str(wert))` einen Wert
   als Fehlermeldung ans Licht. Nur an Demo-Akten verwenden und danach wieder entfernen.
   Beobachtung: Beim wiederholten Test desselben Fehlers blieb die Meldung teils aus. Dann zeigt
   Weg 4 das Ergebnis zuverlässig.
4. **Skript kopieren** am Demo-Testpatienten → Zwischenablage als `.py` speichern → lokal
   `python3 -I datei.py`. Damit sieht man das echte Ergebnis und alle Datenstrukturen. Die
   Zwischenablage enthält die Patientendaten im Klartext, deshalb **ausschließlich mit Demo-Akten**
   arbeiten und die Zwischenablage danach leeren.
