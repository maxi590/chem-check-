# Chemie-Checker für Reinigungssysteme

Prüft eingegebene chemische Verbindungen auf Plausibilität und bewertet ihren Einsatz in Reinigungssystemen.

## Nutzung

Einfach `index.html` im Browser öffnen — keine Installation, kein Build, keine Abhängigkeiten.

## Funktionen

- **Einzelanalyse:** Summenformel oder Trivialname eingeben (z. B. `NaOH`, `C6H8O7`, „Natronlauge“, `SO4^2-`)
  - Syntaxprüfung (Elemente, Klammern, Hydrate wie `CuSO4·5H2O`, Ladungen)
  - Valenz-/Ladungsbilanz über übliche Oxidationsstufen (erkennt chemisch unmögliche Formeln)
  - Molmasse, Elementzusammensetzung
- **Stoffdatenbank:** 163 Stoffe in 12 Kategorien (Säuren, Basen, Amine, Lösungsmittel, Oxidationsmittel, Chelatbildner, Tenside, Enzyme …) mit pH, Reinigungs-Einsatz, Materialverträglichkeit und Gefahrenhinweisen
- **Reinigungssystem-Bewertung:** passender Systemtyp (alkalisch / sauer / neutral / desinfizierend)
- **Kombinationsprüfung:** Gefahrenregeln für Mischungen (Chlorgas durch Bleiche + Säure, Chlorkamine durch Bleiche + Ammoniak/Amine, Peroxid-Bildung, Nitrosamine, Überdruck durch Säure + Carbonat u. a.) plus Empfehlungen für sinnvolle Kombinationen

## Technisch

- Eine einzige HTML-Datei (HTML + CSS + JavaScript, ohne externe Abhängigkeiten)
- Reine Logik ist von der UI getrennt und per Node testbar (`module.exports` am Dateiende)

## Hinweis

Technisches Prüf- und Planungswerkzeug auf Basis chemischer Grunddaten. Ersetzt kein Sicherheitsdatenblatt und keine Gefahrstoffbeurteilung — immer SDS und Betriebsvorschriften beachten.
