# Regole fisse di Prime pagine Spalluto

Valgono sempre, a ogni versione, senza che Stefano debba ricordarle.

## Ricerca e aggiornamento
- L'app cerca da sola: riviste principali e preferite ogni 6 ore su tutte le fonti, siti imparati ogni 12 ore, tutte le altre ogni giorno. Il calendario delle uscite non ferma mai le ricerche (i mensili escono settimane prima della data di copertina).
- Quando una fonte non ha il numero nuovo, si cercano tutte le altre.
- Nessun periodico viene mai eliminato; tutte le riviste della lista sempre presenti.
- Giornalone ha la priorità, ma vince il numero più recente.
- I quotidiani non si prendono mai da Readly (le riviste sì).
- Niente gossip e niente TV.
- Le testate chiuse restano nella lista, segnate «chiuse», senza allarmi.

## Velocità e stabilità
- Nessuna testata tiene fermo il giro per più di 30 secondi; chi sfora due volte va in coda, in sottofondo.
- La barra di caricamento si chiude sempre a fine giro.
- App leggera: a riposo CPU vicino a zero; i lavori pesanti in sottofondo e mai insieme.

## Satira e vignette
- Si rinnovano da sole ogni ora (vignetta più vecchia di 3 ore = si riscarica). Solo vignette, niente prime pagine.

## Copertine
- Tra due copertine uguali da fonti diverse si mostra sempre la più leggibile; le altre restano in archivio.
- Solo le copertine piccole (sotto 700 px) vengono migliorate; l'originale resta.
- Rivista trovata dopo il giorno d'uscita: va tra le uscite del giorno in cui arriva, con l'etichetta «uscita ieri».
- I dati non si sovrascrivono mai: i file scartati vanno da parte, non si cancellano.

## Vignette
- Le vignette si prendono dalle pagine o dai feed degli autori (es. Natangelo, Mauro Biani), saltando presentazioni, foto e video.
- Le schede delle copertine usano miniature leggere; la copertina intera solo quando si apre.

## Editoriali
- Ogni testo mostra testata, nazionalità e lingua; si raggruppano per nazionalità, lingua o testata.

