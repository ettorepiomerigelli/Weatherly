# Weatherly

App Android in Kotlin che mostra il meteo della posizione attuale e tiene uno storico delle località visitate, con mappa e foto per ogni luogo.

## Funzionalità

- Meteo in tempo reale della posizione GPS tramite le API di OpenWeatherMap, con descrizioni in italiano e animazioni in base alle condizioni e all'ora del giorno.
- Salvataggio delle rilevazioni in uno **storico locale** (database Room), consultabile anche offline.
- Pagina di dettaglio per ogni località con **mappa OpenStreetMap** (osmdroid) e marker sulla posizione.
- Possibilità di scattare o scegliere una **foto** da associare a ogni località.

## Architettura e tecnologie

- **Kotlin**, Android SDK 34 (min SDK 26), View Binding, Material Components
- **Retrofit + Gson** per le chiamate REST
- **Room** per la persistenza locale, con DAO e `Flow`
- **Coroutines** e Lifecycle (LiveData/ViewModel KTX) per le operazioni asincrone
- **osmdroid** per le mappe, conforme alla Tile Usage Policy di OpenStreetMap (User-Agent identificativo e attribuzione)
- **Lottie** per le animazioni
- Gestione dei permessi di posizione e fotocamera a runtime
- Chiave API fuori dal codice sorgente, iniettata in fase di build tramite `BuildConfig`

## Come eseguirla

1. Crea una chiave gratuita su [openweathermap.org](https://openweathermap.org/api).
2. Aggiungi nel file `local.properties` (non versionato) la riga:
   ```
   OPENWEATHER_API_KEY=la_tua_chiave
   ```
3. Apri il progetto in Android Studio ed esegui la configurazione `app` su un emulatore o un dispositivo.

## Crediti

Dati meteo © [OpenWeather](https://openweathermap.org) · Mappe © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
