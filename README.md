# Samenwerkplek

Eerste versie van een gedeelde werkplek voor meerdere bedrijven: wie doet wat, projecten, bestanden en afspraken.

## Bekijken

Download `index.html` en open het in je browser. Er is niets te installeren.

Buiten Claude draait de pagina als voorbeeld met verzonnen gegevens. Je kunt alles uitproberen, maar wijzigingen worden niet bewaard.

## Hoe het werkt

- Alles staat in `index.html`: opmaak, code en voorbeeldgegevens (functie `voorbeeld`).
- Er zijn zes soorten gegevens: bedrijven, mensen, projecten, taken, bestanden en afspraken.
- Als Claude-artifact bewaart de pagina gegevens via `claude.use('db')` en uploads via `claude.use('assets')`.
- Alle wijzigingen aan gegevens lopen via de functie `wr`. Het laden gebeurt onderaan het script. Wie een eigen database wil gebruiken, past die twee plekken aan, plus de upload in `save`.

## Nog niet gebouwd

- Inloggen met Microsoft 365
- Rechten per bedrijf
- Eigen database en hosting

Zet geen echte klantgegevens of wachtwoorden in deze repository.
