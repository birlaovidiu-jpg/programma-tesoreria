# HANDOFF · Tesoreria chiese (programma-tesoreria)

Ultimo aggiornamento: 27 dicembre 2026 · Versione 16.22

## Il progetto
App web a file unico (`index.html` + `sw.js`) per la tesoreria della chiesa. Usata soprattutto su iPad
(Safari / icona Home). Dati nel browser (state/persist), nessun server. Ricevute, casse, contributo
mensile, rapporti al Campo, analisi.

## Fatto in questa sessione (v16.1)
1. **Finestra ricevuta piccola dopo il salvataggio (iPad)**: salvando, il campo col fuoco spariva con
   la finestra e Safari non mandava `focusout`, quindi `--vvh` restava quella della tastiera.
   - `closeModal()` ora fa `blur()` del campo e chiama `rimisuraSchermo()`.
   - Nel blocco `visualViewport` (cerca «QUANTO SCHERMO RESTA SOPRA LA TASTIERA») `misura()` usa
     tutto lo schermo se nessun campo di testo ha il fuoco; in più rimisura ogni 300 ms finché c'è
     una `.modal.show`.
2. **Importo automatico sulle righe del Contributo (solo Entrata)**: nuova `compilaImporto(riga)`
   = `rate()` (quota in ✅ Contributo) × mesi scelti × persone (intestatario + «+Nome» nella
   descrizione, via `personeContributo`). Si ricalcola a: scelta cassa (`syncLine`), cambio mesi
   (`giraMese`, `svuotaMesi`), scrittura descrizione, cambio nome (`rinfrescaMesi`).
   Non sovrascrive cifre digitate a mano (`dataset.auto`) né ricevute già registrate riaperte.
   Test: 1 mese=25, 4 mesi=100, 4 mesi + «+lili»=200.
3. Versione portata a 16.1.

## v16.2 · Scansione documenti
- Qualità massima: `SCAN_LATO` 4400, `SCAN_QUALITA` .97, fotocamera ideal 4096x3072, scatto fino a 5200 px;
  dove c'è `ImageCapture` (Chrome/Android) si usa la foto vera, su iPad il fotogramma video.
- Default **Colore** (primo pulsante); «Grigi» e «Bianco e nero» restano.
- Ombre: in `scanRifinisci` stima della luce più fine (110 px, max r3 + due sfocature).
- Inquadratura: `scanTrovaQuad` a 900 px (live 320) e **seconda soglia** per il foglio in ombra
  (gruppo neutro, 1.8x più chiaro del tavolo) così l'ombra non taglia il foglio. Test sintetico: angoli esatti.
- Non provato su iPad reale.

## v16.3 · Sezione Contributo
- Tolta la scritta di spiegazione sulla colonna Esente.
- Anno, quota, ricerca e i totali (`#cTotals`) sono in un unico riquadro compatto; i totali su una riga che va a capo.
- Tabella: righe più basse, padding ridotto, altezza = tutto lo schermo (`calc(100dvh - 235px)`),
  tutte le colonne (anche Totale ed Esente) entrano a 820 px. Prima 13 righe visibili su iPad, ora 17.
- CSS tutto sotto `#contrib` (cerca «CONTRIBUTO · spazio al massimo per le righe»).

## v16.4 · Contributo ancora più compatto
- Titolo + pulsanti (Presentazione, PDF, Condividi) sulla stessa riga, attaccati alla barra blu
  (`#contrib{margin-top:calc(var(--pad)*-1 + 6px)}`; sottotitolo nascosto).
- Riga 1: anno · quota · cerca. Riga 2: sei **riquadri** per i numeri (3+3 su telefono).
- Tabella: 19 righe visibili su iPad (prima 13). Tutto il CSS sotto `#contrib`.

## Da sapere
- La cassa «Sede» o «Contributo…» è riconosciuta da `cassaContributoNome`/`cassaContributo`.
- Nessun HANDOFF precedente nel repo. La sessione non ha potuto verificare su un vero iPad con tastiera:
  **da provare** (salva una ricevuta con tastiera aperta e controlla che la finestra si riallunghi).
- `sw.js` cache `tesoreria-v2`: invariata.

## Prossimi passi / domande aperte
- Provare su iPad i punti 1 e 2.
- Quota diversa per ospiti/esenti? Ora ogni persona paga la quota piena.

## v16.14 · Finestra della ricevuta: fondo grigio, campi bianchi (4 dicembre 2026)
Richiesta di Ovidiu: nel modulo della ricevuta (entrata e uscita) i campi devono risaltare.
- Solo CSS, tutto sotto `#mReceipt` (cerca «FONDO GRIGIO, CAMPI BIANCHI»), subito dopo le regole
  `.sheet-head.rec-in/.rec-out`. Le altre finestre non cambiano.
