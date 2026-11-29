# Linda Cube — Traduzione italiana

Patch di traduzione in italiano di **Linda³ (Linda Cube)** per PC Engine Super CD-ROM²
(Alfa System / NEC, 1995), il gioco di ruolo di fantascienza uscito solo in Giappone in cui il ranger
Ken deve salvare coppie di animali su un'Arca prima che una cometa distrugga il pianeta Neo Kenya.
Traduzione fatta direttamente dal testo giapponese. ©2026 Segata Kenshiro Italian Translation.

**Versione 1.3.** La patch si scarica dalla pagina [Releases](../../releases)
oppure dalla cartella [`patch`](patch).

| | | |
|---|---|---|
| ![Cartello](immagini/1-cartello.png) | ![Terreno](immagini/2-terreno.png) | ![Battaglia](immagini/3-battaglia.png) |
| ![Stato](immagini/4-stato.png) | ![Sottotitoli](immagini/5-sottotitoli.png) | |

## Cosa serve

- Il gioco originale giapponese, versione **Rev 2**, in formato `.cue`/`.bin`.
- La System Card 3.0 (o un emulatore che la usa, per esempio Mesen o Mednafen con `syscard3.pce`).
- Un programma per patch xdelta: xdelta3 oppure Delta Patcher (Windows/macOS/Linux).

La patch va applicata alla **traccia 02** (la traccia dati), nel formato Redump:
212.830.128 byte, file `Linda 3 (Japan) (Rev 2) (Track 02).bin`.
Se hai un'immagine con un solo `.bin`, prima va divisa in tracce (per esempio con `binmerge -s`).

| Traccia 02 | SHA-1 |
|---|---|
| Originale (Redump) | `3296a4db58a92a60dfbd35fc99a8c1943db995e1` |
| Italiana risultante | `5f2681d601ecbb2ce8961f18017e823b5a469f4b` |

La patch funziona anche su un altro dump che differisce dal Redump solo nel primo secondo del pregap
(SHA-1 `a0b3667691a437e96b844c632a156e2a788a66c9`, risultato `49c5732c6dafb8300ea0a5c11411a9f40c186902`).
Il gioco non è incluso e non lo sarà mai.

## Come applicare

```
xdelta3 -d -s "Linda 3 (Japan) (Rev 2) (Track 02).bin" "Linda 3 (Japan) (Rev 2) (Track 02) [Italian Translation Patch v1.3 Segata Kenshiro].xdelta" "Track 02 ITA.bin"
```

Poi sostituisci la traccia 02 nel `.cue` con il file nuovo (o rinominalo come l'originale, tenendo una
copia). Con Delta Patcher: file originale = traccia 02, patch = il file `.xdelta`, "Apply patch".

## Cosa è tradotto

- I dialoghi di tutte le scene.
- Menu, schermate di battaglia, nomi di oggetti, animali, equipaggiamenti e abilità.
- Cartelli dei luoghi.
- Sottotitoli italiani in cinque filmati parlati.

## Cosa resta in giapponese

- Il parlato (è audio). Gli altri filmati parlati non sono ancora sottotitolati.

## Note tecniche

- Alcuni nomi sono abbreviati per stare nelle finestre originali (equipaggiamenti, abilità, voci di menu).
- Le modifiche sono solo dati e codice 6280 ordinario, senza trucchi da emulatore: il disco masterizzato
  va letto con una System Card 3.0 o un Super CD-ROM² / Duo. Le prove sono state fatte in emulazione
  (Mesen 2), non su console vera: segnalazioni benvenute nelle [Issues](../../issues).

## Crediti

©2026 Segata Kenshiro Italian Translation

Opera amatoriale gratuita, non affiliata ad Alfa System, NEC né ai titolari dei diritti di Linda³.

---

**English:** Italian translation patch for Linda³ / Linda Cube (PC Engine Super CD-ROM², 1995).
Apply the xdelta patch to Track 02 of the Redump Rev 2 image (SHA-1 `3296a4db…`).
