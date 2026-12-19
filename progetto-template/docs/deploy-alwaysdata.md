# Pubblicare temporaneamente un progetto su AlwaysData Free

Questa guida descrive un solo flusso per pubblicare **un progetto alla volta**:

- il progetto viene sviluppato e provato localmente con Docker Compose;
- il codice viene trasferito su AlwaysData con SFTP;
- AlwaysData esegue PHP e Apache e ospita il database MariaDB;
- il sito usa la cartella `www/public` come radice web.

Il sito pubblico **non viene eseguito in un container**. Docker Compose resta
l'ambiente locale di sviluppo; sul server si trasferiscono i file PHP.
Questa guida presume che l'applicazione non usi `www/storage`, come indicato
per i progetti attuali.

## Prima di iniziare

Servono:

- un account AlwaysData Free;
- FileZilla Client installato sul computer;
- il progetto funzionante in locale;
- accesso alla cartella del progetto, per esempio `progetto-mario/`.

Il piano Free è indicato da AlwaysData per uso personale e ha risorse limitate:
1 GB di spazio, 256 MB di RAM, ¼ di CPU e due processi PHP simultanei. È adatto
a una dimostrazione didattica con poco traffico, non a un sito importante o a
dati riservati. Non pubblicare dati personali o password reali.

## 1. Prepara il progetto in locale

1. Scegli la cartella del progetto da pubblicare. In questa guida viene chiamata
   `progetto-mario`; sostituisci questo nome con quello reale.
2. Avvia il progetto seguendo la sezione **Avvio rapido** del suo README e
   verifica che funzioni nel browser.
3. Esegui questi comandi dalla cartella del progetto, come descritto nel
   README. Sostituisci `<PROJECT_NAME>` con il valore di `PROJECT_NAME` nel
   `.env`:

   ```bash
   docker compose up -d
   docker exec <PROJECT_NAME>_web composer install
   ```

   Il secondo comando crea `www/vendor/`, che è esclusa da Git ma serve al
   sito.
4. Verifica che esistano almeno:

   ```text
   progetto-mario/www/public/index.php
   progetto-mario/www/public/.htaccess
   progetto-mario/www/vendor/autoload.php
   ```

5. Controlla gli script in `progetto-mario/db-init/`. Lo script di esempio
   `02_seed.sql` crea l'utente `admin` con la password di prova `admin123`:
   sostituisci o rimuovi queste credenziali prima di pubblicare
   un'applicazione che consente il login.

Non caricare sul server il file `.env` locale. Contiene i valori usati da Docker
Compose e l'host `database`, che su AlwaysData non esiste.

## 2. Crea l'account AlwaysData

