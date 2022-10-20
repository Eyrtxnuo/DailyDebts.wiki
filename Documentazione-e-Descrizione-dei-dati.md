# Dati da memorizzare
* ### Dati degli Account:
   * **Username**: Univoco(Chiave Primaria), campo: Testo Breve. Username univoco usato per l'accesso, no caratteri speciali, _necessario_.
   * **Nome**: Campo: Testo Breve. Nome mostrato agli altri utenti, _necessario_.
   * **Cognome** Campo: Testo Breve. Cognome mostrato agli altri utenti, _necessario_.
   * **Immagine Profilo** Campo: File allegato. Immagine profilo eventuale dell'account, mostrato agli altri utenti.
   * **Password** _(Criptata)_ Campo: Testo Breve. Password salvata in modo sicuro, con algoritmo di hashing Argon2id, _necessario_.
* ### Dati dei Debiti:
   * **Debitore**: Campo: Account. Account debitore del debito, chi deve i soldi al **Creditore**, _necessario_.
   * **Creditore**: Campo: Account. Account creditore, chi deve ricevere  i soldi dal **Debitore**, _necessario_.
   * **Somma**: Campo: Valuta. La somma che compone il debito, _necessario_.
   * **Pagato**: Campo: Valuta. La somma che è già stata rimborsata, non può superare la **Somma** del debito.
   * **Gruppo**: Campo: Gruppo. Se il campo è riempito allora il debito deve essere gestito come debito nel gruppo, se è vuoto come debito diretto tra le persone.
* ### Dati dei Gruppi:
   * **ID**: Univoco(Chiave Primaria), Campo: Numero. ID numerico randomico generato a random, usato per invitare gli utenti al gruppo.
   * **Nome del Gruppo**: Campo: Testo Breve. Il nome del gruppo mostrato agli utenti, _necessario_.
   * **Descrizione**: Campo: Testo. Eventuale descrizione del gruppo.
   * **Immagine Gruppo** Campo: File allegato. Immagine eventuale del gruppo, mostrato agli utenti.
   * **Componenti dei gruppi**: Tabella:
       * ID gruppo
       * ID utente

# Funzioni
* ### Registrazione account:
    > Creazione di account con **Nome del Gruppo**, **Descrizione**, ed eventuale **Immagine Profilo**.
      La password viene criptata con argon2id per salvarla in modo sicuro in un database.
* ### Creazione gruppo:
    > Creazione di gruppo con **Username**, **Nome**, **Cognome**, **Password**, ed eventuale **Immagine Profilo**.
      Verrà generato un ID univoco casuale per l'invito di amici al gruppo
* ### Invito Utente al gruppo:
    > Invito di utenti al gruppo, tramite **Username** e selezionando un tuo gruppo, o tramite ID del gruppo.
* ### Aggiunta debito:
    > Aggiunta di debito a gruppo o persona, inserendo la **Somma**.