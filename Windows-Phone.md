# Guida rapida per l'installazione dell'ambiente di sviluppo per Windows Phone 8.0#

######Requisiti di Sistema:######
1. Windows 8.1 Pro (Versioni client di Windows 8 a 64 bit (x64) )

######Hardware:######
1. 6.5 GB di spazio libero su disco rigido
2. 4 GB di RAM
3. CPU a 64 bit (x64)

######Emulatore di Windows Phone 8.0######
1. Windows 8.0 Pro o Versione successiva
2. Richiede un processore che supporti SLAT (Second Level Address Translation)

######Ambinte di Sviluppo:######
1. Microsoft Visual Studio 2012 Professional, Premium o Ultimate (o versioni successive)
2. Microsoft Blend
3. Windows Phone SDK 8.0

######Linguaggio di Programmazione:######
1. C#


##Installazione dell'SDK##
Prima di installare l'SDK, è necessario avere sul proprio computer Microsoft Visual Studio 2012 Professional, Premium o Ultimate (o versioni successive). Inoltre, con Visual Studio 2012 è stato introdotto Blend for Visual Studio, che fornisce funzionalità di progettazione avanzate per app destinate a Windows Store e Windows Phone. Se non si possiede Blend sul proprio computer allora è possibile scaricare questo tool tramite un aggiornamento gratuito offerto da Microsoft, l'Update 2. Per quanto riguarda invece Microsoft Visual Studio 2013, Blend è installato nel momento d'installazione del software.
Blend è un insieme di strumenti di progettazione che è possibile utilizzare per costruire visivamente applicazioni per Windows Store utilizzando JavaScript, VB, C # o C+ +.
Utilizzando Blend in combinazione con Visual Studio, è possibile usufruire dei tool di design HTML e XAML per personalizzare più rapidamente e facilmente l'aspetto della vostra applicazione.
È possibile concentrarsi sulla costruzione di tipo visiva bottup up della vostra applicazione, che comprende la struttura, il layout, la visualizzazioni dei dati, e l'aspetto dell'applicazione, invece di concentrarsi sulla sintassi del codice. Con Blend, è possibile creare una nuova applicazione per Windows Store utilizzando uno dei modelli built-in di progetto XAML, o aprire un'applicazione già esistente creata con Visual Studio.

####Per l'installazione dell'SDK si possono seguire i seguenti passi:####
1. Visitare il sito [Windows Phone SDK 8.0](http://www.microsoft.com/it-it/download/details.aspx?id=35471) e scegliere la
versione nella lingua desiderata, facendo poi click sul pulsante Scarica per scaricare il file Wpexpress_full.exe e seguire le istruzioni per l'installazione.
2. Se nel computer è installato una delle tre versioni sopra elencate di Visual Studio, Windows Phone SDK eseguirà l'installazione di tutti gli elementi necessari. In alternativa, verrà installato e creato un collegamento per Visual Studio Express per Windows Phone. A questo punto sarà possibile fare click sull'applicazione per avviarla e creare l'app di Windows Phone 8.0.
3. Se si prova a eseguire un progetto nell'emulatore di Windows Phone e Hyper-V non è abilitato, verrà richiesto di abilitare Hyper-V.
4. Per abilitare Hyper-V, è necessario andare in Pannello del Controllo, Programmi e Funzionalità, Attiva o Disattiva Funzionalità di Windows e selezionare la casella Hyper-V. Se non è possibile selezionare la casella di Hyper-V, questo significa che è necessario abilitare nelle impostazioni del Bios del proprio computer la tecnologia di virtualizzazione. Quindi riavviare il computer, accedere al Bios e abilitare virtualization technology, successivamente si può procedere infine all'attivazione di Hyper-V come sopra indicato.

![h_v.png](https://bitbucket.org/repo/d7g6gx/images/3402480444-h_v.png)


##Creare un'app per Windows Phone con Visual Studio##
####Per creare un'applicazione con Visual Studio è necessario seguire i seguenti passi:####
1. Aprire Visual Studio e andare su File, Nuovo Progetto. Qui si apre una finestra con i possibili progetti da realizzare con Visual Studio.
2. Su Modelli, fare click su Visual C#, Windows Phone e qui selezionare il primo elemento della lista, quindi Applicazione per Windows Phone.
3. Scegliere il nome e la cartella di destinazione del progetto e premere Avanti.
4. Si aprirà una finestra chiedendo la piattaforma desiderata. Scegliere Windows Phone OS 8.0 e poi Avanti.
5. Ora si è pronti per la realizzazione dell'applicazione. A destra ci sarà la parte grafica  in modo visivo e a sinistra la corrispondente parte in codice C#. Per testare l'applicazione è necessario far partire l'emulatore facendo click in alto su Emulator WVGA 512MB(IT). In alternativa, è possibile eseguire l'applicazione sul dispositivo mobile attaccato al proprio personal computer tramite cavo USB, ovviamente dopo averlo sbloccato sul sito della Microsoft. Questa procedura avviene generalmente la prima volta quando si cerca di far eseguire l'applicazione con Visual Studio.

![vs_1_1.jpg](https://bitbucket.org/repo/d7g6gx/images/2235498296-vs_1_1.jpg)

![vs_2.png](https://bitbucket.org/repo/d7g6gx/images/3331239080-vs_2.png)

##Creare o Importare un'app per Windows Phone su Blend##
####Per creare un'applicazione con Blend è necessario seguire i seguenti passi:####
1. Aprire Blend e scegliere se aprire un progetto già esistente creato con Visual Studio oppure creare un nuovo progetto.
2. Se si desidera realizzare un nuovo progetto, fare click su Nuovo e si aprirà la finestra del Nuovo Progetto dove si dovrà scegliere Windows Phone e poi Applicazione per Windows Phone, precisando in basso il nome dell'applicazione assieme al percorso di destinazione, linguaggio di programmazione e la versione, e poi premere Avanti.
3. Se invece si desidera aprire un progetto già creato precedentemente con Visual Studio allora basta semplicemente cliccare col tasto destro del mouse sul nome del progetto che si trova nel Menu Explorer a sinistra e poi fare click su Apri con Blend.
4. Si aprirà la schermata dell'applicazione dove nel content panel principale ci sarà la view dell'applicazione, a sinistra la toolbox con i strumenti disponibili e a destra le proprietà di ogni elemento che si desidera inserire nella propria applicazione. Inoltre è possibile effettuare modifiche direttamente sul codice aprendo i file direttamente dal Menu Explorer del progetto che si trova a sinistra.

![blend_1.png](https://bitbucket.org/repo/d7g6gx/images/4186446955-blend_1.png)
