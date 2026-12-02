# Linda Cube — Traduzione italiana

Patch di traduzione in italiano di **Linda³ (Linda Cube)** per PC Engine Super CD-ROM² (Alfa System / NEC,
1995), il gioco di ruolo di fantascienza uscito solo in Giappone.

Fra otto anni una cometa distruggerà il pianeta Neo Kenya: il giovane ranger Ken, insieme a Linda, deve
catturare una coppia di ogni specie animale e portarla sull'Arca prima della fine. Tre scenari diversi,
tre finali, ognuno con la sua canzone.

Traduzione fatta direttamente dal testo giapponese. ©2026 Segata Kenshiro Italian Translation.

> ℹ️ **v1.16: corretti i difetti segnalati nella versione di prova.** Revisione completa del testo, recuperate
> circa 700 frasi che restavano in giapponese o uscivano come caratteri senza senso (fra cui il discorso del Capo),
> ruoli dello staff nell'introduzione in italiano, riquadri delle scelte e finestre dei menu misurati sull'italiano.
> Provata in emulazione; la prova su console vera è in corso: segnalazioni benvenute nelle [Issues](../../issues).

**Versione 1.16 — 2 dicembre 2026.** La patch si scarica dalla pagina [Releases](../../releases)
oppure dalla cartella [`patch`](patch).

| | | |
|---|---|---|
| ![Titolo](immagini/0-titolo.png) | ![Cartello](immagini/1-cartello.png) | ![Terreno](immagini/2-terreno.png) |
| ![Battaglia](immagini/3-battaglia.png) | ![Stato](immagini/4-stato.png) | ![Sottotitoli](immagini/5-sottotitoli.png) |
| ![Canzoni](immagini/7-canzoni.png) | ![Titoli di coda](immagini/6-titoli.png) | |

## Cosa serve

Il disco giapponese **Rev 2** in formato bin/cue diviso in tracce, come il set Redump. La patch si
applica solo alla **traccia 02** (la traccia dati):

| | |
|---|---|
| Dimensione | 212.830.128 byte |
| CRC32 | `EBEB5E89` |
| MD5 | `E0DBD6AD713D3937D91ECB67D2054996` |
| SHA-1 | `3296A4DB58A92A60DFBD35FC99A8C1943DB995E1` |

Se hai un'immagine con un solo `.bin`, prima va divisa in tracce (per esempio con `binmerge -s`).
La patch funziona anche su un altro dump che differisce da questo solo nel primo secondo del pregap
(SHA-1 `A0B3667691A437E96B844C632A156E2A788A66C9`).

Serve anche la System Card 3.0: su console vera, o in un emulatore che la usa (Mesen, Mednafen con
`syscard3.pce`). Il disco non è incluso e non lo sarà mai.

## Come applicare

1. Applica il file `.xdelta` alla traccia 02 con un programma per patch xdelta (Delta Patcher, oppure da
   riga di comando `xdelta3 -d -s "...(Track 02).bin" patch.xdelta "Track 02 ITA.bin"`).
2. Il risultato è la nuova traccia 02:

| | |
|---|---|
| Dimensione | 212.830.128 byte |
| CRC32 | `EEA705BB` |
| MD5 | `AC5B5D0ABDD60B45BC3C12BA08AA0078` |
| SHA-1 | `24E6D237CCBE3D94DEECEF1088431370AC75B3B8` |

3. Nel `.cue` sostituisci la traccia 02 con il file nuovo, oppure rinominalo come l'originale tenendo
   una copia. Tutte le altre tracce restano come sono.

## Cosa è tradotto

