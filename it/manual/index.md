---
title: Manuale d’uso
lang: it
---

[日本語](../../manual/) · [English](../../en/manual/) · [Deutsch](../../de/manual/) · [Français](../../fr/manual/) · [Español](../../es/manual/) · **Italiano** · [Português](../../pt/manual/)

# ReusePhotoFrame Manuale d’uso
{: id="reusephotoframe-manuale-duso"}

- Si applica a: app 0.3.1 (in sviluppo)
- Last Update: 2026-12-10
- Schermate: acquisite su un tablet Android 9 (una su un tablet Android 4.3), con la lingua del dispositivo impostata sull’italiano. Il menu della presentazione è stato acquisito su uno smartphone Android 16 in orizzontale. Colori e forme variano leggermente a seconda della versione di Android e del modello. Le foto e le cartelle mostrate («Samples», «Mountains», «Sea», «Flowers», `nas/photos`, `frame`) sono inventate per questo manuale. Nelle righe con il nome della cartella vuoto, i nomi delle cartelle del proprietario del dispositivo sono stati cancellati
- Questa è una traduzione del manuale giapponese. In caso di differenze, prevale la versione giapponese

Come usare l’app che **riutilizza come cornice digitale un tablet Android che non usi più**.
È scritto per il proprietario del dispositivo (la persona che decide dove si trovano le foto e dove viene collocato il dispositivo).

> **L’app è ancora in sviluppo e fa solo una parte di ciò che è previsto.** Per ora scegli le posizioni delle foto (le cartelle da mostrare nella presentazione; quante ne vuoi), l’ordine, la durata di visualizzazione e la transizione delle foto, e l’app mostra quelle foto e quei video come presentazione.
> Nella presentazione si possono mostrare anche foto e video delle cartelle condivise di un NAS (§4, §5).
> Il timer ferma la presentazione a orari fissi e, all’ora di inizio, accende lo schermo e la mostra di nuovo. Se il dispositivo viene acceso durante una fascia di inizio, la presentazione compare anche in quel caso (§5).
> Gli eventi di oggi (eventi e ricorrenze di Google Calendar) possono essere mostrati in alto a destra sulle foto («Eventi di oggi» nel §5).

## Indice
{: id="indice"}

