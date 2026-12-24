# Linevo – Website

Statische Website für GitHub Pages: https://linevo.ch/ (die alte Adresse
https://jannistsangaris.github.io/glp1-web/ leitet GitHub automatisch dorthin weiter).

Keine Skripte, keine Cookies, keine externen Schriften, keine Formulare. Eine Warteliste gibt es nicht
(Entscheid 16.12.2026): Linevo geht im Januar 2027 direkt im App Store live. Kontakt: hello@linevo.ch.

## Seiten

| Deutsch | Français | English | Inhalt |
|---|---|---|---|
| `index.html` | `fr/index.html` | `en/index.html` | Startseite |
| `datenschutz.html` | `fr/confidentialite.html` | `en/privacy.html` | Datenschutzerklärung (App + Website) |
| `impressum.html` | `fr/mentions-legales.html` | `en/imprint.html` | Impressum |

Bilder in `assets/`: App-Ansichten (`app-*-de.webp` = echte TestFlight-Screenshots vom 16.12.2026, FR/EN noch Beispieldaten), Vorschaubilder für geteilte
Links (`og-de/fr/en.png`), Favicon und Apple-Touch-Icon. Sobald echte Screenshots aus TestFlight vorliegen,
die `app-*.webp` durch diese ersetzen (gleiche Dateinamen, Hochformat 600 × 1300 px).

## Zum Launch (App ist live)

Im Generator (`seiten.py`, Projektordner `website-quellen`) `APP_LIVE = True` setzen und die Seiten neu erzeugen.
Dann zeigen alle Sprachen den App-Store-Knopf mit Link auf https://apps.apple.com/app/linevo-glp-1-gewicht-halten/id6848035035,
das Smart-App-Banner in Safari (`apple-itunes-app`, App-ID 6848035035) und «Jetzt im App Store» statt «Bald».
Liegt `assets/app-store-de/fr/en.svg` (offizielles Badge von Apple) im Repo, erscheint das Badge, sonst ein Textknopf.

## Werberecht

Keine Markennamen von Medikamenten, keine Heilversprechen (HMG Art. 32, HWG § 10).
Linevo dokumentiert, erinnert und informiert: keine Dosis- oder Therapieempfehlungen.
