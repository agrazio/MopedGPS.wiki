Il progetto è basato sul microprocessore ATMEGA 328, lo stesso di Arduino, ma in configurazione standalone: in questo modo si sono ridotti al minimo lo spazio necessario, i componenti utilizzati, il costo e i consumi di corrente.
Gli unici componenti sono un 7805 come regolatore di tensione, un quarzo da 16 Mhz e le necessarie resistenze e condensatori.

## File
* **BOM.xlsx**: lista dei componenti utilizzati nel circuito
* **Circuit_Diagram.pdf**: schema di collegamento
* **Schematic.schdoc**: file Altium del circuito
* **Gerber_PCB.zip**: file gerber per la produzione del PCB

## Circuito
![Circuito](https://github.com/agrazio/MopedGPS/blob/master/Hardware/_img/circuit_diagram_img.JPG)

## PCB
![PCB](https://github.com/agrazio/MopedGPS/blob/master/Hardware/_img/pcb_img.JPG)

## Collegamenti PIN
In ordine:
* **TEMP**: VCC, GND, DATA
* **LED**: DATA, VCC, GND
* **ROTARY**: SW, DT, CLK, VCC, GND
* **DISPLAY**: SDA, SCL, VCC, GND
* **GPS**: VCC, GND, TX, RX
* **PWR**: -, +

## Componenti hardware
* **Display**: 0.96 Inch 4Pin IIC I2C Oled
* **Pulsante rotativo**: KY-040, modulo con resistenze incluse
* **GPS**: VK2828 TTL Ublox
* **LED**: anello da 12 LED RGB WS2812 con driver integrato, comandabili con un solo ipn
* **Temperatura**: sensore DS18B20

## Programmare il micro
Per riprogrammare il micro (con bootloader già caricato), è necessario utilizzare il pin RST e i due pin RX e TX utilizzati altrimenti dal modulo GPS.