1. [Dispositivi compatibili](#1-dispositivi-compatibili)
2. [Installare l’app](#2-installare-lapp)
3. [Aprire l’app e la schermata delle impostazioni](#3-aprire-lapp-e-la-schermata-delle-impostazioni)
4. [Scegliere le cartelle di foto e video](#4-scegliere-le-cartelle-di-foto-e-video)
5. [Presentazione](#5-presentazione)
6. [Risoluzione dei problemi](#6-risoluzione-dei-problemi)
7. [Foto e informazioni personali](#7-foto-e-informazioni-personali)

## 1. Dispositivi compatibili
{: id="1-dispositivi-compatibili"}

- Tablet e smartphone con **Android 4.3 o versioni successive**. Funzionano anche i dispositivi più recenti
- La versione del dispositivo si trova in «Impostazioni» → «Info telefono» (il nome varia a seconda del modello, ad esempio «Info tablet» o «Informazioni sul dispositivo») → «Versione Android»
- **Il modo di scegliere le cartelle varia un po’ a seconda della versione di Android** (§4). Fino ad Android 10, tutte le cartelle del dispositivo compaiono fin dall’inizio. Da Android 11, aggiungi prima una cartella principale con «Aggiungi cartella»
- **Le schermate seguono la lingua del dispositivo** (giapponese, inglese, tedesco, francese, spagnolo, italiano, portoghese; con qualsiasi altra lingua, inglese). La lingua si cambia nelle «Impostazioni» del dispositivo

### Foto e video che la presentazione può mostrare
{: id="foto-e-video-che-la-presentazione-può-mostrare"}

| Tipo | Formati dei file |
|---|---|
| Foto | jpg, jpeg, png, webp, bmp, gif (solo il primo fotogramma di una gif) |
| Video | mp4, m4v, 3gp, webm |

- HEIC (il formato delle foto dell’iPhone) per ora non può essere mostrato. Convertilo prima in jpg
- Anche in mp4, i video girati con smartphone recenti (H.265, ecc.) potrebbero non essere riprodotti sui dispositivi meno recenti. Vengono saltati e viene mostrato l’elemento successivo
- Le foto danneggiate o illeggibili vengono saltate e viene mostrato l’elemento successivo

## 2. Installare l’app
{: id="2-installare-lapp"}

Installa l’app dal Google Play Store.

1. Sul dispositivo, apri la [pagina di ReusePhotoFrame su Google Play](https://play.google.com/store/apps/details?id=dev.suu400mh.photoframe)
2. Tocca «Installa»
3. «**ReusePhotoFrame**» compare nella schermata Home o nell’elenco delle app

**Quando esce una nuova versione**, tocca «Aggiorna» nel Google Play Store (sui dispositivi con l’aggiornamento automatico delle app attivo, si aggiorna da sola). Le tue impostazioni (cartelle scelte, NAS, timer, ecc.) vengono conservate.

## 3. Aprire l’app e la schermata delle impostazioni
{: id="3-aprire-lapp-e-la-schermata-delle-impostazioni"}

- **La prima volta che apri l’app** (quando non è ancora stata scelta alcuna posizione delle foto), si apre la **schermata delle impostazioni**. Scegli le cartelle di foto e video e tocca «Avvia presentazione»
- **Dalla seconda volta, la presentazione parte appena apri l’app** (§5). Per andare alla schermata delle impostazioni, tocca lo schermo della presentazione e scegli «**Impostazioni**» nel menu che compare

La schermata delle impostazioni è così (dopo aver scelto le posizioni delle foto).

<img src="images/settings.png" width="300" alt="La schermata delle impostazioni. Il numero e i nomi delle cartelle della presentazione, il numero di foto e video e 8 pulsanti">

- Il modo in cui vengono mostrati i nomi delle cartelle dipende dalla versione di Android. **Fino ad Android 10, vengono mostrati dall’inizio della memoria, come `/storage/emulated/0/Pictures/Samples`.** Da Android 11, vengono mostrati dalla cartella aggiunta, come `Pictures/Samples`. Un NAS viene mostrato come `\\nas\photos`
- Sui dispositivi Android 4.3, i pulsanti e il colore di sfondo sono un po’ diversi (immagine sotto, alla prima apertura)

<img src="images/settings-android43.png" width="400" alt="La schermata delle impostazioni su un dispositivo Android 4.3, alla prima apertura dell’app">

| Cosa viene mostrato | Significato |
|---|---|
| Non è stata ancora scelta alcuna cartella di foto o video | L’app viene aperta per la prima volta. Tocca «Scegli le cartelle di foto e video» (§4) |
| Cartelle nella presentazione: N | Il numero di cartelle selezionate nel §4. Sotto compaiono i nomi delle prime 3 (le altre come «Altre N»). Le cartelle sotto una cartella selezionata non vengono contate qui |
| Conteggio di foto e video… | L’app sta leggendo le cartelle. Sui dispositivi meno recenti con molte foto richiede un po’ di tempo |
| Foto: N · Video: N | Il numero di foto e video della presentazione (compresi quelli delle cartelle sotto le cartelle selezionate) |
| Nessuna foto o video trovato. Scegli di nuovo le cartelle | Le cartelle selezionate non contengono foto o video che si possano mostrare. Vedi il §6 |
| «Ordine: Casuale» | L’ordine in cui vengono mostrati foto e video. Toccalo per aprire l’elenco «Ordine» e sceglierne uno (tabella sotto) |
| «Durata di visualizzazione: 10 s» | Per quanto tempo viene mostrata ogni foto. Toccala per aprire l’elenco «Durata di visualizzazione» e scegliere 5 s, 10 s, 30 s, 1 min, 5 min o 10 min. Predefinita: 10 s. I video vengono sempre riprodotti fino alla fine, qualunque sia la durata di visualizzazione (§5) |
| «Transizione: Dissolvenza» | Come una foto cambia nella successiva. Toccala per aprire l’elenco «Transizione delle foto» e sceglierne una (tabella sotto). Predefinita: Dissolvenza |
| «Timer: Disattivato» | Toccalo per aprire la **schermata del timer**. Per ogni giorno della settimana, scegli le fasce orarie in cui mostrare la presentazione (un’ora di inizio e una di fine; fino a 4 al giorno) («Timer» nel §5). Mentre il timer è in uso, mostra «Timer: Attivato» |
| «Eventi: Disattivati» | Toccalo per vedere «Mostrare gli eventi di oggi sulle foto?» e scegliere «Non mostrare» o «Mostra gli eventi di oggi». Per mostrarli, scegli anche di quale account Google sono («Eventi di oggi» nel §5). Mentre vengono mostrati, compare «Eventi: Attivati (nome dell’account)» |
| «Avvia presentazione» | Toccalo per avviare la presentazione (§5). Si può toccare solo quando il conteggio è finito e c’è almeno una foto o un video |
| «Informazioni su questa app» | Toccalo per vedere il nome e la versione dell’app (ad esempio «ReusePhotoFrame 0.3.0») e un elenco con «Manuale d’uso» e «Informativa sulla privacy». Scegliendone uno si apre la pagina di quel documento (su Internet) nel browser del dispositivo, nella stessa lingua delle schermate dell’app. Sui dispositivi senza un’app in grado di aprire la pagina, mostra «Nessuna app può aprire la pagina. Apri quanto segue nel browser di un altro dispositivo» con l’indirizzo della pagina. **Sui dispositivi precedenti ad Android 7.1, prima di aprirla mostra «Il browser di questo dispositivo potrebbe non riuscire ad aprire la pagina (potrebbe comparire «La connessione non è privata»). Le versioni meno recenti di Android non possono verificare il certificato della pagina; non è un problema di questa app. Se non si apre, apri quanto segue nel browser di uno smartphone o di un computer» con l’indirizzo. «Apri» apre il browser** (§6) |

<img src="images/about.png" width="300" alt="Dopo aver toccato Informazioni su questa app. Il titolo mostra ReusePhotoFrame 0.3.0 e l’elenco mostra Manuale d’uso e Informativa sulla privacy">

Scegli l’ordine tra questi 3. Predefinito: Casuale.

| Ordine | Come viene ordinato |
|---|---|
| Casuale | Un ordine a caso. Niente si ripete finché ogni elemento non è stato mostrato una volta (un giro). Dopo ogni giro l’ordine viene rimescolato |
| Per data di scatto | Dalla più vecchia alla più recente per data di scatto. Se la foto non ha una data di scatto, viene usata la data del file. I video usano la data del file |
| Per nome | Raggruppato per cartella, in ordine di nome della cartella. All’interno di una cartella, in ordine di nome del file. I numeri vengono ordinati come numeri (IMG_2 prima di IMG_10). Le cartelle dentro una cartella vengono dopo le foto di quella cartella. Le foto del NAS vengono dopo quelle del dispositivo. L’ordine tra memorie (interna e scheda SD), e tra cartelle aggiunte con «Aggiungi cartella» su Android 11 e successivi, può non seguire i nomi (ognuna resta raggruppata per cartella) |

Scegli la transizione delle foto tra queste 6. Predefinita: Dissolvenza.

| Transizione | Come cambia la foto |
|---|---|
| Nessuna | La foto successiva compare subito |
| Dissolvenza | La foto successiva compare dolcemente sopra la precedente |
| Scorrimento | La foto successiva entra da destra e spinge la precedente verso sinistra |
| Zoom | Cambia con una dissolvenza, poi si ingrandisce lentamente mentre viene mostrata (i bordi della foto vengono un po’ ritagliati) |
| Rotazione | La foto precedente si gira e scompare, e la successiva entra girando dal retro |
| Casuale | A ogni cambio sceglie una tra Dissolvenza, Scorrimento, Zoom e Rotazione |

- Il movimento dura meno di un secondo. **Non c’è movimento quando si passa a un video o se ne esce** (la foto dopo un video entra da uno schermo nero). Non c’è movimento nemmeno quando viene mostrata una sola foto
- Se scegli Per data di scatto, compare «Per ordinare per data di scatto, prima vengono lette le date dalle foto, quindi la presentazione può richiedere un po’ di tempo per partire». Poiché ogni foto viene aperta per leggerne la data di scatto, sui dispositivi meno recenti con molte foto «Lettura delle foto…» può restare a lungo
- L’ordine, la durata di visualizzazione e la transizione scelti si applicano subito (non c’è un pulsante «OK»). Si applicano alla presentazione non appena ci torni
- Lo schermo non si spegne mentre questa schermata è aperta (così il dispositivo può restare come cornice digitale)
- Le posizioni, l’ordine, la durata di visualizzazione, la transizione, il timer e gli eventi scelti vengono conservati quando chiudi l’app

## 4. Scegliere le cartelle di foto e video
{: id="4-scegliere-le-cartelle-di-foto-e-video"}

Tocca «**Scegli le cartelle di foto e video**» nella schermata delle impostazioni per aprire la **schermata dell’albero delle cartelle**.
Come nella schermata in cui si scelgono le funzioni da installare quando si installa un programma su un computer, **seleziona le cartelle da mostrare nella presentazione. Puoi sceglierne quante vuoi.**

In cima alla schermata c’è scritto «Seleziona le cartelle da mostrare nella presentazione. Vengono mostrate anche le cartelle sotto una cartella selezionata (anche quelle create in seguito). Tocca un nome per aprirlo».

```
  Scegli le cartelle di foto e video
  ──────────────────────────
  − [▪] Memoria del dispositivo
      ＋ [ ] Alarms
      − [▪] DCIM
          ＋ [✓] Camera
          ＋ [ ] Screenshots
      ＋ [✓] Pictures
      ＋ [✓] \\nas\photos
  [ Aggiungi cartella ] [ Aggiungi NAS ] [ Conferma ]
```

(«Aggiungi cartella» compare solo su Android 11 e successivi. «Aggiungi NAS» compare in tutte le versioni)

Su un dispositivo Android 9 è stata selezionata «Samples» dentro «Pictures». Anche «Mountains», «Sea» e «Flowers» dentro «Samples» risultano selezionate, e «Pictures», sopra, risulta selezionata in parte (un quadratino all’interno).

<img src="images/tree.png" width="300" alt="La schermata dell’albero delle cartelle con Samples selezionata">

### Come selezionare le cartelle
{: id="come-selezionare-le-cartelle"}

| Azione | Cosa succede |
|---|---|
| Toccare il quadrato (casella) | Vengono selezionate quella cartella e tutte le cartelle sotto. Toccando di nuovo vengono deselezionate tutte |
| Toccare il nome di una cartella | Apre o chiude le cartelle sotto («＋»: si può aprire; «−»: è aperta) |
| Toccare «**Conferma**» | Conserva le cartelle scelte e torna alla schermata delle impostazioni |
| Pulsante Indietro | Torna alla schermata delle impostazioni senza cambiare nulla |

Ci sono 3 tipi di selezione.

| Aspetto | Significato |
|---|---|
| [✓] Segno di spunta | Questa cartella e tutte le cartelle sotto vengono mostrate nella presentazione |
| [ ] Vuota | Né questa cartella né le cartelle sotto vengono mostrate |
| [▪] Quadratino all’interno | Vengono mostrate solo alcune delle cartelle sotto |

- **Anche le cartelle che crei in seguito sotto una cartella selezionata vengono mostrate.** Ad esempio, se «Viaggi» è selezionata e in seguito crei «2027» al suo interno con delle foto, vengono mostrate anche quelle. Deseleziona le cartelle sotto che non vuoi mostrare (le cartelle create in seguito vengono mostrate finché non le deselezioni)
- Le cartelle il cui nome inizia con «.» (come `.thumbnails`, dove sono conservate le miniature) non compaiono nell’albero né nella presentazione
- Le cartelle si possono aprire fino a 8 livelli sotto la cima

### Su Android da 4.3 a 10
{: id="su-android-da-43-a-10"}

1. Su Android da 6.0 a 10, prima che si apra l’albero, ti viene chiesto «**Consentire l’accesso a foto e contenuti multimediali?**» (la formulazione varia a seconda del modello). **Tocca «Consenti»**

   <img src="images/permission.png" width="400" alt="La schermata che chiede se consentire l’accesso alle foto (Android 9)">

   - Se non lo consenti, compare «Senza l’autorizzazione a leggere le foto, le cartelle di questo dispositivo non possono essere lette. Puoi comunque aggiungere cartelle condivise di un NAS» e l’albero si apre senza le cartelle del dispositivo. Se usi solo un NAS, non serve consentirlo. Per usare le cartelle del dispositivo, vedi il §6
   - Su Android da 4.3 a 5.1 non viene chiesto (è stato deciso durante l’installazione)
2. In cima all’albero compare «**Memoria del dispositivo**». Se c’è una scheda SD, compare anche «**Scheda SD, ecc. (/storage/…)**»
3. Seleziona le cartelle da mostrare nella presentazione e tocca «**Conferma**»

### Su Android 11 e successivi
{: id="su-android-11-e-successivi"}

Da Android 11 le app non possono guardare liberamente dentro il dispositivo. Per questo **prima si aggiunge una cartella principale, poi si scelgono nell’albero le cartelle sotto.**

1. All’inizio compare «Aggiungi una cartella con foto con «Aggiungi cartella» o «Aggiungi NAS»». Tocca «**Aggiungi cartella**» (per un NAS, vedi «Aggiungere una cartella condivisa di un NAS» più sotto)
2. Si apre la schermata dei file di Android (il suo aspetto varia a seconda del modello e della versione). Dal menu in alto a sinistra (≡), scegli la memoria interna o la scheda SD
3. Apri la cartella che sarà la cartella principale (come `DCIM` o `Pictures`) e tocca «**Usa questa cartella**» in basso
4. Quando ti viene chiesto «Consentire a ReusePhotoFrame di accedere ai file in ○○?», tocca «**Consenti**»
5. Tornando all’albero, la cartella aggiunta compare **già selezionata**. Apri le cartelle sotto e deseleziona quelle che non vuoi mostrare
6. Puoi aggiungere altre cartelle principali con «Aggiungi cartella» allo stesso modo (ad esempio `DCIM` e `Pictures`)
7. Tocca «**Conferma**»

- **Non puoi aggiungere una cartella sopra o sotto una cartella già aggiunta** (per evitare che le stesse foto vengano mostrate due volte, o che continuino a essere mostrate dopo averle deselezionate). Se ci provi, compare uno di questi messaggi
  - La stessa cartella: ««Pictures» è già stata aggiunta»
  - Una cartella dentro una cartella aggiunta: ««Pictures/Trip» si trova nella cartella «Pictures», già aggiunta. Selezionala invece sotto «Pictures»» → apri «Pictures» nell’albero e seleziona «Trip»
  - Una cartella che contiene una cartella aggiunta: ««Pictures» contiene la cartella «Pictures/Trip», già aggiunta. Rimuovi prima «Pictures/Trip» tenendola premuta, poi aggiungi questa»
- **Per rimuovere una cartella principale**, tieni premuto il suo nome. Quando ti viene chiesto «Rimuovere «○○» dall’elenco?», tocca «**Rimuovi**»
- Su Android 11 e successivi, **la radice della memoria interna e la cartella «Download» non possono essere cartelle principali** (una regola di Android). Aggiungi invece una cartella sotto
- Questa app può leggere **solo le cartelle principali aggiunte (e le cartelle sotto)**. Non legge foto da altre cartelle

### Aggiungere una cartella condivisa di un NAS
{: id="aggiungere-una-cartella-condivisa-di-un-nas"}

Anche le foto di una **cartella condivisa** su un NAS (o un computer) di casa si possono aggiungere come posizione delle foto. Funziona allo stesso modo su tutte le versioni di Android. Il dispositivo e il NAS devono essere connessi alla **stessa rete Wi-Fi (rete locale di casa)**.

1. Tocca «**Aggiungi NAS**» nella schermata dell’albero
2. Nella schermata «**Cartella condivisa del NAS**», inserisci 3 cose (se non conosci il nome del NAS, vedi «Cerca NAS nella rete locale» più sotto)

   <img src="images/nas.png" width="300" alt="La schermata Cartella condivisa del NAS, con la cartella condivisa inserita dopo smb:// e un nome utente inserito. Sotto, Cerca NAS nella rete locale">

   - Il campo dopo «smb://» (che mostra «es. nas/photos»): il nome (o l’indirizzo IP) del NAS e il nome della cartella condivisa. **Davanti al campo compare già `smb://`, quindi non serve scrivere `smb://`** (viene letto anche se lo scrivi. Funziona anche la forma di Windows, `\\nas\photos`). Per iniziare da una cartella dentro la cartella condivisa, prosegui, ad esempio `nas/photos/2024`
   - «Nome utente (vuoto per ospite)»: il nome utente del NAS. Per ospite (una cartella condivisa che chiunque può leggere), lascialo vuoto. Se c’è un dominio Windows, `dominio\utente`
   - «Password»: la password di quell’utente
   - Tastiere giapponesi: se come separatore finisce un «／», «＼», «￥» o «・» a larghezza piena, sotto il campo compare «Contiene un «／», «＼», «￥» o «・» a larghezza piena. Se intendevi un separatore, usa una «/» normale (se fa parte del nome di una cartella, lascialo così)». L’app non lo modifica (questi caratteri possono comparire nei nomi delle cartelle). Se intendevi un separatore, cambialo con la «/» normale

   **Se non conosci il nome del NAS**, inserisci prima il nome utente e la password e tocca «**Cerca NAS nella rete locale**».

   1. Compare «Ricerca di NAS nella rete locale…» e vengono cercati i NAS sulla stessa rete Wi-Fi (circa 5 secondi)
   2. Scegli il NAS dall’elenco «**NAS trovati**» (un NAS che annuncia il proprio nome compare con il nome; gli altri con l’indirizzo IP, come `192.168.1.20`)
   3. Compare «Lettura delle cartelle condivise…», poi l’elenco «**Cartelle condivise di «nas»**». Scegli la cartella condivisa con le foto e verrà inserita nel campo in alto come `nas/photos`
   4. Prosegui con «**Connetti**»

   - Se compare «Nessun NAS trovato. Controlla che il NAS sia acceso e che questo dispositivo sia sulla stessa rete Wi-Fi. Puoi comunque connetterti a un NAS non trovato inserendone il nome o l’indirizzo», controlla l’alimentazione del NAS e il Wi-Fi e tocca di nuovo. Se il NAS continua a non comparire, inserisci a mano il suo nome o il suo indirizzo IP
   - Se compare «Impossibile leggere l’elenco delle cartelle condivise di «nas». Inserisci nome utente e password e cerca di nuovo, oppure inserisci il nome della cartella condivisa nel campo dopo il nome», il campo contiene già `nas/`. Molti NAS chiedono nome utente e password per mostrare le cartelle condivise; inseriscili e cerca di nuovo, oppure scrivi il nome della cartella condivisa dopo `nas/` nel campo
   - Se compare ««nas» non ha cartelle condivise da scegliere. Se conosci il nome della cartella condivisa, inseriscilo nel campo dopo il nome», quel dispositivo non ha cartelle condivise da mostrare (potrebbe non essere un NAS, ma una stampante o un computer). Scegli un altro NAS, oppure scrivi il nome della cartella condivisa dopo `nas/` nel campo
3. Tocca «**Connetti**». Compare «Connessione al NAS…» e il NAS viene letto una volta per verifica (può richiedere circa 15 secondi)
4. Se può essere letto, compare nell’albero come `\\nas\photos`, **già selezionato**. Apri le cartelle sotto e deseleziona quelle che non vuoi mostrare (come per le cartelle del dispositivo)
5. Tocca «**Conferma**»

- L’apertura delle cartelle del NAS richiede un momento perché vengono lette dal NAS (durante la lettura compare «…» al posto di «＋»)
- Se il NAS non è raggiungibile, dopo il suo nome compare «(non raggiungibile)». Accendi il NAS, poi tocca il nome per rileggerlo
- **Se cambi il nome utente o la password**, tieni premuto il nome del NAS e scegli «**Cambia nome utente e password**». La posizione della cartella condivisa non si può cambiare; per cambiarla, «**Rimuovi**» e aggiungila di nuovo
- Non puoi aggiungere una cartella condivisa sopra o sotto un NAS aggiunto (come `nas/photos/2024` dopo `nas/photos`). Vieni avvisato con gli stessi messaggi delle cartelle del dispositivo (ad esempio ««`\\nas\photos`» è già stata aggiunta»)
- Si può leggere un NAS che parla SMB1, SMB 2.0.2 o 2.1 (NAS domestici comuni, cartelle condivise di Windows, Samba). Un NAS impostato per accettare solo SMB3 non può essere letto

Messaggi che compaiono quando qualcosa va storto.

| Cosa viene mostrato | Cosa fare |
|---|---|
| Impossibile leggere come è scritta la cartella condivisa. Inseriscila nella forma nome del dispositivo/cartella condivisa (es. nas/photos) | È stato inserito solo il nome del NAS, senza il nome della cartella condivisa (come `nas`). Inserisci anche il nome della cartella condivisa. «**Modifica**» torna con ciò che hai inserito |
| Impossibile connettersi a «`\\nas\photos`». Controlla il nome della cartella condivisa, il nome utente e la password, oltre all’alimentazione del NAS e al Wi-Fi | Un errore di battitura nel nome, una password sbagliata, il NAS è spento o il dispositivo è su un’altra rete Wi-Fi. Verifica che un computer riesca ad aprire lo stesso nome, poi tocca «Modifica» |

**Sulla password**: la password inserita viene conservata all’interno di questa app (in un luogo che le altre app non possono leggere). Tuttavia non è cifrata (le versioni meno recenti di Android non hanno un luogo sicuro per le chiavi). **Consigliamo di creare sul NAS un utente che possa solo leggere la cartella condivisa delle foto e di accedere con quell’utente** (§7).

## 5. Presentazione
{: id="5-presentazione"}

Quando apri l’app (la prima volta, quando tocchi «**Avvia presentazione**» nella schermata delle impostazioni), le foto riempiono lo schermo e passano alla successiva a ogni durata di visualizzazione (10 s predefiniti; per il movimento al cambio, vedi «Transizione» nel §3. Predefinita: Dissolvenza). Quando arriva il turno di un video, viene riprodotto lì.

- Intorno alla foto è tutto nero. Le proporzioni della foto vengono mantenute (mostrata grande quanto lo schermo consente). Le foto scattate tenendo il dispositivo in verticale vengono mostrate in verticale
- L’ordine è quello scelto nella schermata delle impostazioni (Casuale per impostazione predefinita; §3). Dopo un giro (ogni foto mostrata una volta), ricomincia dall’inizio (in Casuale, con un nuovo ordine)
- **Le foto aggiunte in seguito alle posizioni vengono mostrate dal giro successivo** (le posizioni vengono rilette dopo ogni giro)
- Lo schermo non si spegne durante la presentazione. Le barre in alto e in basso sullo schermo (l’orologio e il pulsante «Indietro») vengono nascoste. Scorri dal bordo verso l’interno per mostrarle per un momento
  - Su Android 4.3, toccando lo schermo compaiono le barre. Si nascondono di nuovo dopo circa 3 secondi
- **Tocca lo schermo per mostrare il menu in basso** (scompare dopo circa 5 secondi o toccando di nuovo). Su Android 4.3 il primo tocco mostra solo le barre; tocca di nuovo

<img src="images/slideshow-menu.png" width="480" alt="Il menu che compare dopo aver toccato lo schermo durante la presentazione (dispositivo in orizzontale)">

| Menu | Cosa succede |
|---|---|
| «**Impostazioni**» | Apre la schermata delle impostazioni. Dopo aver cambiato le posizioni, l’ordine, la durata di visualizzazione o la transizione, tocca «Avvia presentazione» (o «Indietro») per tornare alla presentazione |
| «**Termina presentazione**» | Termina la presentazione e chiude l’app |

- Premendo «Indietro» si chiude anche l’app (se le barre sono nascoste, scorri prima dal bordo per mostrarle)
- Se spegni e riaccendi lo schermo con il tasto di accensione, **la presentazione continua da dove era**. Se chiudi e riapri l’app, ricomincia dall’inizio (in Casuale, con un nuovo ordine). Ricomincia dall’inizio anche se cambi le posizioni o l’ordine nella schermata delle impostazioni. Se cambi solo la durata di visualizzazione, continua da dove era

### Video
{: id="video"}

- I video **vengono riprodotti fino alla fine** prima di passare al successivo (la durata di visualizzazione non li interrompe). Alla fine di un video, l’ultimo fotogramma resta fermo fino alla foto successiva
- **Non c’è audio**
  - Su Android 8.0 e successivi, la musica riprodotta da un’altra app continua. Fino ad Android 7.1, la musica si ferma quando inizia un video
- **I video che non si possono riprodurre vengono saltati** (come i video H.265 di smartphone recenti sui dispositivi meno recenti; §1). Anche i video che non partono, o che restano bloccati per 20 secondi, vengono saltati
- Le proporzioni vengono mantenute (grande quanto lo schermo consente, con il nero intorno)
- Se nelle posizioni c’è un solo video, viene ripetuto

### Foto e video del NAS
{: id="foto-e-video-del-nas"}

- Le foto di un NAS aggiunto nel §4 vengono mostrate come le foto delle cartelle del dispositivo (stesso ordine e stessa durata di visualizzazione). Poiché vengono lette dal NAS, la lettura richiede più tempo rispetto alle foto del dispositivo. La foto successiva viene letta in anticipo, quindi di solito non si aspetta
- **I video del NAS vengono riprodotti come quelli del dispositivo** (senza audio; alla fine, l’elemento successivo). Vengono riprodotti mentre vengono letti dal NAS, senza essere copiati sul dispositivo (non viene usata memoria del dispositivo). Con un Wi-Fi lento può servire un momento per partire. Se la riproduzione non avanza per 20 secondi, il video viene saltato
- **Se il NAS diventa irraggiungibile** (il NAS è spento o in standby, oppure il Wi-Fi è caduto), **le foto e i video di quel NAS vengono saltati e la presentazione continua solo con le foto delle cartelle del dispositivo**. Dopo ogni giro l’app si riconnette al NAS e, appena è raggiungibile, le sue foto e i suoi video vengono mostrati di nuovo
- Se le foto sono solo su un NAS e il NAS non è raggiungibile, compare «Il NAS non è raggiungibile. Controlla l’alimentazione del NAS e il Wi-Fi. Le foto compariranno non appena sarà raggiungibile». L’app si riconnette ogni minuto, quindi appena accendi il NAS la presentazione parte da sola

Messaggi che compaiono.

| Cosa viene mostrato | Significato |
|---|---|
| Lettura delle foto… | La presentazione è appena partita e le posizioni vengono lette. Sui dispositivi meno recenti con molte foto richiede un po’ di tempo |
| Non ci sono foto o video da mostrare. Tocca lo schermo e scegli di nuovo le cartelle da «Impostazioni» | Nelle posizioni non ci sono foto o video, oppure nessuno può essere letto (riprodotto). L’app le rilegge ogni minuto, quindi se le foto tornano (ad esempio reinserendo la scheda SD), la presentazione parte da sola. Vedi il §6 |
| Il NAS non è raggiungibile. Controlla l’alimentazione del NAS e il Wi-Fi. Le foto compariranno non appena sarà raggiungibile | Nelle cartelle del dispositivo non ci sono foto o video da mostrare, e nemmeno le posizioni del NAS possono essere lette (NAS non raggiungibile, cartella sul NAS rinominata o eliminata, oppure password del NAS cambiata). L’app si riconnette ogni minuto. Vedi il §6 |
| Impossibile aprire le cartelle perché manca l’autorizzazione a leggere le foto | Su Android da 6.0 a 10, l’autorizzazione è stata revocata nelle «Impostazioni» del dispositivo. Vedi il §6 |
| Fermato dal timer. Le foto torneranno all’ora di inizio | È la fascia di arresto del timer e lo schermo è nero. Compare insieme al menu solo quando tocchi lo schermo («Timer» più sotto) |

### Timer (fermare e avviare a orari fissi)
{: id="timer-fermare-e-avviare-a-orari-fissi"}

Puoi fermare la presentazione di notte o mentre sei fuori. Tocca «**Timer: Disattivato**» nella schermata delle impostazioni per aprire la **schermata del timer**.

<img src="images/timer.png" width="300" alt="La schermata del timer con Usa il timer selezionato e i giorni feriali impostati su due fasce, 6:30–8:00 e 18:00–22:00. Poiché è un dispositivo HUAWEI, compare il pulsante per aprire le impostazioni di avvio automatico">

In cima alla schermata c’è scritto «Per ogni giorno della settimana, scegli le fasce orarie in cui mostrare la presentazione. Tocca una fascia per scegliere l’ora di inizio e quella di fine (fino a 4 al giorno). All’ora di fine lo schermo diventa nero e si spegne dopo il tempo di spegnimento dello schermo del dispositivo. All’ora di inizio lo schermo si accende e le foto tornano. Se l’ora di fine è precedente a quella di inizio, la presentazione continua fino a quell’ora del giorno successivo».

| Azione | Cosa succede |
|---|---|
| Selezionare «**Usa il timer**» | Il timer viene applicato. Se deselezionato, la presentazione viene mostrata a qualsiasi ora (deselezionato per impostazione predefinita) |
| Selezionare un giorno della settimana (Domenica, Lunedì, Martedì, Mercoledì, Giovedì, Venerdì, Sabato) | Solo nei giorni selezionati la presentazione parte all’ora di inizio. Nei giorni deselezionati resta ferma tutto il giorno |
| Le fasce a destra del giorno («**7:00–22:00**», o con due fasce «**6:30–8:00, 18:00–22:00**») | Toccale per aprire la **schermata delle fasce orarie** di quel giorno (ad esempio «Fasce orarie: Lunedì») (sotto). Per impostazione predefinita, ogni giorno inizia alle 7:00 e si ferma alle 22:00 |

Nella **schermata delle fasce orarie**, scegli le fasce in cui mostrare la presentazione quel giorno e applica le stesse fasce ad altri giorni.

<img src="images/timer-day.png" width="300" alt="La schermata delle fasce orarie. Due fasce, 6:30–8:00 e 18:00–22:00, scelte per il lunedì, e Feriali toccato per selezionare da martedì a venerdì">

In cima alla schermata c’è scritto «Tocca l’ora di inizio e quella di fine per sceglierle. Con «Aggiungi fascia» puoi averne fino a 4 al giorno».

| Azione | Cosa succede |
|---|---|
| «**Inizio 6:30**», «**Fine 8:00**» | Toccalo per aprire il selettore dell’ora. Imposta l’ora (formato 24 ore) e tocca «Fine» («OK» nelle versioni più recenti) per cambiare l’ora in questa schermata. Se lo chiudi con «Indietro» o toccando fuori, l’ora non cambia |
| «**Elimina**» | Elimina quella fascia. Non si può toccare quando c’è una sola fascia (per non mostrare la presentazione quel giorno, deseleziona il giorno nella schermata del timer) |
| «**Aggiungi fascia**» | Aggiunge una fascia (un’ora a partire dall’ora di fine della fascia che termina più tardi). Poi scegli di nuovo i suoi orari. **Fino a 4 al giorno**; con 4 non si può più toccare |
| Selezionare giorni in «**Stesse fasce per**» | Le stesse fasce si applicano anche ai giorni selezionati (le loro fasce precedenti vengono sostituite. I giorni che erano deselezionati diventano giorni in uso) |
| «**Feriali**», «**Fine settimana**» | Seleziona insieme i giorni feriali (da lunedì a venerdì) o il fine settimana (sabato e domenica). Toccando quando sono già tutti selezionati, li deseleziona insieme |
| «**Salva**» | Applica le fasce a questo giorno e ai giorni selezionati, e torna alla schermata del timer |
| «**Annulla**», «Indietro» | Torna alla schermata del timer senza cambiare nulla |

Le fasce vengono ordinate per ora di inizio. Se scegli due volte la stessa fascia, vengono unite in una. Le fasce possono sovrapporsi (la presentazione viene mostrata finché si è dentro una qualsiasi di esse).

Mentre la schermata delle fasce orarie è aperta, l’app non passa alla presentazione nemmeno all’ora di inizio (per non perdere le fasce che stai scegliendo). Quando torni con «Salva» o «Annulla», la presentazione viene mostrata se si è dentro una fascia di inizio. Se lasci la schermata aperta, nel frattempo la presentazione non parte, quindi torna indietro quando hai finito.

Il selettore dell’ora (Android 9. Su Android 4.3, i numeri si scorrono verso l’alto e verso il basso).

<img src="images/timer-picker.png" width="300" alt="Il selettore dell’ora">

- **Ad esempio, per mostrarla solo la mattina e la sera** (immagine sopra): nella schermata delle fasce orarie del lunedì, imposta «Inizio 6:30» e «Fine 8:00», tocca «Aggiungi fascia» e imposta la fascia aggiunta su «Inizio 18:00» e «Fine 22:00». Tocca «Feriali» e poi «Salva» per applicare lo stesso da lunedì a venerdì. Resta ferma dalle 8:00 alle 18:00 e dalle 22:00 alle 6:30 della mattina successiva
- **Se l’ora di fine è precedente a quella di inizio, la fascia supera la mezzanotte.** Ad esempio, impostando il venerdì su «Inizio 18:00» e «Fine 1:00», viene mostrata fino all’1:00 di sabato. Se l’ora di inizio e quella di fine sono uguali, viene mostrata per 24 ore da quell’ora
- Le fasce scelte si applicano non appena torni alla presentazione
- **All’ora di fine la presentazione si ferma e lo schermo diventa nero.** Dopo di che lo schermo si spegne trascorso il **tempo di spegnimento dello schermo (sospensione)** impostato in «Impostazioni» → «Display» del dispositivo (il nome varia a seconda del modello). Se il tempo di spegnimento è impostato su «Mai», lo schermo nero resta acceso. Impostalo tra 1 e 30 minuti
- Se tocchi lo schermo mentre è fermo, compaiono il menu e «Fermato dal timer. Le foto torneranno all’ora di inizio»
- **All’ora di inizio (con due o più fasce, a ogni ora di inizio), lo schermo si accende anche se era spento, e viene mostrata la presentazione.** Anche se hai chiuso l’app con «Termina presentazione» o stai usando un’altra app, all’ora di inizio compare la schermata della presentazione. Se lo schermo è acceso, continua da dove era
- **Viene mostrata sopra la schermata di blocco.** Le foto si vedono senza sbloccare (anche con un PIN). Se tocchi lo schermo e scegli «Impostazioni» nel menu, ti viene chiesto di sbloccare
- **All’accensione del dispositivo (anche dopo un’interruzione di corrente), la presentazione viene mostrata se si è dentro una fascia di inizio** (sopra la schermata di blocco). Se si è dentro una fascia di arresto non viene mostrata; lo schermo si accende e la mostra alla successiva ora di inizio. Se il timer non è in uso, non viene mostrata all’accensione del dispositivo (aprila dall’elenco delle app)
  - Su Android 7.0 e successivi, sui dispositivi con un PIN sulla schermata di blocco, dopo l’accensione non viene mostrata finché il dispositivo non viene sbloccato una volta
  - Su Android 10 e successivi, non viene mostrata se «Mostra sopra altre app» (sotto) non è consentito (se è consentito, lo schermo si accende alla successiva ora di inizio)
  - **Su alcuni modelli, come HUAWEI, la funzione di risparmio batteria del dispositivo impedisce alle app di aprirsi all’accensione.** In quel caso la presentazione non compare all’accensione del dispositivo, e **lo schermo non si accende nemmeno alla successiva ora di inizio** (finché l’app non viene aperta una volta). Su HUAWEI (Android 9), in «Impostazioni» → «Batteria» → «Avvio app» del dispositivo, disattiva l’interruttore di «ReusePhotoFrame» (passa a «Gestisci manualmente»), lascia attivo «Avvio automatico» nella finestra che compare e tocca «OK». Anche su altri modelli, se c’è un’impostazione chiamata «Avvio automatico», «Avvio in background» o simile, consenti questa app
  - A seconda del modello, possono servire circa 2 minuti dopo l’accensione perché compaia la presentazione (circa 1 minuto e 40 secondi su un HUAWEI con Android 9)
- **Per accendere lo schermo all’ora di inizio, alcune cose vanno consentite nelle impostazioni del dispositivo** (Android 10 e successivi). Se manca qualcosa, la schermata del timer mostra «Per accendere lo schermo all’ora di inizio, consenti quanto segue nelle impostazioni del dispositivo (tocca per aprire le impostazioni)» con i pulsanti sotto. Tocca un pulsante, consenti questa app nella schermata che si apre e torna alla schermata del timer con «Indietro»; il messaggio scompare

  | Pulsante | Cosa consente |
  |---|---|
  | «Mostra sopra altre app» | Android 10 e successivi. Senza, la schermata non si apre all’ora di inizio (anche se l’app era rimasta aperta e lo schermo si era spento). Non si apre nemmeno all’accensione del dispositivo. Su Android 11 e successivi il pulsante apre un elenco di app: cerca «ReusePhotoFrame», toccala e consentila |
  | «Sveglie e promemoria» | Android 12 e successivi. Senza, la presentazione parte comunque, ma può arrivare con qualche minuto di ritardo |

- **Sui dispositivi HUAWEI, HONOR, Xiaomi, OPPO, realme, OnePlus e vivo, mentre il timer è in uso, la schermata del timer mostra «Su questo modello, le impostazioni di risparmio batteria possono impedire che la presentazione compaia dopo un riavvio e che lo schermo si accenda all’ora di inizio. Nella schermata che si apre, consenti l’avvio automatico di questa app (su HUAWEI, in «Avvio app», disattiva l’interruttore di questa app, lascia attivo «Avvio automatico» e tocca «OK»). Se l’hai già consentito, puoi lasciare così» con il pulsante «Apri impostazioni di avvio automatico»** (vedi «Avvio app» di HUAWEI sopra). Il pulsante apre la schermata delle impostazioni di avvio automatico del dispositivo («Avvio app» su HUAWEI). Consenti questa app e torna alla schermata del timer con «Indietro». Se sul tuo modello quella schermata non si può aprire, si apre invece la schermata «Informazioni app» di questa app; cerca lì una voce come «Batteria»
  - L’app non può sapere se l’hai consentito, quindi **il messaggio continua a comparire anche dopo averlo consentito**. Se l’hai consentito, puoi lasciare così
  - Su HUAWEI (Android 9), nell’elenco «Avvio app» che si apre, disattiva l’interruttore di «ReusePhotoFrame» (passa a «Gestisci manualmente»), lascia attivo «Avvio automatico» nella finestra che compare e tocca «OK»
  - Su OPPO (Android 16) il pulsante apre la schermata «Informazioni app». Sull’unico dispositivo provato, con le due voci della tabella sopra consentite, lo schermo si è acceso all’ora di inizio e la presentazione è comparsa circa 2 minuti dopo l’accensione del dispositivo, senza bisogno di cambiare nulla qui

- Su Android 5.0 e successivi, mentre il timer è in uso, nella barra di stato compare l’icona di una sveglia (la successiva ora di inizio)
- Il timer funziona con l’orologio del dispositivo. Verifica che data, ora e fuso orario del dispositivo siano corretti
- **L’app non spegne né accende il dispositivo stesso** (le app non possono farlo). Il dispositivo può restare collegato alla corrente mentre la presentazione è ferma

### Eventi di oggi (Google Calendar)
{: id="eventi-di-oggi-google-calendar"}

**Gli eventi, le ricorrenze e i compleanni di oggi da Google Calendar possono essere mostrati in un riquadro semitrasparente in alto a destra sulle foto.** Per impostazione predefinita non vengono mostrati.

1. Tocca «**Eventi: Disattivati**» nella schermata delle impostazioni e scegli «**Mostra gli eventi di oggi**»
2. Su Android 6.0 e successivi, ti viene chiesta l’autorizzazione a leggere il calendario. Tocca «Consenti»
3. Compare «**Di quale account Google mostrare gli eventi?**» con l’elenco degli account Google di questo dispositivo. **Basta toccare l’account con gli eventi da mostrare**
4. Per mostrare gli eventi di un account che non è nell’elenco, tocca «**Aggiungi un account Google (accedi)**» in fondo all’elenco. Si apre la schermata «Aggiungi account» di Android; accedi a Google lì. Tornando a questa schermata con «Indietro», l’elenco compare di nuovo

- Se sul dispositivo non c’è alcun account Google, compare «Su questo dispositivo non c’è alcun account Google che sincronizza un calendario. Accedi con un account Google. Subito dopo l’accesso, attendi un po’ che il calendario si sincronizzi, poi scegli di nuovo». Tocca «Aggiungi un account Google (accedi)» e accedi
- **Subito dopo l’accesso, possono servire alcuni minuti perché gli eventi arrivino sul dispositivo (sincronizzazione).** Se l’account non compare nell’elenco, attendi un po’, poi tocca «Eventi: Disattivati» e scegli di nuovo
- **Sui dispositivi Android 4.3 potrebbe non essere possibile aggiungere un nuovo account Google** (sull’unico dispositivo provato, l’accesso non è riuscito nella schermata di accesso di Android; 2026-12-10). Si possono mostrare gli eventi di un account già presente sul dispositivo
- Vengono letti gli eventi arrivati sul dispositivo tramite **la sincronizzazione dell’account Google del dispositivo**. Questa app non va a leggerli su Internet. In «Impostazioni» → «Account» del dispositivo, verifica che la sincronizzazione di «Calendario» sia attiva per quell’account
- **Gli eventi aggiunti in Google Calendar potrebbero non arrivare da soli sul dispositivo.** Sui tablet meno recenti, la sincronizzazione automatica può essere disattivata o ferma da tempo (sui dispositivi Android 4.3 e 9 che abbiamo provato, gli eventi sono arrivati solo dopo una sincronizzazione manuale). Apri «Impostazioni» → «Account» → «Google» → quell’account e tocca «Sincronizza ora» per riceverli. Se collochi il dispositivo come cornice digitale, **attiva la sincronizzazione automatica** in «Impostazioni» → «Account»
- Vengono mostrati solo i calendari dell’account scelto impostati per essere «mostrati» nell’app Google Calendar. Per nascondere un calendario, disattivane la visualizzazione nell’app del calendario

Il riquadro in alto a destra mostra elementi come questi.

| Cosa viene mostrato | Significato |
|---|---|
| Tutto il giorno Compleanno | Un evento di tutto il giorno (ricorrenze, compleanni, ecc.; vengono mostrate anche le ripetizioni annuali). In cima all’elenco |
| 10:00 Dentista | Un evento che inizia oggi alle 10:00. In ordine di ora di inizio. **Gli eventi terminati scompaiono** |
| Fino alle 6:00 Turno di notte | Un evento iniziato ieri che termina oggi alle 6:00 |
| (Senza titolo) | Un evento senza titolo |
| Altri 2 | Se ci sono molti eventi, ne vengono mostrati fino a 5 e il resto solo come numero |
| Impossibile mostrare gli eventi perché manca l’autorizzazione a leggere il calendario | Su Android 6.0 e successivi, l’autorizzazione è stata negata o revocata nelle «Impostazioni» del dispositivo. Vedi il §6 |

- Vengono mostrati solo **gli eventi di oggi**. Quando cambia il giorno (dopo la mezzanotte), vengono sostituiti da quelli del giorno successivo. L’app li rilegge ogni minuto, quindi gli eventi aggiunti al calendario vengono mostrati appena arrivano sul dispositivo tramite sincronizzazione
- Se oggi non ci sono eventi, il riquadro non viene mostrato
- Non vengono mostrati mentre il timer ha fermato la presentazione (schermo nero)
- **Quando la presentazione viene mostrata sopra la schermata di blocco all’ora di inizio del timer («Timer» nel §5), anche gli eventi di oggi vengono mostrati sopra la schermata di blocco.** Anche con un PIN sulla schermata di blocco, chiunque si trovi davanti al dispositivo può vedere gli eventi di oggi. Se ci sono eventi che non vuoi far vedere, nascondi quel calendario nell’app Google Calendar oppure scegli di non mostrare gli eventi
- Sui modelli senza il sistema del calendario (app Google) che non possono aprire la schermata «Aggiungi account», compare «Questo dispositivo non può aprire la schermata per aggiungere un account Google»

## 6. Risoluzione dei problemi
{: id="6-risoluzione-dei-problemi"}

| Cosa è successo | Cosa fare |
|---|---|
| Compare «Nessuna foto o video trovato. Scegli di nuovo le cartelle» | Verifica che le cartelle selezionate contengano foto e video in un formato che si possa mostrare (§1). Seleziona le cartelle che li contengono |
| Compare «Nessuna foto o video trovato» dopo aver aggiornato il dispositivo ad Android 11 | Il modo di scegliere le cartelle fino ad Android 10 non funziona più dalla 11. Tocca «Scegli le cartelle di foto e video», aggiungi di nuovo le cartelle con «Aggiungi cartella» e tocca «Conferma». Le cartelle scelte fino ad Android 10 scompaiono così dall’elenco |
| Nella schermata delle impostazioni o nella presentazione compare «Impossibile aprire le cartelle perché manca l’autorizzazione a leggere le foto» (Android da 6.0 a 10) | L’autorizzazione «Spazio di archiviazione» di questa app è stata revocata nelle «Impostazioni» del dispositivo. Consentila di nuovo come nella riga successiva |
| Compare «Impossibile aprire le cartelle perché manca l’autorizzazione a leggere le foto» o «Senza l’autorizzazione a leggere le foto, le cartelle di questo dispositivo non possono essere lette. Puoi comunque aggiungere cartelle condivise di un NAS» (Android da 6.0 a 10) | Tocca di nuovo «Scegli le cartelle di foto e video», poi «Consenti». Se avevi scelto «Non chiedere più», consenti «Spazio di archiviazione» in «Impostazioni» → «App» → «ReusePhotoFrame» → «Autorizzazioni» |
| L’albero mostra «Memoria del dispositivo non trovata» (Android da 4.3 a 10) | La memoria del dispositivo non può essere letta. Se il dispositivo è collegato a un computer come «archivio USB», scollegalo. Riavvia il dispositivo |
| La scheda SD non compare (Android da 4.3 a 10) | Su alcuni modelli la posizione della scheda SD non viene trovata. Per ora non può essere scelta; comunica allo sviluppatore il nome del modello |
| Toccando il nome di una cartella scompare solo «＋» e non compare nulla | Quella cartella non contiene più cartelle (oppure le regole del dispositivo non permettono di guardarci dentro). Se contiene foto, basta selezionare quella cartella |
| Dopo aver scelto Per data di scatto, «Lettura delle foto…» resta a lungo | Ogni foto viene aperta per leggerne la data di scatto. Con molte foto richiede tempo sui dispositivi meno recenti. Attendi, oppure scegli l’ordine Casuale o Per nome nella schermata delle impostazioni |
| Il conteggio richiede molto tempo | Con molte foto richiede tempo sui dispositivi meno recenti. Deselezionare le cartelle non mostrate lo velocizza (le cartelle non selezionate non vengono lette) |
| «Avvia presentazione» non si può toccare | Attendi la fine del conteggio delle foto. Se dopo continua a non potersi toccare, nelle posizioni non ci sono foto o video |
| La presentazione mostra «Non ci sono foto o video da mostrare. Tocca lo schermo e scegli di nuovo le cartelle da «Impostazioni»» | Le foto e i video sono stati eliminati, la scheda SD è stata rimossa, oppure nessuno può essere letto o riprodotto. Tocca lo schermo, scegli «Impostazioni» nel menu e controlla il numero di foto |
| La schermata delle impostazioni mostra «Impossibile contare perché il NAS non è raggiungibile. Controlla l’alimentazione del NAS e il Wi-Fi» | Le foto e i video sono solo su un NAS e il NAS non è raggiungibile. Controlla l’alimentazione del NAS e il Wi-Fi, poi riapri la schermata delle impostazioni per contare (non serve scegliere di nuovo le posizioni) |
| Dopo il nome del NAS compare «(non raggiungibile)» | Il NAS è spento, il dispositivo non è sul Wi-Fi di casa, oppure la password del NAS è stata cambiata. Controlla l’alimentazione e il Wi-Fi e tocca il nome (per rileggerlo). Se hai cambiato la password, tieni premuto il nome e scegli «Cambia nome utente e password» |
| La presentazione mostra «Il NAS non è raggiungibile. Controlla l’alimentazione del NAS e il Wi-Fi. Le foto compariranno non appena sarà raggiungibile» | Il NAS è spento o in standby, oppure il dispositivo non è sul Wi-Fi di casa. Quando alimentazione e Wi-Fi sono a posto, parte entro un minuto. **Se compare anche con alimentazione e Wi-Fi a posto**, una cartella delle posizioni sul NAS è stata rinominata o eliminata, oppure la password del NAS è stata cambiata. Tocca lo schermo, scegli «Impostazioni» e scegli di nuovo le cartelle di foto e video nella schermata dell’albero (per la password, tieni premuto il nome del NAS e scegli «Cambia nome utente e password»; per una cartella, «Rimuovi» il NAS e aggiungilo di nuovo) |
| Le foto del NAS non compaiono più nella presentazione (compaiono solo quelle del dispositivo) | Il NAS non è raggiungibile (come nella riga precedente). Appena è raggiungibile, le sue foto vengono mostrate dal giro successivo |
| Lo schermo diventa nero per circa 20 secondi su un video del NAS, poi passa al successivo | La lettura dal NAS è troppo lenta e la riproduzione non parte. Sui dispositivi meno recenti in Wi-Fi, i video grandi (4K, ecc.) potrebbero non essere letti in tempo. Riducili (mp4 H.264 in Full HD o meno) oppure toglili dalle posizioni. Se i video del dispositivo vengono riprodotti ma quelli del NAS no, verifica anche che il NAS sia raggiungibile (righe precedenti) |
| Alcune foto non vengono mostrate | Le foto danneggiate e quelle in altri formati (§1) vengono saltate. Verifica che si aprano su un computer |
| Lo schermo diventa nero per circa 20 secondi su un video, poi passa al successivo | Un video non parte (o si blocca). L’app attende 20 secondi e lo salta. Riprova a ogni giro, quindi lo schermo diventa nero ogni volta. Convertilo in mp4 H.264 oppure toglilo dalle posizioni (§1) |
| Lo schermo non si spegne di notte (dopo l’ora di fine del timer) | Verifica se lo schermo è nero. Se lo è, il tempo di spegnimento dello schermo del dispositivo è impostato su «Mai». Impostalo tra 1 e 30 minuti in «Impostazioni» → «Display» («Timer» nel §5). Se non è nero, verifica nella schermata del timer che «Usa il timer» e quel giorno siano selezionati e che l’ora del dispositivo sia corretta |
| La presentazione non compare all’accensione del dispositivo anche se si è dentro una fascia di inizio | Attendi circa 2 minuti. Se continua a non comparire, la funzione di risparmio batteria del dispositivo la sta bloccando (HUAWEI, ecc.). Tocca «Apri impostazioni di avvio automatico» nella schermata del timer, oppure consenti l’«Avvio automatico» di questa app in «Impostazioni» → «Batteria» → «Avvio app» o simile («Timer» nel §5). Finché non lo consenti, apri l’app una volta dopo l’accensione del dispositivo, e lo schermo si accenderà dalla successiva ora di inizio |
| La presentazione non compare la mattina (all’ora di inizio) | Su Android 10 e successivi, verifica se la schermata del timer mostra «Per accendere lo schermo all’ora di inizio…» e, in tal caso, tocca il pulsante per consentirlo. Verifica anche nella schermata del timer che «Usa il timer» e quel giorno siano selezionati e che l’ora del dispositivo sia corretta |
| Dopo aver scelto «Mostra gli eventi di oggi», l’elenco degli account o gli eventi non compaiono | In «Impostazioni» → «Account» → «Google», verifica che la sincronizzazione di «Calendario» sia attiva per quell’account. Subito dopo l’accesso, attendi alcuni minuti e scegli di nuovo. Se gli eventi di oggi non compaiono nemmeno nell’app del calendario, la sincronizzazione del dispositivo è ferma; apri quell’account e tocca «Sincronizza ora» («Eventi di oggi» nel §5). Se gli eventi compaiono nell’app del calendario ma non qui, verifica che il calendario sia impostato per essere «mostrato» nell’app del calendario |
| Compare «Impossibile mostrare gli eventi perché manca l’autorizzazione a leggere il calendario» (Android 6.0 e successivi) | Tocca di nuovo «Eventi: Disattivati», scegli «Mostra gli eventi di oggi» e tocca «Consenti». Se avevi scelto «Non chiedere più», consenti «Calendario» in «Impostazioni» → «App» → «ReusePhotoFrame» → «Autorizzazioni» |
| Gli eventi non compaiono su un dispositivo meno recente (Android 4.x) | La sincronizzazione del calendario dell’account Google ha funzionato anche su un dispositivo Android 4.3 (2026-12-08). Ma se la sincronizzazione automatica è disattivata, gli eventi non arrivano. Attivala in «Impostazioni» → «Account», oppure tocca «Aggiorna» nel menu dell’app del calendario. Verifica che gli eventi di oggi si vedano nell’app del calendario. Se non riesci ad aggiungere un nuovo account, scegline uno già presente sul dispositivo («Eventi di oggi» nel §5) |
| Il manuale d’uso o l’informativa sulla privacy di «Informazioni su questa app» non si apre e compare «La connessione non è privata» o simile (dispositivi precedenti ad Android 7.1) | I dispositivi meno recenti non possono verificare il certificato del sito che ospita le pagine (GitHub Pages) (verificato con Chrome su un dispositivo Android 4.3 il 2026-12-09. Non è un problema dell’app; vedi l’avviso mostrato prima dell’apertura). Apri le stesse pagine ([Manuale d’uso](https://publicappssuu.github.io/ReusePhotoFrame-Docs/it/manual/), [Informativa sulla privacy](https://publicappssuu.github.io/ReusePhotoFrame-Docs/it/privacy-policy/)) nel browser di uno smartphone o di un computer |
| Alcuni video non vengono mostrati | I video che il dispositivo non può riprodurre vengono saltati (§1, §5). I dispositivi meno recenti potrebbero non riprodurre i video di smartphone recenti (H.265, ecc.). Convertili in mp4 H.264 su un computer, ad esempio |

## 7. Foto e informazioni personali
{: id="7-foto-e-informazioni-personali"}

Per i dettagli, vedi l’[Informativa sulla privacy](https://publicappssuu.github.io/ReusePhotoFrame-Docs/it/privacy-policy/) (si può aprire anche da «Informazioni su questa app» nella schermata delle impostazioni).

- Questa app **legge soltanto** le foto e i video. Non li modifica né li elimina mai
- Le foto e i video non vengono inviati fuori dal dispositivo (su Internet)
- Le impostazioni, come le posizioni scelte, non sono incluse nei backup di Android (nel cloud o nel trasferimento a un nuovo dispositivo). Sceglile di nuovo su un nuovo dispositivo
- Il nome utente e la password del NAS sono conservati all’interno di questa app (non cifrati; §4). Se accedi con **un utente del NAS che può solo leggere le foto**, le foto sul NAS non possono essere eliminate né modificate anche se i dati di accesso trapelano dal dispositivo
- L’app comunica con il NAS solo all’interno della rete locale di casa. Nulla viene inviato su Internet
- Gli eventi di oggi vengono **solo letti** dal calendario del dispositivo (gli eventi non vengono mai aggiunti né eliminati). Gli eventi e i nomi degli account non vengono inviati fuori dal dispositivo. L’accesso a Google avviene nelle schermate di Android, e questa app non vede mai la password
- I video del NAS vengono riprodotti tramite un relay all’interno dell’app. Il relay **è raggiungibile solo dall’interno di questo dispositivo**, quindi le altre app non possono leggere i contenuti del NAS
