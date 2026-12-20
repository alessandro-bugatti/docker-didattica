# Condividere temporaneamente un progetto con GitHub Codespaces

Questa guida spiega come rendere visitabile **un solo progetto alla volta**
usando il repository GitHub e i container Docker già previsti dal progetto.
Non è un hosting permanente: l'applicazione è raggiungibile solo mentre il
Codespace è in esecuzione.

Il flusso è uno solo:

1. crei un Codespace dal tuo repository personale;
2. costruisci l'immagine PHP condivisa;
3. scegli una cartella progetto e avvii Docker Compose;
4. rendi pubblica **solo** la porta web dell'applicazione;
5. condividi il link generato da GitHub.

## Prima di iniziare: costi, durata e sicurezza

### Il piano gratuito e il metodo di pagamento

Gli account GitHub personali Free includono ogni mese **120 core-ore** e
**15 GB-mese di spazio** per Codespaces. Scegliendo una macchina da 2 core,
un'ora di Codespace acceso consuma 2 core-ore: se non usi altri Codespaces,
la quota equivale quindi a circa 60 ore di macchina accesa nel mese. La quota
è condivisa con gli altri Codespaces del tuo account.

Per usare questo flusso senza carta:

- crea il Codespace da un repository che appartiene al tuo account GitHub
  personale, non da un repository della scuola o di un'organizzazione;
- scegli una macchina **2 core**;
- quando GitHub mostra chi pagherà il Codespace, verifica che indichi il tuo
  account personale;
- non aggiungere un metodo di pagamento.

Senza un metodo di pagamento valido, GitHub blocca la creazione o la ripresa
dei Codespaces quando la quota inclusa è esaurita, invece di addebitare l'uso
extra. Se GitHub chiede un metodo di pagamento, fermati e non inserirlo. I
piani delle organizzazioni non hanno la quota gratuita personale: se nella
schermata compare un'organizzazione come titolare dei costi, non procedere con
quel repository.

Un Codespace fermo non consuma core-ore, ma il suo spazio continua a concorrere
alla quota di archiviazione. Eliminalo quando non ti serve più.

### Controlla il consumo e il rinnovo della quota

