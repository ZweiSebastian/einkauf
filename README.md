# Einkauf – Monatsliste → Wocheneinkäufe (Android, Galaxy S23 Ultra)

Tab **Monat**: einfach runterschreiben, was im Monat gebraucht wird – eine Zeile pro Artikel.
Die App verteilt alles automatisch auf **W1–W4** (oder 5 Wochen), dort wird abgehakt.

## Monatsliste
Jede Zeile hat eigene Felder: **Menge | Artikel | da | Woche**.

| Eingabe | Ergebnis (4 Wochen) |
|---|---|
| 60 · Bananen | 15 / 15 / 15 / 15 |
| 60 · Bananen · da 4 | 11 / 15 / 15 / 15 |
| 1 · Müllbeutel | in die Woche mit den wenigsten Artikeln |
| 6 · Eier · Woche W3 | alle 6 in Woche 3 |
| 6 · Käse · Woche W3+4 | 3 / 3 nur in Woche 3 und 4 |
| 2 · Waschmittel · Woche W1+3 | alle zwei Wochen: 1 in W1, 1 in W3 |

**Menge lange drücken** öffnet den Packungsrechner: Inhalt pro Packung + Verbrauch pro Tag → Anzahl Packungen (z. B. 500 g Packung, 300 g/Tag, 28 Tage → 17 Packungen).
**≡ gedrückt halten und ziehen** sortiert die Liste; die Reihenfolge gilt auch in den Wochenlisten.

„Woche“ antippen öffnet eine Auswahl zum Ankreuzen (beliebige Kombination, „Alle“ = automatisch). Artikel leeren = Zeile löschen.

## Gespeicherte Listen
Im Tab Monat auf **Gespeicherte Listen** tippen: aktuelle Monatsliste unter einem Namen speichern und später wieder laden.
Eine gespeicherte Liste antippen → *Als Monatsliste laden*, *Bearbeiten*, *Mit aktueller Monatsliste überschreiben*, *Kopieren*, *Umbenennen*, *Löschen*.
Beim Laden wird der laufende Monat ersetzt, Haken und „da“ sind danach leer. Beim Bearbeiten bleibt der laufende Monat unverändert.
Gespeicherte Listen werden mit abgeglichen und stehen auf beiden Handys.

## Wochenlisten
**Tippen** = abhaken. **Lange drücken** öffnet:
- *Nur teilweise gekauft …*: z. B. 4 von 6 bekommen, dann bleiben 2 in dieser Woche offen
- *Schon zuhause vorhanden …*
- *Wochen wählen …* / *Auf alle Wochen verteilen*

Komplett vorrätige Artikel stehen abgehakt mit „alles schon da“ in der Liste.
Unten in jeder Woche gibt es ein Feld für Nachträge nur für diese Woche („3 Avocados“).
## Abgleich mit dem iPhone
Oben auf „Abgleich einrichten“ tippen und den Verbindungs-Code (`EK1-…`) einfügen. Danach gleicht die App alle paar
Sekunden mit der gemeinsamen Liste ab (Supabase). Das iPhone nutzt die Web-App im Ordner `docs/` (GitHub Pages: https://zweisebastian.github.io/einkauf/) mit demselben Code. Die Web-App ist auf Englisch, die Android-App auf Deutsch – der Abgleich ist davon unabhängig.
Ohne Code bleibt alles nur lokal auf dem Handy.

## APK bauen (nur Browser nötig)
1. Neues Repository auf github.com anlegen.
2. Diesen Ordner hochladen (inkl. des versteckten Ordners `.github`).
3. Unter **Actions** läuft „APK bauen“ automatisch (~5 Min.).
4. Unter **Releases** liegt danach `Einkauf.apk` → auf dem Handy herunterladen und installieren.
