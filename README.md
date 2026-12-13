# Patiansen

Patienser och kortspel i webbläsaren, gjorda för att spelas på telefonen men lika bra på datorn. Appen kan installeras som PWA och fungerar utan internet.

**Spela:** https://patians.akegauffin.com

## Spel

| Spel | Kort beskrivning |
| --- | --- |
| **Idioten** | Släng kort tills bara de fyra essen är kvar. |
| **Harpan** | Klassisk Klondike. Bygg upp alla färger från ess till kung. Dra 1 eller 3 kort. |
| **Pyramiden** | Para ihop kort som blir 13 och riv hela pyramiden. Tre varv genom leken. |
| **Blackjack** | Kom närmare 21 än given. Marker, dubbla, blackjack betalar 3:2. |

Fullständiga regler finns under **Regler** i varje spel.

## Funktioner

- Byggd för mobilen först: tappa för att flytta kort, och dra och släpp i Harpan
- Anpassad för dator: större kort, hover-effekter och tangentbordsstyrning
- Svenska och engelska
- Ångra hur många steg som helst (inte i Blackjack)
- Pågående omgång och statistik sparas i webbläsaren (`localStorage`)
- Konfetti när du vinner
- Installerbar som app, med offline-stöd via service worker
- Ruta på startsidan för att önska nya spel eller ge feedback via mejl

## Tangentbord

| Tangent | Gäller | Funktion |
| --- | --- | --- |
| `1`–`4` | Startsidan | Välj spel |
| `Ctrl/Cmd+Z`, `U` | Alla spel utom Blackjack | Ångra |
| `N` | Alla spel utom Blackjack | Ny omgång |
| `R` | Alla spel | Visa regler |
| `Esc` | Alla spel | Avmarkera, eller gå tillbaka till startsidan |
| `1`–`4`, `Mellanslag` | Idioten | Tappa på hög 1–4, ge nya kort |
| `W`/`1`–`7`, sedan `1`–`7`/`F`/`Enter` | Harpan | Välj kort och flytta dem |
| `Mellanslag`, `A` | Harpan | Vänd upp kort från leken, lägg upp allt som går |
| `←` `→`, `Enter`, `Mellanslag` | Pyramiden | Flytta markören, välj kort, vänd upp kort |
| `1`–`4`, `C`, `Enter`, `H`, `S`, `D` | Blackjack | Marker, rensa, dela ut, ta kort, stanna, dubbla |

## Filer

```
index.html              Hela appen: HTML, CSS och JavaScript i en fil
manifest.webmanifest    PWA-manifest (namn, ikoner, genvägar)
sw.js                   Service worker för offline-stöd
icon-192.png            App-ikon
icon-512.png            App-ikon
icon-maskable-512.png   App-ikon (maskable, för Android)
apple-touch-icon.png    Ikon för iOS hemskärm
favicon.png             Favicon
CNAME                   Egen domän för GitHub Pages
```

Inga beroenden och inget byggsteg. Det enda som hämtas utifrån är typsnitten från Google Fonts.

## Köra lokalt

```bash
python3 -m http.server 8000
```

Öppna sedan http://localhost:8000. Service workern och installationen fungerar bara över https, eller på `localhost` i vissa webbläsare. Själva spelet fungerar överallt.

## Publicering

Sajten ligger på GitHub Pages:

1. Settings → Pages → Deploy from a branch → `main`, `/ (root)`
2. DNS hos Porkbun: en `CNAME`-post från `patians` till `ake-gauffin.github.io`
3. Kryssa i **Enforce HTTPS**

### Uppdatera

- **Bara `index.html` ändrad:** pusha. Appen hämtar nya versionen nästa gång den öppnas med internet.
- **Ikoner, manifest eller andra filer ändrade:** höj `VERSION` i `sw.js` (till exempel `patiansen-v3` → `patiansen-v4`) så att den gamla cachen rensas.

### Feedback-mejl

Feedbackrutan visas bara om en mejladress är inlagd. Sök efter `const MAIL=` i `index.html` och sätt adressen dit.

## Lägga till ett nytt spel

Varje spel är ett objekt i `GM` i `index.html` med ungefär samma delar:

- `init()` skapar ett nytt spelläge
- `render()` ritar upp spelet
- `tap(key)` hanterar tryck på element med `data-k`
- `key(k)` hanterar tangentbordet
- `check()` returnerar `{win, n}` när omgången är slut, annars `null`

Lägg sedan till spelet i `KEY`, `HASH` och `ORDER`. Texterna, alltså namn, beskrivning, regler och tangenter, läggs i `T.sv` och `T.en`.
