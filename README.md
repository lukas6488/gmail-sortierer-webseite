# gmail-sortierer-webseite

Zwei statische Seiten, damit Google die OAuth-App des
[Gmail-Sortierers](https://github.com/lukas6488/gmail-sortierer) veroeffentlichen
laesst.

**Warum es das gibt:** Eine Google-App im Status *Testing* bekommt
Refresh-Tokens, die **nach sieben Tagen verfallen**. Der Sortierer stuende dann
jede Woche still. Fuer den Wechsel nach *In production* verlangt Google eine
oeffentlich erreichbare Startseite und eine Datenschutzerklaerung. Genau dafuer
liegen die beiden Dateien hier — nicht, weil das Projekt eine Website braeuchte.

**Das ist der einzige oeffentliche Ordner der Sammlung.** Er muss es sein:
Google prueft die URLs von aussen. Es steht nichts darin, was nicht ohnehin im
Google-Zustimmungsbildschirm sichtbar waere.

**Keine persoenlichen Daten — weder auf den Seiten noch in den Commits.** Kein
Name, keine Mailadresse, keine Anschrift. Als Kontakt steht ein Verweis auf die
Adresse, die Google beim Anmelden selbst anzeigt. Commits in diesem Repo nur mit
der GitHub-Noreply-Adresse (`lukas6488@users.noreply.github.com`). Am
04.12.2026 wurde die Historie dafuer neu geschrieben, weil Name und Gmail-Adresse
offen darin standen.

| Datei | Zweck |
|---|---|
| `index.html` | Startseite — was die App tut und was sie ausdruecklich nicht tut |
| `life-dashboard/` | Dasselbe fuer die Google-App des Life-Dashboards (Projekt `lifedash-508519`), damit dessen Kalender-Anmeldung nicht alle 7 Tage verfaellt |
| `datenschutz.html` | Welche Felder gelesen werden, dass sie an Anthropic gehen, was gespeichert wird (nichts ausser Labels), wie man den Zugriff widerruft |

Ausgeliefert ueber GitHub Pages:
<https://lukas6488.github.io/gmail-sortierer-webseite/>

**Aendern muss man hier nur etwas,** wenn sich am Verhalten des Sortierers
etwas aendert, das in der Datenschutzerklaerung steht — etwa der
Berechtigungsumfang, die Felder, die an Anthropic gehen, oder dass doch etwas
gespeichert wird. Dann gilt: erst hier korrigieren, dann behaupten.
