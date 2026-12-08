# scadieiendom.no

Statisk nettside. Ingen rammeverk, ingen byggesteg, ingen avhengigheter.
Filene i denne mappa **er** nettsiden — rediger dem direkte.

| Fil | Hva det er |
|---|---|
| `index.html` | Forsiden |
| `personvern.html` | Personvernerklæring |
| `style.css` | All CSS |
| `images/` | Portrettbilder |
| `robots.txt`, `sitemap.xml` | SEO |

## Se endringer lokalt

```sh
python3 -m http.server 8000
```
Åpne http://localhost:8000

## Publisering

Push til `main` → siden går live automatisk.

## Historikk

Siden lå tidligere på OpenAI ChatGPT Sites, bygget via en kjede av
tekst-erstatninger i `../../Documents/Codex/2026-09-23/du-e/scadi-nettsider/`.
Den kjeden er forlatt. Det gamle prosjektet beholdes som arkiv (det inneholder
også CRM/leadmottak for airbnbutleieren.no, som er noe annet).

## Ikke rør

- **MX-recordene** peker på Microsoft 365 (post@scadieiendom.no).
