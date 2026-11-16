# Sauberes Zuhause – statische Website

Reines HTML/CSS/JS. Kein Build, kein Backend.

    index.html                          Seite (CSS + JS inline)
    images/hero-wohnung.jpg             Hero-Hintergrund
    images/vorher-nachher-collage.jpg   Vorher-/Nachher-Collage (komplett, ungeschnitten)
    vercel.json                         Security-Header

Vorschau: Ordner öffnen und index.html doppelklicken (relative Pfade) – oder `python3 -m http.server 3000`.
Echten Google-Bewertungslink: `CONFIG.reviewUrl` am Ende von index.html eintragen.
Bewertungen: Demo-Bewertungen wurden entfernt. Der Button "Jetzt auf Google bewerten" im Abschnitt #bewertungen bleibt ohne Link, bis `CONFIG.reviewUrl` gesetzt ist.
Impressum: Dialog am Ende von index.html (Pflichtangaben ergänzen, sobald vorhanden). Datenschutzerklärung: weiterhin Platzhalter-Dialog.
