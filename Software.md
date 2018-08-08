## Librerie utilizzate
* [TinyGPS++](https://github.com/mikalhart/TinyGPSPlus): funzionalità GPS
* [SSD1306Ascii](https://github.com/greiman/SSD1306Ascii): gestione caratteri e stampa su schermo OLED
* [OneWire](https://github.com/PaulStoffregen/OneWire): collegamento con il sensore temperatura 
* [Adafruit_Neopixel](https://github.com/adafruit/Adafruit_NeoPixel): controllo LED

## Schermata
1. **Principale**: riassume velocità, temperatura e include un cronometro.
2. **Navigazione**: mostra i dati del GPS, latitudine, longitudine e altitudine.
3. **Record di velocità**.
4. **Setup**: azzera i record, cambia tra ora legale e ora solare (dato che prende l'ora UTC dal GPS), accende e spegne i led. È importante inoltre la funzione per settare la velocità massima del mezzo: permette di regolare di conseguenza la sensibilità dell'anello led.