- Corpo `#dde2e9`; righe del dettaglio `#f6f8fb` con bordo `#c4cdd8`; caselle bianche, bordo 1.5px
  `#a9b5c4` e ombra interna; al passaggio del dito/mouse bordo più scuro; **in scrittura alone blu**.
- Sola lettura (numero automatico) grigio `#d3d9e1` senza bordo; righe bloccate (`.lockrow`) spente come prima.
- Trappola: i selettori con `:not(...)` alzano la specificità — la regola `:focus` e `[readonly]`
  devono avere la stessa catena di `:not`, se no non vincono (era successo nella prima prova).
- `VERSIONE` 16.14, `NOVITA` riscritta. `sw.js` invariato.
- Provato nel browser del Mac (entrata e uscita); **non ancora sull'iPad**.
- Nota: in questa sessione i file sul Desktop erano solo in iCloud (disco quasi pieno, download
  impossibile): il lavoro è partito dalla copia su GitHub (identica a v16.13 locale, 7.615.430 byte).

## v16.15 · Ricevuta: più spazio alle righe (4 dicembre 2026)
Richiesta di Ovidiu: nome contribuente/fornitore sulla stessa riga della data, ordine **nome – data – numero**;
più spazio alle righe; campi in basso più stretti; i tre pulsanti in fondo restano dove sono ma
**centrati in verticale nella barra bianca** (prima attaccati al grigio).
- HTML: in `#mReceipt` il primo `.grid` ora è `.grid.rtesta` con `.rnome` (contiene `#rName`, la tendina
  `.ndrop` e `#rNameLab`), `.rdata`, `.rnum`. Gli id non sono cambiati. Il grid di note/allegati è `.grid.rbasso`.
- CSS: blocco «PIU' SPAZIO ALLE RIGHE (v16.15)» subito dopo quello v16.14. Colonne `1fr 158px 214px`
  (a 214 px la scritta «Numero ricevuta · automatico» entra intera). Sotto 640 px: nome sopra, data+numero sotto.
- Note 46 px di altezza, pulsanti allegati 36 px, spiegazione allegati 11 px; margini ridotti.
- `.sheet-foot` della ricevuta: imbottitura 8 px sopra e sotto (+ bordo di sicurezza solo se `--giu`).
- Provato nel browser del Mac (largo e telefono); **non ancora sull'iPad**.

## v16.16 · Data larga come il numero (4 dicembre 2026)
- `#mReceipt .grid.rtesta` ora `minmax(0,1fr) 214px 214px`: Data e Numero uguali, il nome si stringe
  di conseguenza (su schermo da 800 px: nome 534, data 214, numero 214). Telefono invariato.

## Portato anche in campo (V4.15) e sdarm-conf (v2.15) · 4 dicembre 2026
Stessi blocchi CSS e stessa riga nome-data-numero; la regola della barra dei pulsanti
(`#mReceipt .sheet-foot`) non serve là, perché la ricevuta non è a tutta altezza.

## v16.17 · Note che si allungano (anche campo V4.16, sdarm-conf v2.16) (4 dicembre 2026)
- `#rNotes` ha `rows="1"` (senza, con `height:auto` la casella vuota misura due righe) e `oninput="allungaNote()"`.
- `allungaNote()` sta subito prima di `openReceipt`: altezza = max(46, scrollHeight+3); si chiama anche
  subito dopo `$('mReceipt').classList.add('show')`, per le note già scritte.
- CSS: `#mReceipt #rNotes` con `overflow:hidden;resize:none`.
- Provato nel browser del Mac: vuota 46 px, quattro righe 114 px, svuotata torna 46. Non ancora su iPad.

