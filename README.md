# White Ocean Online — Offizieller Webshop (Ash Pinnacle GmbH)

Statischer Webshop-Prototyp (reines HTML5 & CSS3, ohne JavaScript und ohne externes Tracking) im Rahmen der Lehrveranstaltung **Daten- und Informatikrecht (TU Wien)**.

## Überblick (Aufgabe 0)

- **Softwareprodukt:** *White Ocean Online* (Korean-Like Fantasy MMORPG in der Spielwelt *Solvathia* mit 5 spielbaren Klassen)
- **Zielgruppe:** Alle Gaming-Begeisterten unabhängig von Alter oder Geschlecht
- **Unternehmen:** Ash Pinnacle GmbH (Ash Pinnacle Street 67, 1010 Wien, Österreich | ~100 Mitarbeitende | `office@ashpinnacle.at`)
- **Geschäftsmodell:** All-Access-Abonnement (1 Monat: 12,99 € | 3 Monate: 11,99 €/Monat | 6 Monate: 10,99 €/Monat | 12 Monate: 9,99 €/Monat)

## Seitenstruktur & Zuordnung zu den Aufgaben

| Datei | Inhalt & Aufgabe |
| --- | --- |
| `index.html` | Startseite mit Spielwelt *Solvathia*, Weltkarte, Klassenübersicht, CSS-Intro-Animation, Klangmarken-Audio & 4 Abo-Tarifen (**Aufgabe 0, 1, 2**) |
| `checkout.html` | Rein statisch gemockter Bestellprozess inkl. EULA-Clickwrap & FAGG-Hinweis (**Aufgabe 0, 4, 5, 6**) |
| `barrierefreiheit.html` | Barrierefreiheitserklärung nach BaFG & WCAG 2.2 Level AA (**Aufgabe 1**) |
| `urheberrecht.html` | Medienverzeichnis & Urheberrechtshinweise für Bilder, Grafiken, Animation, Audio, Schriftart (*Cinzel*) & Texte (**Aufgabe 2**) |
| `about.html` | Vorstellung der Ash Pinnacle GmbH, 3 Markenformen (Wort-, Bild- & Klangmarke), Nizza-Klassen (9, 41, 42) & Kollisionsprüfung via EUIPO/TMview (**Aufgabe 0, 3**) |
| `lizenz.html` | Endbenutzer-Lizenzvereinbarung (EULA), Rechteeinräumung & Haftungsbeschränkung (**Aufgabe 4**) |
| `datenschutz.html` | Datenschutzerklärung nach DSGVO & TKG 2021 inkl. statisch gemockter Cookie-Auswahl (**Aufgabe 5**) |
| `kontakt.html` | Kontaktdaten & barrierefreies, statisch gemocktes Kontaktformular (**Aufgabe 6**) |
| `impressum.html` | Impressum & Offenlegung gemäß §§ 24, 25 MedienG, § 5 ECG, § 14 UGB, GewO (**Aufgabe 6**) |
| `robots.txt` | Maschinenlesbarer TDM-/Scraping-Vorbehalt gemäß § 42h Abs. 3 UrhG (**Aufgabe 2**) |

## Lokale Vorschau & GitHub Pages Deployment

Da die Website vollständig statisch in reinem HTML5 und CSS3 (ohne JavaScript oder Build-Schritt) umgesetzt ist:

1. **Lokal ansehen:** Einfach `index.html` direkt im Webbrowser öffnen.
2. **GitHub Pages aktivieren:** Im Repository `White-Ocean-Online` unter *Settings → Pages → Build and deployment* als Source `Deploy from a branch` (`main` / `/ (root)`) auswählen.
