# Sauberes Zuhause – statische Website

Reines HTML/CSS/JS, kein Build. Fotos sind direkt in index.html eingebettet; die Originale liegen zusätzlich in images/.

    index.html   Seite (CSS, JS, Fotos inline)
    images/      Original-Fotos (zum Austauschen)
    vercel.json  Security-Header

Vorschau: index.html im Browser öffnen oder `python3 -m http.server 3000`.

Noch offen:
1. Google-Bewertungslink: `CONFIG.reviewUrl` am Ende von index.html eintragen (https://…). Bis dahin zeigt der Button nur einen Hinweis.
2. Impressum: Angaben eingetragen; weitere Pflichtangaben (z. B. USt-IdNr., falls vorhanden) sind als ausstehend markiert.
3. Datenschutzerklärung: Platzhalter bis zur Freigabe der korrekten Inhalte.

SEO (Platzhalter, bis die Domain feststeht):
- index.html (Kommentarblock im <head>): canonical, og:url, og:image einkommentieren und IHRE-DOMAIN.de ersetzen.
- sitemap.xml: IHRE-DOMAIN.de ersetzen. robots.txt: Sitemap-Zeile einkommentieren.
- LocalBusiness-JSON-LD (im <head>): nur bestätigte Daten. Öffnungszeiten, Bewertungen etc. bewusst nicht enthalten.
- Danach: Website in der Google Search Console anmelden und sitemap.xml einreichen.
