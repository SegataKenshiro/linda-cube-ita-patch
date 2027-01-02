# Linda Cube — Traduzione italiana

Patch di traduzione in italiano di **Linda³ (Linda Cube)** per PC Engine Super CD-ROM² (Alfa System / NEC,
1995), il gioco di ruolo di fantascienza uscito solo in Giappone.

Fra otto anni una cometa distruggerà il pianeta Neo Kenya: il giovane ranger Ken, insieme a Linda, deve
catturare una coppia di ogni specie animale e portarla sull'Arca prima della fine. Tre scenari diversi,
tre finali, ognuno con la sua canzone.

Traduzione fatta direttamente dal testo giapponese. ©2026 Segata Kenshiro Italian Translation.

> ℹ️ **v1.22: il riquadro delle scelte è largo quanto la parola su cui sta, le domande che perdevano la prima
> riga o non rispondevano ai tasti ora funzionano, l'epilogo è in italiano (era rimasto in giapponese) e tutti i
> testi sono stati riletti tre volte, due accanto al giapponese.** Elenco completo nel [LEGGIMI](patch/LEGGIMI.txt).
> Provata in emulazione (Mesen 2 e Geargrafx), non ancora su una console vera: segnalazioni benvenute nelle
> [Issues](../../issues).

**Versione 1.22 — 30 dicembre 2026.** La patch si scarica dalla pagina [Releases](../../releases)
oppure dalla cartella [`patch`](patch).

| | | |
|---|---|---|
| ![Titolo](immagini/0-titolo.png) | ![Cartello](immagini/1-cartello.png) | ![Una domanda](immagini/2-scelta.png) |
| ![Battaglia](immagini/3-battaglia.png) | ![Stato](immagini/4-stato.png) | ![Sottotitoli](immagini/5-sottotitoli.png) |
| ![Canzoni](immagini/7-canzoni.png) | ![Titoli di coda](immagini/6-titoli.png) | |

## Cosa serve

Il disco giapponese **Rev 2** in formato bin/cue diviso in tracce, come il set Redump. La patch si
applica solo alla **traccia 02** (la traccia dati) giapponese originale: sopra una traccia già tradotta con una
versione precedente si rifiuta. La traccia giusta è questa:

| | |
|---|---|
| Dimensione | 212.830.128 byte |
| CRC32 | `EBEB5E89` |
| MD5 | `E0DBD6AD713D3937D91ECB67D2054996` |
| SHA-1 | `3296A4DB58A92A60DFBD35FC99A8C1943DB995E1` |

Se hai un'immagine con un solo `.bin`, prima va divisa in tracce (per esempio con `binmerge -s`). Insieme alle
tracce esce anche un `.cue` nuovo: da lì in poi usa quello, perché il vecchio indica ancora il `.bin` unico.

La patch funziona anche su un altro dump che differisce da questo solo nel primo secondo del pregap
(SHA-1 `A0B3667691A437E96B844C632A156E2A788A66C9`).

Serve anche la System Card 3.0: su console vera, o in un emulatore che la usa (Mesen, Mednafen con
`syscard3.pce`). Il disco non è incluso e non lo sarà mai.

Per applicare la patch serve un programma: Delta Patcher (Windows, macOS, Linux) oppure xdelta3 da riga di comando.

## Come applicare

1. Applica il file `.xdelta` alla traccia 02 originale.
   - Con **Delta Patcher** usa una **copia** della traccia, perché scrive sopra al file che scegli. In
     «Original file» metti la copia, in «XDelta patch» il file `.xdelta`, poi premi «Apply patch».
   - Da riga di comando esce un file nuovo. Al posto dei primi due nomi metti quelli dei tuoi file:
     `xdelta3 -d -s "traccia 02 originale.bin" "patch.xdelta" "Track 02 ITA.bin"`