## Uscite editoriali
- Novità e prossime uscite dei principali editori italiani (IBS) e internazionali (Blackwell's), una volta al giorno, per ultime: mai durante un giro di giornali o riviste, una pagina alla volta. Fumetti e graphic novel anche dai negozi, blog e feed RSS degli editori.
- Divise per categoria e nazionalità dell'editore; esclusi romanzi rosa, erotici e libri umoristici o demenziali.
- Finestra grande per ogni libro: copertina, «In breve», sinossi completa, note sull'autore (scheda o Wikipedia).
- L'archivio dei libri cresce e non si sovrascrive mai.
- Graphic novel e fumetti hanno la priorità nei controlli (editori di fumetti per primi) e una vetrina propria; l'ordine delle categorie, quelle nascoste e la posizione della vetrina li decide Stefano (pulsante «Ordina categorie»). Nelle ultime uscite i fumetti sono al massimo 8.
- Le ultime uscite sono sempre in evidenza in cima alla pagina, con l'etichetta «uscito oggi / ieri / N giorni fa / questa settimana».
- Gli editori che IBS non tiene si leggono dai loro siti (pagina Novità, negozio online); le copertine segnaposto («Copertina in arrivo») non si usano mai.

## Consegna
- Ogni versione: numero nuovo, Novità aggiornate, installer pubblicato qui (si installa da solo alla chiusura). Correzioni alle fonti in `fonti.json`.
- Finestre che stanno nello schermo, con barre di scorrimento; suggerimenti leggibili. Dettagli ovvi sistemati senza chiedere.
- Mai toccare il file .env.

## Copertine senza data (dalla 2.28)
- Le fonti che non danno la data del numero (Coverjunkie, siti, negozi) passano dalla data stampata in copertina: se è più vecchia del numero che c'è già, la copertina si scarta.
- Una fonte non può prendere un'altra testata con lo stesso nome (paese fra parentesi) né la prima pagina del quotidiano al posto dell'inserto.
- Le correzioni alle singole fonti vanno in fonti.json (l'app lo rilegge ogni ora): niente versione nuova per una fonte sola.
- Ogni numero passa dalla prima fila dell'Edicola: ci restano le uscite di oggi e tutto ciò che è arrivato da quando Stefano ha guardato l'ultima volta. Ciò che ha già visto non ricompare (quello di ieri resta sotto «Ieri»).
- Un numero arrivato prima della data stampata compare solo il giorno in cui arriva. Un numero arretrato (della stessa testata c'è già un numero più recente) resta in archivio ma non va tra le uscite.
- Stesso numero da fonti diverse = un numero solo (impronta dell'immagine); vale la data stampata in copertina, anche quando la fonte dà la data della settimana prima.
- Le immagini finte (segnaposto, «immagine su …») non valgono mai come prima pagina o copertina: si scartano e si passa alle altre fonti, senza aggirare i blocchi dei siti.
- Se un sito respinge i programmi (403, Cloudflare, verifica anti-robot) non si aggira: si segna in «Stato delle fonti» e si passa alle altre fonti.
- Tra il 15 dicembre e il 10 gennaio i settimanali con numero doppio non sono «in ritardo» finché non saltano due uscite.
- Ogni numero passa dalla fila «Oggi» una volta e una sola: resta lì finché la sua copertina non è stata davvero sullo schermo (ogni copertina per conto suo, non la fila intera); vista oggi resta fino a sera, poi non torna. Numeri vecchi (usciti più di 21 giorni fa, anche se una fonte li mette in vendita solo ora) e arretrati non passano mai dalla fila. Lo stesso numero arrivato da due fonti conta una volta sola.
- Newsletter degli editori: la casella dedicata si apre solo in lettura (niente cancellazioni, spostamenti, segna-come-letto, invii); la password per le app resta sul PC cifrata, mai nel codice o su GitHub; una mail alla volta, ogni 3 ore, mai insieme ai giri pesanti.
- Un giro delle Uscite editoriali interrotto (app chiusa) riprende da dove si era fermato al prossimo avvio, non da capo.
- Le riviste chiuse non si cercano su nessuna fonte, Giornalone compreso; nel rapporto compaiono solo nella sezione «Chiuse».
- Fila «Oggi»: una copertina identica (stessa immagine) a una già vista conta come vista, qualunque sia la fonte o la data; un numero con data di più di 21 giorni fa non ci passa mai.
- Visualizzatore: mai tenere in memoria più di una pagina a piena risoluzione; HD solo se si resta sulla pagina; niente effetti pesanti (sfocature) nelle animazioni.
- Download da GitHub (giro alle 6 del mattino, ora italiana): l'archivio GitHub con copertine e prime pagine (primepagine-notte) resta sempre privato; il token dell'app è di sola lettura e resta sul PC cifrato; i pacchetti si importano senza sovrascrivere nulla (le copertine passano da edSaveCover).
- Il rapporto comprende sempre il giro notturno su GitHub (pacchetto, import, fonti respinte, cosa manca di notte e perché): i problemi si correggono anche dal lato GitHub.
- Con il download notturno attivo, all'avvio si prende prima il pacchetto della notte e poi si fa il giro: il PC non riscarica né ricontrolla quello che la notte ha già portato (restano i tempi di ricontrollo di sempre).
- L'app si apre solo quando la apre Stefano: mai da sola per aggiornamenti o avvii di Windows (con l'avvio automatico spento, un avvio nascosto si chiude subito e le voci di avvio vecchie si cancellano). Gli aggiornamenti si installano in silenzio alla chiusura senza riaprirla; solo «Installa ora» riapre.
