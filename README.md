# Dimostratore guidato — Wine Production Monitor

Questa cartella contiene una **visita guidata statica**, consultabile da un browser senza installare Python, Flask o MySQL.

## Avvio locale

Aprire `index.html` nel browser. La pagina non richiede una connessione a Internet né un server applicativo.

## Come pubblicarla online

La strada più semplice è un repository GitHub separato dedicato al dimostratore (ad esempio `wine-production-demo`): copiare il contenuto della cartella `demo/` nella radice di quel repository, quindi attivare **Settings → Pages → Deploy from a branch → main / (root)**. Si otterrà un URL GitHub Pages da inserire nel README del progetto principale.

Se si preferisce conservare il dimostratore nel repository del progetto, si può mantenere questa cartella `demo/` e configurare una pubblicazione GitHub Pages dedicata tramite workflow: non pubblicare l'intera `docs/` senza controllarne il contenuto.

## Cosa mostra

- Presentazione dell'architettura e della dashboard.
- Confronto delle sessioni 72 e 73 (7 dicembre 2026) utilizzando i valori riportati nella relazione.
- Schermate documentali dell'andamento sessione 163 e delle anomalie.
- Schermate documentali Industry 5.0: monitoraggio intelligente, scorte, passaggio di consegne, Eco-Standby, confronto fra i due scenari completati, tempi per macchina e andamenti originali.
- Istruzioni di rinvio al prototipo originale con MySQL/Flask.

Le immagini provengono dalla relazione e dagli screenshot originali forniti dall'autore. I numeri non vengono calcolati in tempo reale: sono un insieme dimostrativo **statico e dichiarato**. Il dimostratore non sostituisce il prototipo e non dimostra l'esecuzione delle API o dell'algoritmo ML in questa pagina.

Il confronto delle sessioni 259 e 260 è presentato con dati aggregati, tempi per macchina, schermate originali e interpretazione dei risultati. I consumi fuori lavorazione senza Eco dei primi due giorni provengono dalla 258: la corrispondenza dei consumi totali è verificata, non quella dei singoli consumi fuori lavorazione.

## Sicurezza e privacy

Non caricare `.env`, password MySQL o esportazioni di database nella cartella demo. Il dimostratore non utilizza credenziali.


## Aggiornamento screenshot Industry 4.0 (29 dicembre 2026)

Le schermate 4.0 sono state sostituite usando gli 11 file PNG originali consegnati dall'autore, con larghezze tra 1264 e 1892 pixel. Sono state acquisite separatamente le parti prima e dopo lo scorrimento.

- In **Introduzione**, la panoramica e la scomposizione dei costi sono consultabili separatamente.
- In **Confronto 4.0**, vengono mostrati in pagina i KPI ritagliati senza ricampionare l'originale; selezionando l'immagine si apre lo screenshot completo della sessione 72/73.
- In **Andamenti**, le due immagini originali della sessione 163 documentano grafici e tabella dei giorni 14–16 dicembre 2026.
- Gli screenshot `Dettaglio163.png` mostrano gli eventi del **14 dicembre 2026**, non del 15 dicembre.
- Le altre immagini Anomalie/Stati sono esempi separati, non una conferma dei dati del 15 dicembre.
- Selezionando un'immagine, la finestra offre **Dimensione originale (100%)** e **Apri immagine originale** per consultare i numeri a risoluzione nativa.

Le schermate 5.0 non sono state modificate in questo aggiornamento. Il sito resta statico e non interroga il database.

## Aggiornamento Industry 5.0 (30 dicembre 2026)

La sezione 5.0 presenta le evidenze originali, senza ricampionare o modificare le immagini WebP:
- `monitoraggio_energetico_5_0.webp`: `image(20261228-205500).webp`, analisi e avvisi del 16 dicembre.
- `scorte_autonomia_5_0.webp`: `image(20261223-100445).webp`, scorte a sessione inattiva; autonomia non disponibile, nessun preavviso attivo documentato.
- `passaggio_consegne_5_0.webp`: `image(20261228-210729).webp`, turno 211, note dimostrative inserite a posteriori.
- `andamenti_eco_29_31.webp`: `Andamenti_29a31_2_ECO.webp`, valori della sessione Eco completa del 29–31 dicembre.

Nella versione del 30 dicembre il confronto era ancora da completare; è stato aggiornato il 31 dicembre (vedi sotto). La demo non emula il funzionamento dell'assistente o del modello di apprendimento automatico. Le immagini si aprono con l'ingrandimento o a risoluzione originale.


## Aggiornamento del 31 dicembre 2026

Il dimostratore include il confronto di tre giorni delle sessioni complete 259 (Eco) e 260 (senza Eco). Mostra consumi, energia per 1.000 conformi, scarti, costo per conforme, emissioni stimate, tempi Eco e riattivazioni per macchina. Le immagini esemplificative datate 31 dicembre sono riferite ai turni 226 e 232.

Nuove immagini originali (nomi rinominati, contenuto invariato):
- andamenti_noeco_29_31.webp: Andamenti_29a31_2_NOECO.webp;
- grafici_eco_29_31.webp: Andamenti_29a31_ECO.webp;
- grafici_noeco_29_31.webp: Andamenti_29a31_NOECO.webp;
- andamenti_258_interrotta.webp: Andamenti_29a31_2.webp;
- eco_turno_226.webp, eco_macchine_turno_226.webp: Valori_ECO!_31_MAT.webp e Valori_ECO!_Machine31_MAT.webp;
- noeco_turno_232.webp, noeco_macchine_turno_232.webp: Valori_ECO_31_MAT.webp e Valori_ECO_Machine31_MAT.webp (i file originali hanno nome ECO ma riportano modalità disabilitata).

Le quattro evidenze parziali senza Eco del 29–30 dicembre provengono dalla sessione interrotta 258. L'autore ha ripetuto la simulazione con lo stesso seme (260); i consumi totali dei due giorni coincidono. I consumi fuori lavorazione non sono stati verificati direttamente nei singoli turni della 260 e la percentuale del 15,68% viene indicata con tale riserva, documentata nel collaudo del progetto. Il confronto integrale del 31 dicembre evidenzia invece 0,654 contro 0,568 kWh fuori lavorazione. L’esempio del turno 223 della versione precedente è sostituito dalle schermate dei turni 226/232; le vecchie immagini restano nel fascicolo del collaudo.

Le schermate si aprono con l'ingrandimento o a risoluzione originale. I risultati sono documentali e simulati, non una nuova esecuzione del software. Non si dichiara un beneficio annuale effettivo.

Controlli del pacchetto aggiornato: riferimenti HTML, immagini, sintassi JavaScript e logica di navigazione, scelta sessione e zoom su DOM simulato verificati. La verifica grafica in browser reale non è stata eseguita nell’ambiente di aggiornamento (binario Chromium non disponibile).
