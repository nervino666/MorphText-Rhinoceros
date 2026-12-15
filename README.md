# MorphText per Rhinoceros

Scritte 3D con **effetto morphing** per Rhinoceros: un oggetto solo che, guardato da lati
diversi, mostra parole diverse.

- il **Testo 1** si legge dalla vista **Frontale**;
- il **Testo 2** si legge dalla vista **Destra**;
- il **Testo 3**, facoltativo, si legge dalla vista **Superiore**.

La scritta poggia su una base raccordata ed è pronta per la stampa 3D: come solido unico
oppure con le lettere separate, da incastrare nella base.

Autore: Nervino666 · Licenza: [Apache 2.0](LICENSE) · Compatibile con **Rhino 8 e 9** per Windows.
Esiste anche la versione per SolidCraft: [MorphText-SolidCraft](https://github.com/Nervino666/MorphText-SolidCraft).

![Scritta morphing PROVA / GIOCO](immagini/morphtext-iso.png)

| Vista Frontale | Vista Destra |
|---|---|
| ![Dal fronte si legge PROVA](immagini/morphtext-fronte.png) | ![Da destra si legge GIOCO](immagini/morphtext-destra.png) |

*Lo stesso oggetto: dal fronte si legge PROVA, da destra GIOCO.*

---

## Installazione (con il file .bat)

### 1. Scarica

Apri la pagina **[Releases](../../releases)** e scarica il file `MorphText-<versione>.zip`
dell'ultima versione. In alternativa scarica i due file direttamente da questa pagina. Lo zip
contiene:

| File | Cos'è |
|---|---|
| `MorphText-<versione>.yak` | Il pacchetto del plug-in. |
| `Installa_MorphText.bat` | Il programma che lo installa in Rhino. |

Estrai lo zip in una cartella qualsiasi: i due file devono restare **nella stessa cartella**.

### 2. Installa

1. **Salva il lavoro aperto in Rhino.** L'installazione chiude Rhino se è aperto, perché un
   plug-in non si può aggiornare mentre è in uso. Se ci sono file non salvati, Rhino chiede se
   salvarli.
2. **Esegui `Installa_MorphText.bat` come amministratore**: clic **con il tasto destro** sul file
   e scegli **Esegui come amministratore**. Un doppio clic normale può non bastare: senza i
   permessi di amministratore Windows non lascia chiudere un Rhino avviato come amministratore e
   può impedire di scrivere nelle cartelle di Rhino.
3. Se Windows mostra l'avviso "Windows ha protetto il PC", premi **Ulteriori informazioni ›
   Esegui comunque**. Il file è uno script di testo leggibile con il Blocco note.
4. Se sul computer ci sono più versioni di Rhino, il programma le elenca e chiede quale usare:
   scrivi il numero e premi Invio.
5. Alla fine compare **"Installazione completata"**: premi un tasto per chiudere la finestra.

Che cosa fa il file .bat:

- trova il pacchetto `.yak` più recente nella sua cartella;
- cerca tutte le installazioni di Rhino (registro di Windows e cartelle abituali);
- rimuove le versioni precedenti di MorphText e installa la nuova con **Yak**, il gestore dei
  pacchetti di Rhino;
- crea l'avviatore, il menu e la barra degli strumenti **MorphText**.

Se Rhino è installato in una cartella insolita e non viene trovato, avvia il file da un prompt dei
comandi **aperto come amministratore**, indicando la cartella `System` di Rhino:

```bat
Installa_MorphText.bat "D:\Programmi\Rhino 8\System"
```

### 3. Primo avvio

Apri Rhino. Al primo avvio MorphText controlla l'installazione e mostra un riepilogo; da quel
momento sono disponibili:

- i comandi **`MorphText`** e **`ScrittaMorphing`** (scrivili nella riga di comando di Rhino);
- il menu e la barra degli strumenti **MorphText**.

### Aggiornamento online

MorphText si aggiorna da solo da questa pagina GitHub:

- **Controllo automatico:** una volta al giorno, all'avvio del comando, MorphText controlla se
  qui è stata pubblicata una versione più recente. Se c'è, chiede se installarla. Senza
  connessione il controllo viene saltato in silenzio.
- **Controllo manuale:** il pulsante **Aggiorna** nella finestra di MorphText fa lo stesso
  controllo subito.

Se accetti, MorphText scarica il pacchetto `.yak` dell'ultima release, lo installa con Yak e
riapre la finestra con la nuova versione, senza chiudere Rhino.

Il controllo legge solo la pagina pubblica delle release di questo progetto
(`api.github.com/repos/Nervino666/MorphText-Rhinoceros/releases/latest`) e non invia dati personali.

Se l'aggiornamento online non riesce, ad esempio per un firewall aziendale, scarica la nuova
versione dalla pagina **Releases** e ripeti l'installazione con il file `.bat` (tasto destro ›
**Esegui come amministratore**): le versioni
precedenti vengono rimosse da sole.

### Disinstallare

In Rhino apri **Strumenti › Package Manager**, cerca *MorphText* e premi **Disinstalla**.

---

## Come si usa

Avvia il comando `MorphText`: si apre la finestra dei parametri. Si può lasciare aperta mentre si
lavora in Rhino.