## v16.18 · Pagina Ricevute · filtri con più contrasto (4 dicembre 2026)
- Il primo `.card` di `#receipts` ora è `.card.filtri`. Blocco CSS «PAGINA RICEVUTE · RIQUADRO DEI FILTRI CON
  PIU' CONTRASTO», subito prima di quello della finestra ricevuta: fondo `#dde2e9`, caselle bianche bordo
  1.5px `#a9b5c4`, alone blu in scrittura, `.seg` `#c5cdd8`, pillole con bordo marcato (l'attiva resta nera),
  riquadri Dal/Al con bordo marcato e alone blu (`:focus-within`). `.filtro-on` invariato (ha `!important`).
- Uguale anche in campo V4.17 e sdarm-conf v2.17. Provato nel browser del Mac. Non ancora su iPad.

## v16.19 · Altre sezioni · pagina grigia, pulsanti bianchi bordati (6 dicembre 2026)
Richiesta di Ovidiu: Casse, Rapporti, Contributo, Anagrafiche, Dati, Archivio, Impostazioni, Beni come le Ricevute;
pulsanti bianchi con bordo grigio scuro, pagina grigia; «non toccare nient'altro».
- Solo CSS, blocco «ALTRE SEZIONI · PAGINA GRIGIA, PULSANTI E CAMPI BIANCHI» subito prima del blocco filtri Ricevute.
  Sezioni: `#funds #contrib #reports #people #assets #data #archive #settings` (campo/conf non hanno `#contrib`: innocuo).
- `.main:has(> #X.active)` fondo `#d9dee6`; `.card` `#e5e9ef` bordo `#c4cdd8`; caselle bianche bordo 1.5px `#a9b5c4`,
  alone blu; sola lettura grigie. Pulsanti senza colore (`.btn` nudo e `.btn.light`) e pillole non attive:
  bianchi, bordo 1.5px `#4f5b69`. Pulsanti colorati (green/red/blue/gold/dark/grigio/share/bordo-rosso/on) invariati.
- Home, Ricevute, Analisi, Guida e le finestre (modali) NON toccate.
- Uguale in campo V4.18 e sdarm-conf v2.18. Provato nel browser del Mac (sfondo grigio solo nelle 8 sezioni). Non ancora su iPad.

## v16.20 · Contributo: più nomi sullo schermo (6 dicembre 2026)
Richiesta di Ovidiu: togliere la scritta sotto la ricerca, abbassare il riquadro della ricerca e i riquadri dei numeri.
- HTML: tolto il `<div class="warn">` sulla colonna Esente dentro `#contrib .card`.
- CSS blocco «CONTRIBUTO · PIU' NOMI SULLO SCHERMO» (prima di «ALTRE SEZIONI»): card padding 8/12, campi 6px,
  `#cTotals` 6 colonne da 760 px, riquadri 4px/9px, cifre 14.5px; tabella `max-height:calc(100dvh - 282px)`.
- Su iPad orizzontale (1180×820): riquadro ricerca 181→71 px, numeri 79→44 px, tabella fino in fondo allo schermo.
- Solo chiese (campo e sdarm-conf non hanno la sezione Contributo). Non ancora provato su iPad vero.

## v16.21 · Analisi e Anagrafiche · più spazio, Analisi grigia (6 dicembre 2026)
Richiesta di Ovidiu: «fai lo stesso anche su analisi e anagrafiche» (come Contributo v16.20) + «analisi la pagina grigia come in altri sezioni».
- HTML tolto: `<p class="an-hint">` sotto il grafico; in `#people .anag` i 4 `<p>` di spiegazione sotto gli `<h3>` e la `.note` «Nuova scheda completa».
- CSS blocchi «ANALISI · PAGINA GRIGIA…» e «ANALISI E ANAGRAFICHE · PIU' SPAZIO…» (prima di «ALTRE SEZIONI»).
  Analisi: stessi colori delle altre sezioni (chips e `.an-catbtn` bianchi bordo `#4f5b69`); filtri, `.an-t` totali più bassi.
  Anagrafiche: card, campi, pulsanti più bassi; `.rowitem` compatte (righe piccole affiancate, pulsanti 32px):
  riga 175→72 px, elenco parte a 529 px invece di 853 (iPad 1180×820). `.ana-pari` 45px per allineare i due elenchi.
- Uguale in campo V4.19 e sdarm-conf v2.19. Provato nel browser del Mac in formato iPad. Non ancora su iPad vero.

## v16.22 · Rapporti · tendine per anno (27 dicembre 2026)
Richiesta di Ovidiu: la tendina per anno nel rapporto mensile, e una anche in basso dove ci sono tutti i rapporti, col campo Cerca più stretto.
- `#rpYear` ora è un `<select>`. Lo riempie `riempiAnnoRapporto(voluto)` (subito prima di `renderReports`): dal primo anno con
  ricevute o rapporti a quest'anno, sempre compreso l'anno scorso. **Trappola**: per cambiare anno da codice usare
  `riempiAnnoRapporto(y)`, mai `$('rpYear').value=y` (se l'anno non è in elenco la tendina resta vuota e l'anno diventa 0).
- «Rapporti inviati»: nuova `#txAnno` (150 px) accanto a `#txQ`, sulla stessa riga anche su telefono. La riempie `renderTx()` con gli
  anni dei rapporti presenti; anno e ricerca si sommano.
- Aggiunta la traduzione di «Tutti gli anni» (ro, en, es, pt), che in chiese mancava.
- Uguale in chiese v16.22, campo V4.20, sdarm-conf v2.20. Provato nel browser del Mac con rapporti finti (iPad e telefono solo come formato). Non ancora su iPad vero.
