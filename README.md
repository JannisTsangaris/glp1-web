# Linevo – Website

Statische Website für GitHub Pages: https://jannistsangaris.github.io/glp1-web/

Keine Skripte, keine Cookies, keine externen Schriften. Die Warteliste ist ein normales HTML-Formular,
das direkt an Brevo sendet (Double-Opt-in, Server in der EU).

## Seiten

| Deutsch | Français | Inhalt |
|---|---|---|
| `index.html` | `fr/index.html` | Startseite mit Warteliste |
| `danke.html` | `fr/merci.html` | Nach dem Absenden: «Bitte E-Mail bestätigen» |
| `bestaetigt.html` | `fr/confirme.html` | Nach Klick auf den Bestätigungslink |
| `datenschutz.html` | `fr/confidentialite.html` | Datenschutzerklärung (App + Website + Warteliste) |
| `impressum.html` | `fr/mentions-legales.html` | Impressum |

Bilder in `assets/`: App-Ansichten (Beispieldaten, `app-*-de/fr.webp`), Vorschaubilder für geteilte
Links (`og-de/fr.png`), Favicon und Apple-Touch-Icon. Sobald echte Screenshots aus TestFlight vorliegen,
die `app-*.webp` durch diese ersetzen (gleiche Dateinamen, Hochformat 600 × 1300 px).

## Warteliste mit Brevo einrichten (einmalig, ca. 10 Minuten)

1. Konto auf https://www.brevo.com eröffnen (Gratis-Plan).
2. **Kontakte → Listen**: zwei Listen anlegen, «Warteliste DE» und «Warteliste FR».
3. **Kontakte → Formulare → Anmeldeformular erstellen** (einmal für DE, einmal für FR):
   - Felder: nur **E-Mail** und ein **Opt-in-Feld** (Kontrollkästchen).
   - Liste: die passende Warteliste.
   - **Double-Opt-in** wählen («Doppelte Bestätigung»), Bestätigungsmail auf Deutsch bzw. Französisch.
   - Weiterleitung nach dem Absenden: `https://jannistsangaris.github.io/glp1-web/danke.html`
     (FR: `.../glp1-web/fr/merci.html`).
   - Weiterleitung nach der Bestätigung: `.../glp1-web/bestaetigt.html` (FR: `.../glp1-web/fr/confirme.html`).
   - Unter **Teilen** die Variante **«Einfaches HTML» (Simple HTML)** wählen und die Adresse aus
     `action="https://….sibforms.com/serve/…"` kopieren.
4. Die zwei Adressen (DE und FR) an Claude geben oder selbst eintragen: in `index.html` und `fr/index.html`
   je zweimal `BREVO_FORMULAR_URL_DE` bzw. `BREVO_FORMULAR_URL_FR` ersetzen und bei beiden Formularen
   `disabled` am `<fieldset>` sowie die Zeile «Die Anmeldung öffnet in Kürze» entfernen.
   Die Feldnamen (`EMAIL`, `OPT_IN`, `email_address_check`, `locale`, `html_type`) mit dem Code von Brevo
   vergleichen. Brevo sendet kein `OPT_IN`; das Einwilligungs-Kästchen prüft nur der Browser.
5. In Brevo bei Kampagnen **Öffnungs- und Klick-Tracking ausschalten** (so steht es in der
   Datenschutzerklärung) und die Liste spätestens sechs Monate nach dem Launch löschen.

Hinweis: Als Absender eignet sich eine eigene Domain mit E-Mail (z. B. linevo.ch). Mit einer Gratis-Adresse
(z. B. Hotmail) landen Bestätigungsmails eher im Spam.

## Zum Launch (App ist live)

- In `index.html` und `fr/index.html` den Platzhalter «App Store · Januar 2027» durch das offizielle
  Badge von Apple ersetzen (Anleitung als Kommentar im Code, Badge-Dateien von
  https://developer.apple.com/app-store/marketing/guidelines/).
- Smart-App-Banner aktivieren: `<meta name="apple-itunes-app" content="app-id=…">` (im `<head>` vorbereitet).
- Texte «Ab Januar 2027» und die Warteliste durch «Jetzt laden» ersetzen.

## Offen

- Kontakt-E-Mail: überall `KONTAKT_EMAIL` ersetzen (Impressum, Datenschutz, Fusszeile).
- Eigene Domain (linevo.ch): Datei `CNAME` anlegen und die absoluten Adressen
  (`https://jannistsangaris.github.io/glp1-web/`) in den `<head>`-Angaben und in `sitemap.xml` anpassen.

## Werberecht

Keine Markennamen von Medikamenten, keine Heilversprechen (HMG Art. 32, HWG § 10).
Linevo dokumentiert, erinnert und informiert: keine Dosis- oder Therapieempfehlungen.
