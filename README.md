# Linevo – Website

Statische Website für GitHub Pages: https://jannistsangaris.github.io/glp1-web/

Keine Skripte, keine Cookies, keine externen Schriften. Die Warteliste ist ein normales HTML-Formular,
das direkt an Brevo sendet (Double-Opt-in, Server in der EU).

## Seiten

| Deutsch | Français | English | Inhalt |
|---|---|---|---|
| `index.html` | `fr/index.html` | `en/index.html` | Startseite mit Warteliste |
| `danke.html` | `fr/merci.html` | `en/thanks.html` | Nach dem Absenden: «Bitte E-Mail bestätigen» |
| `bestaetigt.html` | `fr/confirme.html` | `en/confirmed.html` | Nach Klick auf den Bestätigungslink |
| `datenschutz.html` | `fr/confidentialite.html` | `en/privacy.html` | Datenschutzerklärung (App + Website + Warteliste) |
| `impressum.html` | `fr/mentions-legales.html` | `en/imprint.html` | Impressum |

Bilder in `assets/`: App-Ansichten (Beispieldaten, `app-*-de/fr/en.webp`), Vorschaubilder für geteilte
Links (`og-de/fr/en.png`), Favicon und Apple-Touch-Icon. Sobald echte Screenshots aus TestFlight vorliegen,
die `app-*.webp` durch diese ersetzen (gleiche Dateinamen, Hochformat 600 × 1300 px).

## Warteliste mit Brevo einrichten (einmalig, ca. 10 Minuten)

1. Konto auf https://www.brevo.com eröffnen (Gratis-Plan).
2. **Kontakte → Listen**: drei Listen anlegen, «Warteliste DE», «Warteliste FR» und «Warteliste EN».
3. **Kontakte → Formulare → Anmeldeformular erstellen** (je eines für DE, FR und EN):
   - Felder: nur **E-Mail** und ein **Opt-in-Feld** (Kontrollkästchen).
   - Liste: die passende Warteliste.
   - **Double-Opt-in** wählen («Doppelte Bestätigung»), Bestätigungsmail auf Deutsch, Französisch bzw. Englisch.
   - Weiterleitung nach dem Absenden: `https://jannistsangaris.github.io/glp1-web/danke.html`
     (FR: `.../glp1-web/fr/merci.html`, EN: `.../glp1-web/en/thanks.html`).
   - Weiterleitung nach der Bestätigung: `.../glp1-web/bestaetigt.html` (FR: `.../glp1-web/fr/confirme.html`, EN: `.../glp1-web/en/confirmed.html`).
   - Unter **Teilen** die Variante **«Einfaches HTML» (Simple HTML)** wählen und die Adresse aus
     `action="https://….sibforms.com/serve/…"` kopieren.
4. Die Adressen (DE, FR, EN) an Claude geben. Sie stehen im Generator (`FORMULAR_URL` in `seiten.py`,
   Kopie im Projektordner `website-quellen`); solange eine Adresse fehlt, ist das Formular dieser Sprache
   gesperrt und zeigt «Die Anmeldung öffnet in Kürze».
   Die Feldnamen (`EMAIL`, `OPT_IN`, `email_address_check`, `locale`, `html_type`) mit dem Code von Brevo
   vergleichen. Brevo sendet kein `OPT_IN`; das Einwilligungs-Kästchen prüft nur der Browser.
5. In Brevo bei Kampagnen **Öffnungs- und Klick-Tracking ausschalten** (so steht es in der
   Datenschutzerklärung) und die Liste spätestens sechs Monate nach dem Launch löschen.

Hinweis: Als Absender eignet sich eine eigene Domain mit E-Mail (z. B. linevo.ch). Mit einer Gratis-Adresse
(z. B. Hotmail) landen Bestätigungsmails eher im Spam.

## Zum Launch (App ist live)

- In `index.html`, `fr/index.html` und `en/index.html` den Platzhalter «App Store · Januar 2027» durch das offizielle
  Badge von Apple ersetzen (Anleitung als Kommentar im Code, Badge-Dateien von
  https://developer.apple.com/app-store/marketing/guidelines/).
- Smart-App-Banner aktivieren: `<meta name="apple-itunes-app" content="app-id=…">` (im `<head>` vorbereitet).
- Texte «Ab Januar 2027» und die Warteliste durch «Jetzt laden» ersetzen.

## Offen

- Kontakt-E-Mail: überall `KONTAKT_EMAIL` ersetzen (Impressum, Datenschutz, Fusszeile).
- Eigene Domain (linevo.ch): in den Pages-Einstellungen eintragen (legt die Datei `CNAME` an) und im
  Generator `BASIS` auf `https://linevo.ch/` setzen (ändert `<head>`-Angaben und `sitemap.xml`).

## Werberecht

Keine Markennamen von Medikamenten, keine Heilversprechen (HMG Art. 32, HWG § 10).
Linevo dokumentiert, erinnert und informiert: keine Dosis- oder Therapieempfehlungen.
