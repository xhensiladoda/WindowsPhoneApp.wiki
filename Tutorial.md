#Tutorial per realizzare un'applicazione per Windows Phone#
In questa pagina saranno descritti i passi fondamentali per la realizzazione di un’applicazione per Windows Phone.
Se non avete pronto l'ambiente di sviluppo che include Visual Studio e Blend, allora dovete guardare [Ambiente di Sviluppo per Windows Phone](https://github.com/xhensiladoda/WindowsPhoneApp/wiki/Windows-Phone).

L’applicazione ha lo scopo di poter visualizzare una mappa geografica e anche di poter scattare una foto che eventualmente potrebbe essere utilizzata a seconda delle necessità. Per fare questo è importante aggiungere queste funzionalità al progetto. Andare quindi Properties e aprire il file *WMAppManifest.xml*. Poi andare in Funzionalità e selezionare **ID_CAP_ISV_CAMERA**, **ID_CAP_LOCATION**, **ID_CAP_MAP**, **ID_CAP_MEDIALIV_PHOTO**.


![p_2.png](https://bitbucket.org/repo/d7g6gx/images/1303846626-p_2.png)


Innanzitutto, i file dove andremo a lavorare saranno XAML e CS (estensione di file C#). Tramite XAML è possibile quindi realizzare l’interfaccia utente definendo elementi quali controlli, testo, immagini, forme, animazione e così via. Poiché il linguaggio XAML è dichiarativo, esso richiede l'aggiunta di codice per aggiungere logica di runtime all'applicazione. Questa parte sarà realizzata in C# e permette all’applicazione di essere eseguita e rispondere alle interazioni utente.

Generalmente, per facilità di realizzazione, la parte di visualizzazione dell’applicazione è realizzata tramite Blend, quella di codice C# invece tramite Visual Studio. Ci si può spostare da Visual Studio a Blend con estrema facilità.

* Da Visual Studio a Blend: fare click con il tasto destro sul progetto e poi *Apri in Blend*.
* Da Blend a Visual Studio: fare click con il tasto destro sul progetto e poi *Modifica in Visual Studio*.

È ovvio che per vedere le modifiche effettuate con Blend su Visual Studio è necessario prima salvare, e poi sarà tutto riportato automaticamente, e viceversa.

Il primo obiettivo che vogliamo raggiungere è quello di poter avere un determinato *form* che una volta premuto ci potrà visualizzare una mappa geografica.
Per fare questo è stato scelto il controller ***HyperLinkButton***. Per inserire un controller, nel caso in cui la tabella con tutti gli elementi non sia aperta, cliccare nella barra degli strumenti l’icona con le doppie frecce per aprirla e poi andare nella sezione *Controlli* ed aprirla cliccando *Tutti*. Qui avrete la lista di tutti i controlli disponibili e troverete anche l’*HyperLinkButton*. Per evitare di scorrere tuta la *view* potete digitare nella barra di ricerca che si trova in alto il nome del controller.


![hyperlinkbutton.png](https://bitbucket.org/repo/d7g6gx/images/2479594942-hyperlinkbutton.png)


Una volta personalizzato il controller, si può passare alla sua funzionalità in base a come vogliamo che esso si comporti al momento di click dell’utente. Nel nostro caso vogliamo visualizzare la mappa. Per modificare direttamente da Blend il codice .xaml cliccare col tasto destro sul controller e poi selezionare V*isualizza Origine*.
Quindi, supponendo di avere pronta la pagina per la visualizzazione della mappa (questa la creeremo successivamente e sarà un altro documento .xaml) ci sono principalmente due modi per dire ad un *HyperLinkButton* di spostarsi in una nuova pagina, ed è aggiungendo nel tag
```
#!xaml

Click="Map_function"
```
oppure
```
#!xaml
NavigateUri="/Map.xaml"

```

Nel nostro caso abbiamo scelto la seconda opzione personalizzando il controller tramite l’inserimento di un’icona come sfondo.
```
#!xaml
<HyperlinkButton HorizontalAlignment="Left" Margin="121,67,0,0" VerticalAlignment="Top" Height="181" Width="211" NavigateUri="/MapPage.xaml">
      <HyperlinkButton.Background>
            <ImageBrush Stretch="Uniform" ImageSource="recherche_internet.png"/>
      </HyperlinkButton.Background>
</HyperlinkButton>


```

La figura seguente mostra la nostra prima pagina personalizzata.


![wp_ss_20140317_0002.jpg](https://bitbucket.org/repo/d7g6gx/images/140785332-wp_ss_20140317_0002.jpg)


Adesso che il nostro controller sa cosa deve fare, possiamo partire a definire la mappa.
Creiamo, quindi una pagina *Map.xaml* (Tasto destro sul progetto in Visual Studio, poi *Aggiungi > Nuovo Elemento > Nuovo Controllo Windows Phone*).

Per poter creare questo documento è stato utilizzato un toolkit apposito che è necessario installare in Visual Studio seguendo il procedimento descritto nella seguente pagina web [WindowsPhoneToolkit](http://blogs.windows.com/windows_phone/b/wpdev/archive/2012/11/20/windows-phone-toolkit-overview.aspx)

Una volta installato possiamo proseguire per definire il documento *Map.xaml*. In particolare includiamo nel file in alto i seguenti riferimenti per la mappa:

```
#!xaml

xmlns:toolkit="clr-namespace:Microsoft.Phone.Maps.Toolkit;assembly=Microsoft.Phone.Controls.Toolkit"
xmlns:maps="clr-namespace:Microsoft.Phone.Maps.Controls;assembly=Microsoft.Phone.Maps"
```

Aggiungiamo ora un Content Panel assieme ai tag necessari per la mappa, e cioè **Map** e **Toolkit**.

```
#!xaml
<Grid x:Name="ContentPanel" Grid.Row="1" Margin="12,0,12,0">
	<maps:Map x:Name="poiMap" HorizontalAlignment="Center" VerticalAlignment="Center" Height="768" Width="456">
		<toolkit:MapExtensions.Children>
			<toolkit:UserLocationMarker x:Name="deviceMarker" Visibility="Collapsed"/>
		</toolkit:MapExtensions.Children>
	</maps:Map>
</Grid>
```

Ovviamente una semplice mappa geografica può essere di poca utilità, motivo per cui essa generalmente può essere personalizzata a seconda delle esigenze, ad esempio inserendo dei punti d’interesse.
I punti d’interesse saranno recuperati da un web service facendo uso dell’architettura [REST](http://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) e i risultati saranno in formato [JSON](http://en.wikipedia.org/wiki/JSON)

È stata creata una classe apposita che implementa le chiamate API al web service. Prima è necessario creare un oggetto per poter effettuare le chiamate facendo uso della classe ***WebClient***. Successivamente si creano i diversi metodi di tipo asincrono utilizzando la classe ***Task***, anch’essa offerta da Microsoft.
Quindi, si crea una semplice classe *WebAPI.cs* e si definiscono i metodi, ad esempio:

```
#!c#
static class WebAPI
    {
        /** Indirizzo web del server */
        const string SERVER = @"http://hostname";
        /** URI rest API */
        const string API = @"/rest/";
        /** versione delle API */
        const string API_VER = @"1/";

        /**
         * Utility che crea un WebClient che accetta risultati di tipo <code>application/json</code>
         */
        private static WebClient createClient()
        {
            WebClient wc = new WebClient();
            wc.Headers["Accept"] = "application/json";
            return wc;
        }

        /**
         * Utility per ottenere in maniera asincrona i risultati delle chiamate alle WebAPI
         * tramite un oggetto <code>TaskCompletionSource</code>
         */
        private static void asyncResponseReceive(object sender, DownloadStringCompletedEventArgs e)
        {
            var tcs = e.UserState as TaskCompletionSource<string>;
            if (e.Error == null)
            {
                tcs.SetResult(e.Result);
            }
            else
            {
                tcs.SetException(e.Error);
            }
        }

	/** Methods go here */

		/**
         * Chiama in maniera asincrona il server e restituisce il risultato della funzione poi_update
         * @param devId: device id
         * @param incremental: <code>True</code> per le informazioni solo sui POI recenti, <code>False</code>
         * per le informazioni su tutti i poi
         */
        public static async Task<string> poi_update(string devId, bool incremental)
        {
            WebClient wc = WebAPI.createClient();
            // url da chiamare
            string url = SERVER + API + API_VER + "poi_update?device_id=" + devId + "&incremental=" + incremental;
            var tcs = new TaskCompletionSource<string>();
            wc.DownloadStringCompleted += new DownloadStringCompletedEventHandler(asyncResponseReceive);
            wc.DownloadStringAsync(new Uri(url), tcs);
            string result = await tcs.Task;
            return result;
        } 
    }

```

La funzione *poi_update* ritorna l’elenco dei punti d’interesse che andremo a inserire nella mappa. In modo simile sono state create altre web API per personalizzare la mappa ulteriormente con i dettagli dei punti d’interesse (foto, nome, particolarità).

È stato detto che i risultati riportati sono in formato JSON, perciò devono essere deserializzati. A questo proposito è stata creata una classe chiamata *Utils.cs* che utilizza la classe ***DataContractJsonSerializer*** che contiene il seguente metodo:

```
#!c#

/**
 * Deserializza una stringa formattata come un Array JSON in una lista di oggetti
 * @param json: stringa JSON
 * @param T: tipo di oggetti presenti nell'array JSON
 */
public static List<T> DeserializeJSONArray<T>(string json)
{
	var instance = Activator.CreateInstance<List<T>>();
	using (var ms = new MemoryStream(Encoding.Unicode.GetBytes(json)))
	{
		DataContractJsonSerializer deserializer = new DataContractJsonSerializer(instance.GetType());
		return (List<T>)deserializer.ReadObject(ms);
	}
}
```

I dati sono ritornati come una lista di oggetti di tipo T, ad esempio *PoI* (Points of Intereset, vedere in seguito).

Una volta che i dati sono deserializzati, è possibile creare una classe appropriata in modo da poterli gestire come semplici oggetti. Se il nostro punto d’interesse avesse un Id, una categoria e una data allora potremmo scrivere la classe in questo modo:

```
#!c#
class PoI
{
     /** Identificatore del PoI */
	[DataMember]
	public int idpoi { get; set; }
	/** Identificatore della  categoria */
	[DataMember]
	public int idcategory { get; set; }
	/** Data di creazione del PoI */
	[DataMember]
	public DateTime creation_date { get; set; }
	
	public PoI () {}
}

```

Una volta che abbiamo definito in modo corretto questo classi, dovremmo ritornare al documento *Map.xaml.cs* per chiamare i punti d’interesse nel momento di visualizzazione della mappa geografica.
La nostra funzione dei punti d’interesse dovrebbe assomigliare a qualcosa di questo tipo:

```
#!c#
private async void PrintPoi()
	{
		// chiamata alla WebAPI per la lista PoI
		string json = await WebAPI.poi_update("2", false);
		List<PoI> poiList = new List<PoI>();
		// recupera la lista dei PoI
		poiList = Utils.DeserializeJSONArray<PoI>(json);

		// chiamata alla WebAPI per la lista categorie
		json = await WebAPI.categories_update("1", false);
		List<Categoria> catList = new List<Categoria>();
		// recupera la lista delle categorie
		catList = Utils.DeserializeJSONArray<Categoria>(json);
			
		if (poiList.Count != 0){ /** visualizzo i PoI */ }     
     }
```

Qui sotto riportiamo una figura che mostra i nostri punti d'interesse.


![poi.jpg](https://bitbucket.org/repo/d7g6gx/images/1630757146-poi.jpg)


Adesso supponiamo che l’utente possa aggiungere un punto d’interesse tra i suoi checkin che vorrà visualizzare in seguito.

Innanzitutto i checkin non sono uguali per tutti, perciò è necessario salvare i dati dell’utente nel momento dell’accesso. Per risolvere questo problema si può utilizzare l’***ApplicationSettings*** della classe IsolatedStorageSettings che permette di memorizzare e recuperare in seguito determinati dati necessari per la corretta esecuzione dell’applicazione ([Store and Retrieve Application Settings Using Isolated Storage](http://msdn.microsoft.com/it-it/library/cc221360(v=vs.95).aspx))
Ad esempio, se abbiamo una classe responsabile per il login dell’utente allora potremmo salvare i suoi dati con una funzione simile:

```
#!c#
private async void GetId(String username,String password) 
{
	string json = await WebAPI.login(username, password);
	List<User> user = new List<User>();
	user = Utils.DeserializeJSONArray<User>(json);
	if (user[0].id != 0)
	{
		// salvo userID e userName in modo da ottenerli in avvii successivi
		if (!IsolatedStorageSettings.ApplicationSettings.Contains("userID"))
		{
			IsolatedStorageSettings.ApplicationSettings.Add("userID", user[0].id);
			IsolatedStorageSettings.ApplicationSettings.Add("userName", user[0].first_name);
		}

		IsolatedStorageSettings.ApplicationSettings["userID"] = user[0].id;
		IsolatedStorageSettings.ApplicationSettings["userName"] = user[0].first_name;
		IsolatedStorageSettings.ApplicationSettings.Save();

		NavigationService.Navigate(new Uri("/MainPage.xaml", UriKind.Relative));
	}
	else 
		MessageBox.Show("Username o Password errati");
}
```
Quindi abbiamo visto come poter salvare i dati in un applicazione in ambiente Windwos Phone.

Ritorniamo ora alla visualizzazione dei nostri checkin. Quando l’utente farà click nel controller responsabile per la visualizzazione allora sarà invocata una funzione apposita della classe, ad esempio *CheckInResult.xaml.cs* che prima verificherà se l’utente ha l’autorizzazione per visualizzare i checkin e poi in caso affermativo, mostrerà l’elenco. Per poter avere una lista di checkin scorrevole è stato utilizzato l’elemento ***LongListSelector*** nel file *CheckInResult.xaml* che avrà nel suo body qualcosa di simile:

```
#!xaml
<phone:LongListSelector x:Name="listacheckin" IsGroupingEnabled="False" HorizontalAlignment="Left" Height="634" VerticalAlignment="Top" Width="456">
    <phone:LongListSelector.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal">
				<Border Width="80" Height="80" Margin="35,0,10,0">
					<Image x:Name="imm" Source="{Binding immagine}" HorizontalAlignment="Left" Height="60" Margin="10,24,0,0" VerticalAlignment="Top" Width="60"/>
				</Border>
                <TextBlock FontSize="20" VerticalAlignment="Center">
                    <Run Text="{Binding nome}"/>
                    <Run Text="{Binding data}"/>
                </TextBlock>
            </StackPanel>
        </DataTemplate>
    </phone:LongListSelector.ItemTemplate>
</phone:LongListSelector>

```

Il corrispondente file *CheckInResult.xaml.cs* invece:

```
#!c#
protected async override void OnNavigatedTo(NavigationEventArgs e)
{
	int userid = (int)IsolatedStorageSettings.ApplicationSettings["userID"];
	// Chiamo l'API per visualizzare i checkin dell'utente registrato
	string json = await WebAPI.get_user_checkin("1", userid.ToString(), "True");
	List<CheckIn> checkin = new List<CheckIn>();
	checkin = Utils.DeserializeJSONArray<CheckIn>(json);
	// salvo i dettagli che andrò a visualizzare.
		ObservableCollection<CheckInDisponibili> checkin_trovati= new ObservableCollection<CheckInDisponibili>();
		
		//Salvo i dati in nella struct creata CheckInDisponibili per la visualizzazione.
		for (int i = 0; i < checkin.Count; i++)
		{
			checkin_trovati.Add(new CheckInDisponibili
			{ 
			  // descrizione=checkin[i].description,
			  nome = checkin[i].name,
			  immagine = checkin[i].GetImage(),
			  data = checkin[i].date.ToString(),
			  idpoi = checkin[i].idpoi.ToString()
			});
		}
	listacheckin.ItemsSource = checkin_trovati;	
}
```

Qui sotto è mostrata un'immagine che visualizza la lista dei checkin per un determinato utente.


![wp_ss_20140317_0005.jpg](https://bitbucket.org/repo/d7g6gx/images/3124364805-wp_ss_20140317_0005.jpg)

Ora vogliamo aggiungere alla nostra applicazione la possibilità di poter accedere al *task* della fotocamera. Per fare questo utilizziamo la classe ***CameraCaptureTask***. Il filme Camera.xaml avrà un Content Pannel per ospitare l’immagine appena scattata, ad esempio:

```
#!xaml
<Grid x:Name="LayoutRoot" Background="Transparent">
	<Button Content="Accesso Fotocamera" Height="72" HorizontalAlignment="Left" Margin="36,90,0,0" Name="camera_button" VerticalAlignment="Top" Width="389" Click="camera_button_click" Background="#BFE4CC79" />
	<Image Height="435" HorizontalAlignment="Left" Margin="36,244,0,0" Name="captured_image" Stretch="Fill" VerticalAlignment="Top" Width="389" />
</Grid>
```

Invece il file *Camera.xaml.cs* sarà simile a:

```
#!c#
public partial class Camera : PhoneApplicationPage
{
	//crea un oggetto CameraCaptureTask per l'accesso al task della fotocamera del dispositivo
	private CameraCaptureTask _camtask;
   
	public camera()
	{
		InitializeComponent();
		InitializeComponent();
		_camtask = new CameraCaptureTask();
		_camtask.Completed += TaskCompleted;
	}

	private void camera_button_click(object sender, RoutedEventArgs e)
	{   
		//avvio il task della fotocamera al click dell'utente
		_camtask.Show();
	}

	/*Questa funzione permette di salvare l'immagine nel dispositivo. */         
	private void TaskCompleted(object sender, PhotoResult photo_result)
	{
		byte[] _local_image;
		//se lo stream dei dati riguardo alla foto scattata non è nullo si prosegue con il salvataggio.
		if (photo_result.ChosenPhoto != null)
		{   
			//creo lo stream dove salvare i dati
			_local_image = new byte[(int)photo_result.ChosenPhoto.Length];
			//lo stream dei dati sarà salvato in _local_image
			photo_result.ChosenPhoto.Read(_local_image, 0, _local_image.Length);
			//mi posiziono all'inizio dello stream dei dati per il salvataggio
			photo_result.ChosenPhoto.Seek(0, System.IO.SeekOrigin.Begin);
			//effettuo la conversione in un formato compatibile e leggibile
			var bitmapImage = PictureDecoder.DecodeJpeg(photo_result.ChosenPhoto);
			//visualizzo nel panello una preview dell'immagine appena salvata
			captured_image.Source = bitmapImage;
		}
	}
	
}

```

Qui sotto è mostrata una figura dove c'è l'*HyperLinkButton* per l'accesso alla fotocamera e una *preview* di un'immagine catturata.


![wp_ss_20140320_0001.jpg](https://bitbucket.org/repo/d7g6gx/images/2254837174-wp_ss_20140320_0001.jpg)