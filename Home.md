Welcome to the WindowsPhoneApp wiki!

# Git GUI #
Guida rapida all'utilizzo delle funzioni di Git GUI

## Inizializzare il repository remoto ##
1. Avviare Git GUI
2. Selezionare "Clona Archivio Esistente"
3. Inserire in "Posizione sorgente" l'indirizzo ``` https://bitbucket.org/davide_setti/appsdem ```
4. Inserire in "Directory di destionazione" l'indirizzo in cui verrà creata la directory in cui saranno salvati i file e premere "Clona"
5. Verranno richiesti (3 volte) username e password di Bitbucket: l'username si può scoprire passando il mouse sopra l'icona del profilo, la password va impostata nel profilo
6. Alla fine si aprirà l'interfaccia di gestione di Git GUI e la cartella selezionata sarà stata popolata

## Rimuovere le cartelle di compilazione dal controllo ##
1. Nella cartella di progetto aprire il file ``` .git/info/exclude ``` con un editor di testo
2. Aggiungere le seguenti righe e salvare
```
/Bin/*
/Bin
/obj/*
/obj
```
## Impostare Utente Git ##
Per eseguire operazioni di modifica Git richiede un utente.
###Per impostare l'utente:###
1. Aprire Git GUI ed aprire un archivio locale
2. Selezionare "Modifica/Opzioni..."
3. Compilare i campi "Nome Utente" ed "Indirizzo Email" per "Tutti gli archivi"
4. Premere "Salva"

## Ricevere ed Inviare modifiche ##
### Ricevere modifiche ###
1. Aprire con Git GUI l'archivio di progetto
2. Selezionare "Remoto/Recupera da/origin"
3. Selezionare "Fusione (Merge)/Fusione locale..."
4. Nella finestra di Merge selezionare "Duplicato locale di ramo remoto"
5. Selezionare "origin/master" e premere "Fusione (Merge)"

### Inviare modifiche ###
1. Aprire con Git GUI l'archivio di progetto
2. Selezionare nella sezione "Modifiche non preparate" i file modificati da inviare
3. Premere il pulsante "Prepara modificati"
4. Inserire nell'area di testo "Messaggio di Revisione" un commento **significativo** delle modifiche apportate
5. Premere il pulsante "Nuova Revisione" e poi il pulsante "Propaga (Push)"
6. Selezionare come "Remoto" l'archivio "origin"
7. Premere il pulsante "Propaga (Push)"

***In caso di conflitti in entrambi i casi seguire le indicazioni di Git su come procedere***