1. Scrivi i testi: **Testo 1** (vista Frontale) e **Testo 2** (vista Destra), e se vuoi il
   **Testo 3** (vista Superiore).
2. Scegli **font** e misure.
3. Premi **Anteprima** per vedere il risultato in blu, poi cambia i valori e ripremi finché va bene.
   Una **barra di avanzamento con la percentuale** mostra a che punto è il calcolo (forme delle
   lettere, intersezioni, base, incastri).
4. Premi **OK** per creare il modello: lettere e base finiscono nei layer *MorphText_Lettere* e
   *MorphText_Base*, raggruppate.
5. Controlla dalle viste **Frontale**, **Destra** e, se hai usato il Testo 3, **Superiore**.
6. Esporta in **STL** o **3MF** per la stampa.

### Testi

| Campo | Significato |
|---|---|
| Testo 1, 2, 3 | Le parole lette dalle tre viste. Gli spazi separano le parole. |
| Font | Uno dei font installati con Windows: sempre presenti e compatibili. |
| Grassetto, Corsivo | Lo stile del font. Il grassetto dà lettere più robuste. |

### Lettere

| Campo | Significato |
|---|---|
| Altezza lettere | Altezza della H maiuscola, in mm. |
| Spazio tra le lettere | Distanza fra una lettera e la successiva, in mm. |
| Ingrossa tratto | Allarga il tratto di ogni lettera di questi mm per lato, mentre i fori si stringono. Con tre testi aiuta molto. |
| Tutto maiuscolo | Lettere alte uguali: nessuna viene tagliata da una lettera più bassa. Consigliato. |
| Stessa altezza per tutte le lettere | Stira in verticale minuscole e lettere tonde fino all'altezza della H. |
| Collega puntini e accenti | Aggiunge un ponticello sottile fra il puntino (i, j), l'accento o il punto (! ?) e il corpo della lettera, così la lettera dell'altra vista resta completa. |

### Base di appoggio

| Campo | Significato |
|---|---|
| Forma della base | Rettangolo lungo la scritta, rettangolo dritto con i lati paralleli agli assi X e Y, oppure base che segue le lettere. |
| Spessore base | In mm; 0 = nessuna base. |
| Margine | Spazio fra le lettere e il bordo della base. |
| Raggio raccordo | Arrotondamento degli angoli della base. |
| Unisci in un solido | Lettere e base diventano un solo solido, pronto per l'STL. |

### Stampa separata e assemblaggio

Con **Lettere separate dalla base** ogni lettera è un pezzo a sé, con sotto un **tenone**, e la base
ha gli **incavi** corrispondenti: si stampano separatamente e poi si incastrano. Così ogni
lettera si stampa nella posizione migliore, anche con colori diversi dalla base.

![Lettere separate con tenone e base con gli incavi](immagini/morphtext-incastri.png)

| Campo | Significato |
|---|---|
| Profondità dell'incastro | Altezza del tenone, in mm. La base deve restare chiusa sotto l'incavo per almeno 0,6 mm: con 3 mm di base l'incastro arriva al massimo a 2,4 mm. |
| Gioco dell'incastro | Aria per lato fra tenone e incavo. 0,2 mm va bene per la maggior parte delle stampanti FDM; aumentalo se l'incastro è troppo duro. |

### Consigli

- I font **bastoni in grassetto**, come Arial, Arial Black o Impact, danno il risultato migliore.
- Testi di **lunghezza diversa** vanno bene: le lettere del testo più corto vengono ripetute e
  sovrapposte, così da quella vista si legge una lettera sola.
- Con **tre testi** usa parole con lo stesso numero di lettere e un po' di *Ingrossa tratto*,
  altrimenti l'intersezione delle tre lettere lascia poco materiale e le lettere si spezzano.
- Con **tre testi** le lettere **strette** (I, J, 1, !) tagliano le lettere delle altre viste nella
  stessa posizione: per esempio dall'alto una E sopra la I di un'altra parola diventa una lineetta.
  MorphText lo segnala; usa il font **Courier New**, la cui I ha le grazie larghe, oppure cambia
  parola.

| Tre testi: SOLE / MARE / LUNA | Vista Superiore: LUNA |
|---|---|
| ![Tre testi con tratto ingrossato](immagini/morphtext-tre-testi.png) | ![Dall'alto si legge LUNA](immagini/morphtext-tre-testi-sopra.png) |
- Se un'intersezione non riesce, i pezzi finiscono nel layer rosso *MorphText_Errori*: prova un
  altro font, il grassetto o *Ingrossa tratto*.

---

## Come funziona

Per ogni posizione la lettera del Testo 1 viene estrusa lungo Y, quella del Testo 2 lungo X e
quella del Testo 3 lungo Z; le estrusioni vengono poi intersecate. Le posizioni sono disposte in
diagonale, così da ogni vista le lettere non si coprono a vicenda.

## Licenza

Apache License 2.0: vedi [LICENSE](LICENSE). Puoi usare e ridistribuire MorphText, anche per
scopi commerciali, mantenendo l'avviso di copyright e la licenza.

Le immagini mostrano modelli di esempio generati con MorphText.
