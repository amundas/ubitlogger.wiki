[[images/concept.png]]

Ubitlogger er nettsiden som tar i mot sensordata fra en micro:bit og kan vise det enten grafisk, eller i tabellform ved å laste ned en csv-fil som kan importeres i for eksempel regneark. Her er en veiledning som viser hvordan vi kan sette opp dette kommunikasjonen mellom micro:bit og ubitlogger. For at ubitlogger skal fungere må vi koble til en mottaker i USB-porten på datamaskinen. Her er det flere muligheter som du kan lese om under Mottakeroppsett (link til siden). For de fleste er det enklest å bruke to micro:bit - én som sender og én som mottaker: Alternativet er å få tak i en USB-pinne som mottaker, som i så fall må kjøpes separat. USB-pinnene er mindre og, når de først er satt opp, enklere å bruke. Skal man bruke ubitlogger mye, kan det være lurt å få tak i en usb-pinne. I denne veiledning tar vi for oss bruk av micro:bit som mottaker, som betyr at man er nødt til å ha to stykker micro:bit. 

**Utstyr:** 
* Sender: micro:bit med intern eller ekstern sensor
* Mottaker: micro:bit

Det er kun senderen som skal programmeres i makecode. Programmet til mottakeren lastes ned fra siden og kopieres over. 

[[images/concept_2.png]]

## Mottaker

Man bør starte med å sette opp mottakeren. Mottakeren må programmeres slik at den kan kommunisere med ubitlogger. Dette programmet må lastes ned og overføres til micro:bit'en
* På siden [mottakeroppsett](https://no.ubitlogger.com/setup) velger du “micro:bit” og trykker på “Last ned”. Filen “microbit_firmware.hex” blir lastet ned til din nedlastningsmappe på din datamaskin. Hex-filen du laster ned inneholder programmet til mottakeren.

[[images/firmware_download.png]]

* Sørg for at micro:bit’en er koblet til med USB-kabelen slik at du ser den i lista til venstre i utforsker (Windows) / Finder (OSX). 
* Finn “microbit_firmware.hex” i nedlastninger og kopier den over til MICROBIT. Her er det flere muligheter:
    * Høyreklikk på “microbit_firmware.hex” og velg “Kopier”. Gå inn i MICROBIT, høyretrykk og velg “Lim inn”.
    * Marker “microbit_firmware.hex” og trykk på CTRL+C. Gå inn i MICROBIT og trykk CTRL+V
    * Dra “microbit_firmware.hex” over til MICROBIT.


[[images/ios_drag_drop.png]]



