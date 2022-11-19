# Scelta database
Il database scelto è un **_"oracle autonomous transactional database"_**, ha 20GB di storage e il collegamento viene effettuato tramite connessione SQL e l'autenticazione è basata su **_"Mutual TLS (mTLS)"_**. 

Il database è stato scelto perché è un database gestito dai server Oracle, non necessita quindi un installazione locale e non utilizza risorse del server, che è comunque nella stessa server-farm di Oracle, la latenza è quindi ridotta al minimo. Inoltre questo database richiede un alto livello di sicurezza, utilizzando file-chiave oltre alle classiche credenziali, ed è stato progettato per gestire continue transazioni e cambiamenti dei dati, esattamente quello che serve per un'applicazione dove vengono inseriti e modificati a comando dell'utente nuovi debiti per gli atri utenti.


# Struttura DATABASE
La struttura del database come dichiarazione SQL: [DichiarazioneSQL.txt](https://github.com/Eyrtxnuo/Progetto/files/9891515/DichiarazioneSQL.txt)

## Diagramma E/R:
![Diagramma E/R](https://lucid.app/publicSegments/view/129a250e-a6af-48db-8c85-d3af41c1f856/image.jpeg)

## Tabelle:
* ### Users 
  * USERNAME: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], UNIVOCO, NECESSARIO, usato come username di accesso e identificazione.
  * NAME: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, nome conveniente alla visualizzazione del profilo
  * SURNAME: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, cognome conveniente alla visualizzazione del profilo
  * PSSW_HASH: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, verrà salvata la password criptata dalla registrazione, usato durante il login per verificare la correttezza delle credenziali di login.
  * ID: Valore numerico intero [NUMBER], AUTO INCREMENTATO, contatore univoco dell'utente, usato nel database come chiave primaria
* ### DEBTS
  * DEBTOR: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, usato come chiave esterna collegata a "Users", rappresenta l'user che ha il debito (deve soldi).
  * CREDITOR: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, usato come chiave esterna collegata a "Users", rappresenta l'user creditore del debito (ha prestato soldi).
  * VALUE: Numero decimale con 2 cifre decimali e 15 cifre intere [NUMBER(15,2)], NECESSARIO, somma (in euro) del debito.
  * DESCRIPTION: Stringa con lunghezza massima 1024 caratteri [VARCHAR2(1024)], Descrizione scritta dall'utente per ricordare il debito.
  * ID: Valore numerico intero [NUMBER], AUTO INCREMENTATO, contatore univoco del debito, usato nel database come chiave primaria.
  * CREATED_AT: Valore Timestamp(data e ora) [TIMESTAMP], AUTOMATICO, Timestamp della transazione, generato automaticamente dal database all'inserimento.
  * GROUP_ID: Valore numerico intero [NUMBER], SE PRESENTE rappresenta il gruppo del debito, e il debito deve essere mostrato solo nel gruppo, SE NULLO il debito è considerato una transazione diretta tra utenti.
* ### GROUPS
  * ID: Valore numerico intero [NUMBER], AUTO INCREMENTATO, id univoco del gruppo, usato nel database come chiave primaria.
  * GROUPNAME: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, usato come nome del gruppo per la visualizzazione.
  * CODE: Stringa [VARCHAR2], AUTOMATICO, UNIVOCO, Codice univoco usato per l'invito e l'identificazione del gruppo da parte degli utenti.
  * DESCRIPTION: Stringa con lunghezza massima 1024 caratteri [VARCHAR2(1024)], Descrizione scritta dall'utente per gli altri utenti.
* ### GroupMembers ( CHIAVE PRIMARIA COMPOSTA DA USERNAME E GROUPID )
  * USERNAME: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, usato per identificare l'user che è nel gruppo.
  * GROUPID: Valore numerico intero [NUMBER], NECESSARIO, specifica il gruppo a cui l'user fa parte.
* ### FRIENDSHIPS( CHIAVE PRIMARIA COMPOSTA DA USERNAME E GROUPID )
  * USER1: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, usato per identificare il primo user, chi ha aggiunto l'altro.
  * USER2: Stringa con lunghezza massima 100 caratteri [VARCHAR2(100)], NECESSARIO, usato per identificare il secondo user.
  * CREATED_AT: Valore Timestamp(data e ora) [TIMESTAMP], AUTOMATICO, Timestamp dall'aggiunta amici, generato automaticamente dal database all'inserimento.

# Collegamento PHP
Il database viene gestito dal server, tramite il codice **PHP**, utilizzando il plugin OCI8, e un Wallet di autenticazione privato.



Esempio di connessione con il database [PHP]:

`$conn = oci_connect(getenv("DB_USERNAME"), getenv("DB_PASSWORD"), getenv("DB_DATABASE") /*Aggiungi: ",'AL32UTF8' per supporto unicode e EMOJI*/);`

Esempio di esecuzione QUERY [PHP]:

`$stid = oci_parse($conn, 'SELECT * FROM "Users" WHERE Username = :usrn');` Scrivi la query, impostando i campi variabili come ":nome"

`oci_bind_by_name($stid, ':usrn', $username);` Usa questo comando per ogni campo variabile per rimpiazzare quel campo con il valore voluto, grazie a questo comando il valore non sarà considerato come comando, rendendo così inefficaci gli attacchi di tipo SQL-Injection.

`oci_execute($stid);` Esegue la query sul database

`oci_fetch($stid);` Carica il prossimo risultato nell'elemento oci_result().

`oci_result($stid, 'USERNAME');` Prende il campo dal nome, dal risultato caricato con oci_fetch()