1. Registrati dal [sito AlwaysData](https://www.alwaysdata.com/en/offers/) e
   scegli il piano **Free**. Non inserire una carta di pagamento.
2. Annota il nome dell'account scelto. Lo userai per accedere al pannello, a
   SFTP e per identificare l'host MariaDB.
3. Nel pannello, annota l'indirizzo web AlwaysData assegnato all'account, che
   termina con `.alwaysdata.net`. Userai lo stesso indirizzo anche per i
   progetti successivi.
4. In **Environment → PHP**, imposta PHP **8.2** come versione predefinita.
   Il progetto richiede PHP 8.2 o superiore; la versione 8.2 corrisponde a
   quella usata dall'immagine locale. Le estensioni PDO e `pdo_mysql` sono
   disponibili nell'ambiente PHP standard di AlwaysData.

## 3. Crea il database e importa gli script SQL

Se il progetto non usa il database, questa sezione non è necessaria. Per un
progetto che usa MariaDB:

1. Nel pannello apri **Databases → MySQL** e crea un database MariaDB.
   Seleziona MariaDB 10.11, quando la versione è selezionabile, per avvicinarti
   a quella usata in locale.
2. Crea un utente per il database e assegnagli i permessi sul database appena
   creato. Non usare un utente amministrativo per l'applicazione.
3. Annota esattamente il nome del database, il nome utente e la password
   mostrati nel pannello. I nomi possono includere un prefisso dell'account.
4. Apri phpMyAdmin dal collegamento nel pannello, seleziona il database e usa
   la scheda **Import**:
   - importa `db-init/01_schema.sql`;
   - poi importa `db-init/02_seed.sql`.

   Se il progetto ha script SQL propri, importa quelli al posto degli esempi.
   Seleziona il database corretto prima di importare e non importare due volte
   lo script dei dati iniziali.

L'host del database ha questo formato:

```text
mysql-NOME_ACCOUNT.alwaysdata.net
```

La porta MySQL è `3306`. Usa il nome esatto indicato nel pannello se è diverso.
Non usare `database`, `localhost` o `MYSQL_ROOT_PASSWORD`: sono valori del
setup Docker locale.

## 4. Carica i file con SFTP

Useremo FileZilla con SFTP, non FTP non cifrato.

1. Nel pannello AlwaysData apri **Remote access → SSH/SFTP** e abilita
   l'accesso con password per l'utente SSH dell'account, se non è già abilitato.
2. In FileZilla apri **File → Site Manager → New site** e inserisci:

   | Campo | Valore |
   |---|---|
   | Protocol | `SFTP - SSH File Transfer Protocol` |
   | Host | `ssh-NOME_ACCOUNT.alwaysdata.net` |
   | Port | `22` |
   | User | l'utente SSH indicato nel pannello |
   | Logon Type | `Normal` |
   | Password | la password dell'utente SSH |

3. Connettiti e, nella parte remota di FileZilla, crea prima la cartella
   `deploy` e poi, al suo interno, la cartella del progetto:

   ```text
   /home/NOME_ACCOUNT/deploy/progetto-mario/
   ```

   Sostituisci `NOME_ACCOUNT` e `progetto-mario` con i valori reali.
4. Dalla parte locale, trascina la cartella `www` del progetto nella cartella
   remota appena creata. Il risultato deve essere:

   ```text
   /home/NOME_ACCOUNT/deploy/progetto-mario/www/public/index.php
   /home/NOME_ACCOUNT/deploy/progetto-mario/www/public/.htaccess
   /home/NOME_ACCOUNT/deploy/progetto-mario/www/vendor/autoload.php
   ```

5. Assicurati che FileZilla mostri e trasferisca i file nascosti: `.htaccess`
   inizia con un punto ed è necessario per le rotte dell'applicazione. In
   FileZilla attiva **Server → Force showing hidden files** e controlla che
   `.htaccess` sia presente nella cartella remota `www/public`.
6. Non caricare `.env`, `docker-compose.yml`, `.idea` o `db-data`. Carica
   `www/vendor/` anche se è esclusa da Git: è necessaria sul server. Non
   caricare `www/storage/`, che per questa guida non viene usata.

## 5. Configura l'applicazione sul server

Le credenziali MariaDB non devono essere salvate nel repository. Modifica
**solo la copia remota** di:

```text
/home/NOME_ACCOUNT/deploy/progetto-mario/www/conf/config.php
```

In FileZilla, fai clic destro sul file e scegli **View/Edit**; dopo averlo
salvato, conferma il caricamento della versione modificata sul server. Sostituisci
le definizioni di ambiente e database con i valori del pannello:

```php
define('APP_ENV', 'production');

define('DB_HOST', 'mysql-NOME_ACCOUNT.alwaysdata.net');
define('DB_NAME', 'NOME_ESATTO_DATABASE');
define('DB_USER', 'NOME_ESATTO_UTENTE');
define('DB_PASSWORD', 'PASSWORD_DATABASE');
```

Lascia invariata la definizione di `DB_CHAR`. Non aggiungere una seconda
definizione delle stesse costanti: sostituisci quelle già presenti. Se la
password contiene un apostrofo (`'`), nel codice PHP va scritto `\'`.

Questo file si trova in `www/conf`, mentre il sito esporrà solo `www/public`.
Quindi il file di configurazione non è raggiungibile direttamente dal browser.
Non scaricarlo, committarlo o caricarlo su GitHub dopo aver inserito le
credenziali. Se in seguito trasferisci di nuovo il codice, non sovrascrivere
questo file con la versione locale non configurata.

## 6. Crea il sito PHP

La cartella del sito deve esistere prima di configurare la radice web: l'aggiunta
di un sito nel pannello non crea automaticamente le cartelle.

1. Nel pannello apri **Web → Sites**.
2. Se esiste già un sito associato all'indirizzo AlwaysData dell'account,
   modificalo. Altrimenti scegli **Add a site**.
3. Usa l'indirizzo AlwaysData assegnato all'account e scegli il tipo di sito
   **PHP**.
4. Imposta come percorso del sito:

   ```text
   /home/NOME_ACCOUNT/deploy/progetto-mario/www/public
   ```

   Seleziona proprio `public`, non `www`: `conf`, `src`, `templates` e
   `vendor` devono rimanere fuori dalla radice web.
5. Salva il sito. Nelle impostazioni **SSL** abilita **Force HTTPS**.
   AlwaysData genera e rinnova automaticamente i certificati per gli indirizzi
   ospitati sui suoi server. La generazione può non essere immediata; se HTTPS
   mostra un errore di certificato, attendi e riprova prima di condividere
   l'indirizzo.

Il file `www/public/.htaccess` del progetto contiene le regole di riscrittura
usate da Slim; non sostituirlo con quello del server locale.

## 7. Verifica la pubblicazione

Apri l'indirizzo AlwaysData in HTTPS, per esempio:

```text
https://NOME_ACCOUNT.alwaysdata.net
```

Verifica che:

- venga mostrata la pagina iniziale del progetto;
- le rotte Slim funzionino anche ricaricando direttamente una pagina;
- le funzioni che usano il database riescano a leggere e scrivere;
- il browser non mostri errori PHP o avvisi di certificato.

Se ricevi un errore 500, consulta la sezione **Logs** del pannello AlwaysData
(log PHP e Apache). Controlla prima che PHP sia almeno 8.2, che
`www/vendor/autoload.php` sia stato caricato e che `.htaccess` sia presente.
Se la connessione al database fallisce, verifica in `config.php` host, nome,
utente e password: l'host locale `database` non è valido su AlwaysData.

## Pubblicare un altro progetto

Non serve cancellare l'account né creare un nuovo sito. Per mostrare un altro
progetto:

1. carica il nuovo progetto in una cartella remota distinta;
2. crea e importa il database del nuovo progetto;
3. aggiorna le credenziali nel suo `www/conf/config.php`;
4. modifica il percorso del sito esistente in **Web → Sites** affinché punti
   al nuovo `www/public`;
5. verifica il nuovo progetto all'indirizzo AlwaysData.

L'indirizzo pubblico resterà lo stesso e il sito mostrerà il progetto a cui
punta il percorso corrente. Dopo aver verificato il nuovo progetto, puoi
cancellare dal server la vecchia cartella e il vecchio database se non servono
più. La cancellazione del database è definitiva: esportalo prima se vuoi
conservarne i dati.

## Riferimenti ufficiali

- [Piano AlwaysData Free](https://www.alwaysdata.com/en/offers/)
- [Siti web](https://help.alwaysdata.com/en/docs/web-hosting/sites/)
- [Configurazione PHP](https://help.alwaysdata.com/en/docs/web-hosting/languages/php/configuration/)
- [Installare dipendenze con Composer](https://help.alwaysdata.com/en/docs/web-hosting/languages/php/packages/)
- [Connessione MariaDB](https://help.alwaysdata.com/en/docs/web-hosting/databases/mariadb/)
- [Accesso SSH/SFTP](https://help.alwaysdata.com/en/docs/web-hosting/remote-access/ssh/)
- [Certificati e HTTPS](https://help.alwaysdata.com/en/docs/web-hosting/sites/ssl-tls/)
