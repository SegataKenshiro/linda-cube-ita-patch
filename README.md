# Linda Cube — Traduzione italiana

Patch di traduzione in italiano di **Linda³ (Linda Cube)** per PC Engine Super CD-ROM²
(Alfa System / NEC, 1995), il gioco di ruolo di fantascienza uscito solo in Giappone in cui il ranger
Ken deve salvare coppie di animali su un'Arca prima che una cometa distrugga il pianeta Neo Kenya.
Traduzione fatta direttamente dal testo giapponese. ©2026 Segata Kenshiro Italian Translation.

**Versione 1.14.** La patch si scarica dalla pagina [Releases](../../releases)
oppure dalla cartella [`patch`](patch).

| | | |
|---|---|---|
| ![Cartello](immagini/1-cartello.png) | ![Terreno](immagini/2-terreno.png) | ![Battaglia](immagini/3-battaglia.png) |
| ![Stato](immagini/4-stato.png) | ![Sottotitoli](immagini/5-sottotitoli.png) | ![Titoli di coda](immagini/6-titoli.png) |
| ![Canzoni](immagini/7-canzoni.png) | | |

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
| Italiana risultante | `3b36b337b8c861a1df744ba1d528982202a4c891` |

La patch funziona anche su un altro dump che differisce dal Redump solo nel primo secondo del pregap
(SHA-1 `a0b3667691a437e96b844c632a156e2a788a66c9`, risultato `53b9ec2416ec2cd5b3dcdfaf061be687c81d47c5`).
Il gioco non è incluso e non lo sarà mai.

## Come applicare

```
xdelta3 -d -s "Linda 3 (Japan) (Rev 2) (Track 02).bin" "Linda 3 (Japan) (Rev 2) (Track 02) [Italian Translation Patch v1.14 Segata Kenshiro].xdelta" "Track 02 ITA.bin"
```

Poi sostituisci la traccia 02 nel `.cue` con il file nuovo (o rinominalo come l'originale, tenendo una
copia). Con Delta Patcher: file originale = traccia 02, patch = il file `.xdelta`, "Apply patch".

## Cosa è tradotto

- I dialoghi di tutte le scene.
- Menu, schermate di battaglia, nomi di oggetti, animali, equipaggiamenti e abilità.
- Cartelli dei luoghi.
- Sottotitoli italiani in tutti i tredici filmati parlati, compreso il dialogo dei bambini sull'altalena
  (traccia audio del CD) e le battute di Linda nella scena del bacio, diverse secondo lo scenario.
- Le tre canzoni dei finali (la ninna nanna, «Linda» e «Try Again»), sottotitolate a tempo.
- I titoli di coda, con i nomi di chi ha fatto il gioco in lettere latine.

## Cosa resta in giapponese

- Il parlato e il canto (sono audio): sono sottotitolati.
- Pochi nomi nei titoli di coda di cui non si è trovata una lettura sicura: restano nei caratteri originali.
- La breve ninna nanna che Angela canta a Ozport: suona sulla mappa, non in un filmato, e non ha un posto
  dove scrivere un testo a tempo (spiegato nel LEGGIMI). La stessa canzone, intera, è sottotitolata nel finale 1.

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