1. Accedi con lo stesso account personale che possiede il Codespace e apri
   [Impostazioni di fatturazione GitHub](https://github.com/settings/billing).
2. Nella sezione **Codespaces**, controlla le righe **Usage hours** e
   **Storage**. Ognuna mostra il consumo rispetto alla quota inclusa e una
   barra di avanzamento; espandi la riga per vedere altri dettagli.
3. La scheda mostra anche un conto alla rovescia, per esempio
   **Included quotas reset in 20 days**. La quota Codespaces si azzera all'inizio
   del nuovo ciclo mensile: per i prodotti a consumo GitHub il ciclo va dalle
   00:00 UTC del primo giorno del mese alle 23:59:59 UTC dell'ultimo giorno.

Per un account personale Free, confronta i valori mostrati con **120 core-ore**
e **15 GB-mese**. Se vuoi la percentuale numerica e non è mostrata, calcolala
dividendo il consumo per la quota: `core-ore usate / 120 × 100` e
`GB-mese usati / 15 × 100`. Il contatore delle ore misura core-ore: una
macchina a 2 core ne consuma due per ogni ora di attività. Il consumo può
aggiornarsi con un po' di ritardo.

Per ricevere un'email quando l'uso incluso arriva al 90% e al 100%, dalla stessa
pagina apri **Budgets and alerts** e attiva **Receive alerts when my included
usage reaches 90% and 100%**. Gli avvisi includono le quote Codespaces di
core-ore e spazio e non richiedono di creare un budget monetario.

La quota di spazio è cumulativa nel ciclo: eliminare un Codespace non riduce il
consumo già conteggiato nel mese in corso, ma ferma l'accumulo di nuovo spazio
da quel momento.

### Il link è pubblico solo mentre il Codespace è acceso

Il link pubblico permette a **chiunque lo conosca** di visitare l'applicazione
senza autenticarsi su GitHub. Non pubblicare dati personali, password reali o
informazioni riservate. Nel progetto-template il file
`db-init/02_seed.sql` crea l'utente di esempio `admin` con password
`admin123`: cambiala o rimuovi quell'utente prima di condividere un'applicazione
con una pagina di accesso. Se lo script è già stato eseguito, modificarlo non
cambia l'utente già presente nel database: aggiorna la password
nell'applicazione oppure non rendere pubblica la porta finché non hai risolto.

Per impostazione predefinita, un Codespace si arresta dopo 30 minuti di
inattività e ha una durata massima di 12 ore. Chiudere la scheda del browser
**non** lo arresta. Alla fine della presentazione dovrai fermarlo o eliminarlo
seguendo l'ultima sezione.

## Requisiti

Prima di procedere, verifica che:

- il repository GitHub personale contenga sia la cartella
  `docker-base-image/` sia la cartella del progetto da mostrare;
- il codice aggiornato sia già stato salvato e inviato su GitHub, sul ramo che
  userai per creare il Codespace;
- nella cartella del progetto siano presenti `docker-compose.yml`,
  `.env.example` e `www/composer.json`;
- tu abbia un account GitHub personale Free con quota Codespaces disponibile.

Un repository che contiene **solo** la cartella del progetto non basta: il
comando Docker deve poter leggere anche `docker-base-image/`. Se il progetto è
in un repository della scuola o dell'organizzazione, usa una copia personale
completa del repository. Non creare il Codespace finché la schermata di GitHub
non indica il tuo account personale come titolare dei costi.

In questa guida, `progetto-mario` è un esempio: sostituiscilo sempre con il
nome effettivo della cartella del tuo progetto.

## 1. Crea il Codespace

1. Apri su GitHub il repository personale che contiene il progetto e
   `docker-base-image/`.
2. Seleziona il ramo che contiene la versione da mostrare.
3. Premi **Code**, apri la scheda **Codespaces** e scegli **New with options**
   dal menu delle opzioni.
4. Nelle opzioni seleziona la macchina **2 core**.
5. Prima di creare il Codespace, controlla il messaggio che indica chi ne
   sosterrà i costi. Deve comparire il tuo account personale. Se compare
   un'organizzazione o GitHub chiede un metodo di pagamento, fermati.
6. Premi **Create codespace** e attendi che si apra l'editor nel browser.

Il terminale integrato si apre nella cartella principale del repository. I
comandi successivi sono scritti assumendo che tu li esegua da quel terminale.

## 2. Costruisci l'immagine PHP

Esegui questo comando **dalla cartella principale del repository**, non da
quella del progetto:

```bash
docker build -t didattica-php:latest ./docker-base-image
```

Attendi che il comando termini senza errori. L'immagine viene costruita una
volta nel Codespace e può essere riutilizzata se, più avanti, scegli un'altra
cartella progetto nello stesso Codespace.

## 3. Scegli il progetto e prepara `.env`

1. Entra nella cartella del progetto che vuoi mostrare:

   ```bash
   cd progetto-mario
   ```

2. Se in questa cartella non esiste già `.env`, crealo copiando il modello:

   ```bash
   cp .env.example .env
   ```

   Se `.env` esiste già, aprilo e controlla i valori invece di sovrascriverlo.
3. Nell'esplora file dell'editor apri `.env` e imposta i valori seguenti:

   | Variabile | Valore da usare |
   |---|---|
   | `PROJECT_NAME` | Un nome breve senza spazi, per esempio `progetto-mario` |
   | `PORT_HTTP` | `9080` |
   | `PORT_HTTPS` | `9443` |
   | `PORT_DB` | `3306` |
   | `PORT_ADMINER` | `8080` |
   | `MYSQL_HOST` | Lascia `database` |
   | `MYSQL_ROOT_PASSWORD` | Una password casuale, non usata altrove |
   | `MYSQL_DATABASE` | Un nome semplice per il database |
   | `MYSQL_USER` | Un nome semplice per l'utente del database |
   | `MYSQL_PASSWORD` | Un'altra password casuale, diversa dalla precedente |
   | `APP_ENV` | `production` |

   Lascia vuota `APP_BASE_PATH`, come nel file di esempio. Le password del
   database sono solo per questa dimostrazione: non riutilizzare password
   personali e non inserire spazi o a capo nei valori.
4. Salva il file. `.env` è escluso da Git: **non** aggiungerlo al repository e
   non incollarne il contenuto in chat o in una pagina web.

`MYSQL_HOST=database` è corretto: l'applicazione raggiunge MariaDB tramite la
rete interna di Docker Compose. Non cambiarlo in `localhost`.

## 4. Avvia il progetto e installa Composer

Assicurati che il terminale sia ancora nella cartella del progetto, poi esegui:

```bash
docker compose up -d
docker compose ps
docker compose exec web composer install
```

In `docker compose ps` i servizi `web` e `database` devono risultare avviati.
Il comando Composer installa le dipendenze in `www/vendor/`, che non è inclusa
nel repository. Gli script SQL in `db-init/` vengono eseguiti da MariaDB al
primo avvio del relativo database.

Se il progetto usa il database, attendi qualche secondo dopo il primo avvio
prima di provarlo: MariaDB deve terminare la propria inizializzazione. Se il
progetto richiede istruzioni SQL aggiuntive, segui quelle specifiche del
progetto prima di condividere il link.

## 5. Rendi pubblica solo la porta dell'applicazione

1. Nell'editor apri la scheda **PORTS** nel pannello inferiore.
2. Attendi che compaia la porta locale `9080`. Se non compare, premi
   **Add port**, inserisci `9080` e premi Invio.
3. Fai clic destro sulla riga della porta `9080`, scegli **Port Visibility** e
   poi **Public**.
4. Lascia private tutte le altre porte. In particolare, **non** rendere
   pubbliche `3306` (MariaDB), `8080` (Adminer) o `9443` (HTTPS locale).
5. Lascia il protocollo della porta `9080` su **HTTP**: Docker la collega alla
   porta HTTP 80 di Apache. GitHub fornisce comunque un link esterno HTTPS.
6. Usa l'icona per aprire la porta nel browser o per copiare il suo indirizzo.
   Condividi quell'indirizzo con gli altri studenti e con l'insegnante.

Non comporre il link a mano: copia quello mostrato nella scheda **PORTS**. Se
non puoi selezionare **Public**, una regola dell'organizzazione o dell'account
sta impedendo la condivisione pubblica; fermati e chiedi al docente, senza
rendere pubbliche altre porte.

## 6. Verifica e condividi la demo

Apri il link copiato dalla scheda **PORTS** e controlla che:

- venga mostrata la pagina iniziale;
- le pagine e gli indirizzi gestiti da Slim funzionino anche dopo aver
  ricaricato il browser;
- le funzioni che usano il database riescano a leggere e scrivere;
- non siano visibili dati personali o credenziali di prova note.

Se la pagina non si apre, torna nel terminale del progetto ed esegui:

```bash
docker compose ps
docker compose logs web --tail=80
docker compose logs database --tail=80
```

Controlla che la porta sia `9080`, che `web` e `database` siano avviati e che
Composer sia terminato correttamente. Per un errore di connessione al database,
verifica prima che `MYSQL_HOST` sia `database` e che tutte le variabili
`MYSQL_*` siano state salvate nel `.env` della cartella giusta.

Ricorda che l'indirizzo è pubblico: non è una password né un controllo di
accesso. Chiunque riceva il link può visitare l'applicazione finché la porta è
pubblica e il Codespace è acceso.

## Mostrare un altro progetto

Per passare a un altro progetto, riutilizza lo stesso Codespace invece di
crearne uno nuovo. Il Codespace deve contenere entrambe le cartelle progetto.

1. Nel terminale, dalla cartella del progetto attualmente avviato, ferma i
   container:

   ```bash
   docker compose down
   ```

2. Raggiungi la cartella del nuovo progetto. Se le cartelle sono entrambe nella
   radice del repository, il comando sarà simile a:

   ```bash
   cd ../progetto-lucia
   ```

3. Prepara e controlla il `.env` del nuovo progetto come descritto sopra.
4. Avvia il nuovo progetto e installa le sue dipendenze:

   ```bash
   docker compose up -d
   docker compose exec web composer install
   ```

Il vecchio progetto resta nel repository ma non è più servito. Il link della
porta `9080` mostrerà il nuovo progetto quando il suo container web sarà
avviato. `docker compose down` conserva il volume del database del vecchio
progetto nel Codespace; non usarlo per dati importanti o riservati.

## Ferma o elimina il Codespace

Quando finisce la presentazione, arresta il Codespace: chiudere la scheda del
browser non basta.

1. Apri <https://github.com/codespaces>.
2. Trova il Codespace usato per la demo e premi il menu **...** accanto al suo
   nome.
3. Scegli **Stop codespace**. Il sito non sarà più raggiungibile; per una nuova
   dimostrazione dovrai riaprire il Codespace e avviare di nuovo Docker Compose.

Se non ti serve più l'ambiente, dalla stessa pagina scegli **Delete codespace**.
La cancellazione elimina l'ambiente, il file `.env` e i database locali. Prima
di cancellare, invia su GitHub tutte le modifiche al codice che vuoi
conservare. Il codice già salvato nel repository GitHub non viene cancellato.

Fermare un Codespace interrompe il consumo di core-ore, ma non quello di spazio:
eliminalo quando hai concluso la demo e non devi più conservarne l'ambiente.

## Riferimenti ufficiali GitHub

- [Costi e quote gratuite di GitHub Codespaces](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces)
- [Controllare l'uso incluso di Codespaces](https://docs.github.com/en/codespaces/troubleshooting/troubleshooting-included-usage)
- [Visualizzare l'uso dei prodotti a consumo](https://docs.github.com/en/billing/how-tos/products/view-productlicense-use)
- [Cicli di fatturazione](https://docs.github.com/en/billing/concepts/billing-cycles)
- [Avvisi per quote incluse](https://docs.github.com/en/billing/concepts/budgets-and-alerts#included-usage-alerts)
- [Creare un Codespace da un repository](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository)
- [Inoltrare e condividere una porta](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace)
- [Ciclo di vita e timeout di un Codespace](https://docs.github.com/en/codespaces/about-codespaces/understanding-the-codespace-lifecycle)
- [Fermare e riavviare un Codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/stopping-and-starting-a-codespace)