2. Il risultato (la copia, oppure il file nuovo) è la traccia 02 italiana:

   | | |
   |---|---|
   | Dimensione | 212.830.128 byte |
   | CRC32 | `D70A3546` |
   | MD5 | `F4983DB7B644419A4C001B71EADE0743` |
   | SHA-1 | `0F2AD49106A5FE0709A66ED5AA21C2D679AA52A1` |

   (Partendo dall'altro dump, la SHA-1 del risultato è `7DF6B0A34276F9377A782E4ABC1430ABE5FE5BB9`.)

3. Tieni la traccia italiana nella cartella del disco, apri il `.cue` con un editor di testo e scrivi il suo nome al
   posto di quello della traccia 02. Oppure, senza toccare il `.cue`, sposta altrove l'originale e dai il suo nome
   alla traccia italiana. Tutte le altre tracce restano come sono.

Se aggiorni da una versione precedente e usi i salvataggi istantanei dell'emulatore (savestate), quelli vecchi
possono mostrare lettere a caso: riparti da un salvataggio fatto nel gioco, che resta buono.

## Cosa è tradotto

- I dialoghi di tutte le scene, compresi il discorso del Capo e i cartelli dei luoghi (allargati per l'italiano).
- L'introduzione: i ruoli e i nomi dello staff, e la narrazione con i sottotitoli.
- Menu, schermate di battaglia, nomi di oggetti, animali, equipaggiamenti e abilità.
- La griglia per scrivere il nome della figlia, con le lettere latine.
- **Sottotitoli** in tutti i tredici filmati parlati, compreso il dialogo dei bambini sull'altalena
  (che è una traccia audio del CD) e le battute di Linda nella scena del bacio, diverse per ogni scenario.
  I filmati restano intatti: un piccolo programma aggiunto al gioco scrive i sottotitoli sopra le immagini.
- Le **tre canzoni dei finali** — la ninna nanna, «Linda» e «Try Again» — sottotitolate a tempo di musica.
- I **titoli di coda**, con i nomi di chi ha fatto il gioco in lettere latine.
- L'**epilogo**, la pagina dei complimenti per chi prende tutte e 100 le specie e la domanda sul vestito da sposa.
- Sotto il titolo, i crediti della traduzione.

## Scelte di traduzione

- Regola generale: fedele nel senso, naturale nella forma.
- Alcuni nomi sono abbreviati per stare nelle finestre originali (equipaggiamenti, abilità, voci di menu).
- Titoli di coda: i nomi sono scritti nell'ordine italiano (nome, poi cognome) con la lettura verificata
  sulle fonti; i due di cui non si è trovata una lettura sicura restano nei caratteri originali.

## Cosa resta in giapponese

- Il parlato e il canto: il gioco è sottotitolato, non doppiato.
- La breve ninna nanna che Angela canta nel locale di Ozport: lì la canzone non fa parte di un filmato ma
  suona sulla mappa, mentre ti muovi, e il gioco non ha un posto dove scrivere un testo a tempo.
  La stessa canzone, intera, è sottotitolata nel finale 1.
- Nei titoli di coda, i due nomi di cui non si è trovata una lettura sicura: restano nei caratteri giapponesi
  originali.

## Note tecniche

- Le modifiche sono solo dati e codice 6280 ordinario, senza trucchi da emulatore, e il disco resta
  della stessa grandezza. Su console vera il disco masterizzato va letto con una System Card 3.0 o con un
  Super CD-ROM² / Duo.
- Provata negli emulatori Mesen 2 e Geargrafx. Tutti i filmati sottotitolati e i titoli di coda sono stati
  controllati a schermo in Mesen 2, riga per riga, con le foto dell'emulatore. Non è ancora stata provata su
  console vera: segnalazioni benvenute nelle [Issues](../../issues).
- **Riquadro delle scelte:** nel gioco originale il riquadro tratteggiato ha una larghezza sola per tutta la domanda,
  quella della scelta più lunga in giapponese. Ora il gioco misura ogni scelta mentre la scrive, e il riquadro
  prende quella larghezza.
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

## Sostienimi

Il mio lavoro è gratis e lo resterà sempre ma, se ti va, puoi offrirmi un caffè su [Ko-fi](https://ko-fi.com/segatakenshiro)!

---

**English:** Italian translation patch for Linda³ / Linda Cube (PC Engine Super CD-ROM², 1995): full text,
subtitles in all thirteen voiced cutscenes, the three ending songs, the epilogue and the end credits.
Apply the xdelta patch to the original Track 02 of the Japanese Rev 2 disc (Redump, CRC32 `EBEB5E89`). With Delta
Patcher, work on a copy: it overwrites the file you select.