- I dialoghi di tutte le scene, compresi il discorso del Capo e i cartelli dei luoghi (allargati per l'italiano).
- L'introduzione, con i ruoli e i nomi dello staff.
- Menu, schermate di battaglia, nomi di oggetti, animali, equipaggiamenti e abilità.
- La griglia per scrivere il nome della figlia, con le lettere latine.
- **Sottotitoli** in tutti i tredici filmati parlati, compreso il dialogo dei bambini sull'altalena
  (che è una traccia audio del CD) e le battute di Linda nella scena del bacio, diverse per ogni scenario.
  I filmati restano intatti: un piccolo programma aggiunto al gioco scrive i sottotitoli sopra le immagini.
- Le **tre canzoni dei finali** — la ninna nanna, «Linda» e «Try Again» — sottotitolate a tempo di musica.
- I **titoli di coda**, con i nomi di chi ha fatto il gioco in lettere latine.
- Sotto il titolo, i crediti della traduzione.

## Scelte di traduzione

- Regola generale: fedele nel senso, naturale nella forma.
- Alcuni nomi sono abbreviati per stare nelle finestre originali (equipaggiamenti, abilità, voci di menu).
- Titoli di coda: i nomi sono scritti nell'ordine italiano (nome, poi cognome) con la lettura verificata
  sulle fonti; i pochi di cui non si è trovata una lettura sicura restano nei caratteri originali.

## Cosa resta in giapponese

- Il parlato e il canto: il gioco è sottotitolato, non doppiato.
- La breve ninna nanna che Angela canta nel locale di Ozport: lì la canzone non fa parte di un filmato ma
  suona sulla mappa, mentre ti muovi, e il gioco non ha un posto dove scrivere un testo a tempo.
  La stessa canzone, intera, è sottotitolata nel finale 1.

## Note tecniche

- Le modifiche sono solo dati e codice 6280 ordinario, senza trucchi da emulatore, e il disco resta
  della stessa grandezza: va su un CD masterizzato letto da una System Card 3.0 o da un Super CD-ROM² / Duo.
- Provata nell'emulatore Mesen 2: tutti i filmati sottotitolati e i titoli di coda sono stati controllati
  a schermo, riga per riga, con le foto dell'emulatore; nel disco finale nessuna scena ha più frasi giapponesi rimaste. Non è ancora stata provata su console vera: segnalazioni benvenute
  nelle [Issues](../../issues).
- Il menu di debug del gioco resta spento come nell'originale.
- **Scena d'apertura (la casa di Ken):** il testo italiano non entrava nello spazio che il gioco tiene in
  memoria per quella scena, già pieno fino all'ultimo byte. Una parte delle battute resta quindi sul disco e un
  piccolo caricatore aggiunto al gioco la legge dal CD solo quando serve: lì può esserci un attimo di
  caricamento in più (se stesse suonando una musica dal CD, si fermerebbe per circa 3 secondi e ripartirebbe;
  nelle stanze interessate, nelle prove, la musica non è del CD). Dettagli nel `LEGGIMI.txt`.
- Il carattere del gioco non ha Ì Ò Ù maiuscole: dove servono si scrive PIU', MORI'.
- Dello stesso autore: [hokuto5-ita-patch](https://github.com/SegataKenshiro/hokuto5-ita-patch)
  (Hokuto no Ken 5, Super Famicom), [hokuto4-ita-patch](https://github.com/SegataKenshiro/hokuto4-ita-patch)
  (Hokuto no Ken 4, Famicom), [segata-ita-patch](https://github.com/SegataKenshiro/segata-ita-patch)
  (Segata Sanshiro Shinken Yugi, Saturn), [nadia-ita-patch](https://github.com/SegataKenshiro/nadia-ita-patch)
  (Fushigi no Umi no Nadia, Mega Drive).

## Crediti

©2026 Segata Kenshiro Italian Translation

I sottotitoli della ninna nanna e di «Linda» sono tradotti dalla versione inglese dei fan di
[Eight Mansions](https://github.com/Eight-Mansions/linda-cubed-again).

Opera amatoriale gratuita, non affiliata ad Alfa System, NEC né ai titolari dei diritti di Linda³.

---

**English:** Italian translation patch for Linda³ / Linda Cube (PC Engine Super CD-ROM², 1995): full text,
subtitles in all thirteen voiced cutscenes, the three ending songs and the end credits.
Apply the xdelta patch to Track 02 of the Japanese Rev 2 disc (Redump, CRC32 `EBEB5E89`).
