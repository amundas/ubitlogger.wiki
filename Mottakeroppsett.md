Ubitlogger må kommunisere med en fysisk radiomottaker som må kobles til USB-porten på datamaskinen. Det finnes fire ulike fysiske mottakere man kan bruke. 

## micro:bit
<img src="images/microbit.png" width="150em" align="left">

Det enkleste for de fleste vil være å bruke en ekstra micro:bit som mottaker. Velg micro:bit på rullgardinen nedenfor, trykk last ned, og kopier microbit_firmware.hex til micro:bit’en. Gå deretter til siden Monitor for å opprette forbindelse og ta i mot sensordata. Merk deg at det ikke er mulig å skille micro:bit’ene fra hverandre (sender og mottaker) i utforsker (Windows) / Finder (OSX) når begge er koblet til samme datamaskin samtidig. Derfor er det enten lurt å bruke to datamaskiner eller kun koble til én av gangen. 

<br>
<br>
<br>


## nRF51 dongle 
<img src="images/nrf51_dongle.png" height="200em" align="left">
[nRF51 dongle](https://www.nordicsemi.com/Software-and-Tools/Development-Kits/nRF51-Dongle) er en enkel mottaker som kan kommunisere trådløst som micro:bit. Den gjøres klar (programmeres) på samme måte som når man har micro:bit som mottaker. Velg nRF51 dongle i rullgardinen nedenfor, trykk “Last ned” og kopier nRF51_dongle_firmware.hex til nRF51 dongle i utforsker (Windows) / Finder (OSX). Gå deretter til siden “Monitor” for å opprette forbindelse og ta i mot sensordata.

<br>
<br>
<br>
<br>
<br>
<br>

## nRF52 dongle
<img src="images/nrf52_dongle.png" height="200em" align="left">

[nRF52 dongle](https://www.nordicsemi.com/Software-and-Tools/Development-Kits/nRF52840-Dongle) fungerer helt likt som nRF51, men må programmeres som mottaker på en annen måte. Man er nødt til å gjøre det gjennom et eget program. Start med å velge nRF52 i rullgardinen nedenfor og trykk “Last ned”. Last ned [nRF Connect](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-desktop), start programmet og velg "Programmer". Sett nRF52 i PCen og trykk på reset-knappen dens, skriv så nRF52_dongle_firmware.hex til donglen. Etter å ha koblet donglen fra og til igjen, skal den kunne oppdages som "uBit Receiver" når man kobler til på siden Monitor. Gå deretter til siden “Monitor” for å opprette forbindelse og ta i mot sensordata.

<br>
<br>
<br>
<br>
<br>

## nRF52 development kit
<img src="images/nrf52_devkit.png" height="200em" align="left">

nRF52 DK er et utvikler-kort, men som også kan brukes som mottaker. Den gjøres klar (programmeres) på samme måte som når man har micro:bit som mottaker. Velg nRF52 DK i rullgardinen nedenfor, trykk “Last ned” og kopier nRF52_dk_firmware.hex til nRF52 DK i utforsker (Windows) / Finder (OSX). Gå deretter til siden “Monitor” for å opprette forbindelse og ta i mot sensordata. 
