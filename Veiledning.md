[[images/concept.png]]

Ubitlogger er nettsiden som tar i mot sensordata fra en micro:bit og kan vise det enten grafisk, eller i tabellform ved å laste ned en csv-fil som kan importeres i for eksempel regneark. Her er en veiledning som viser hvordan vi kan sette opp dette kommunikasjonen mellom micro:bit og ubitlogger. For at ubitlogger skal fungere må vi koble til en mottaker i USB-porten på datamaskinen. Her er det flere muligheter som du kan lese om under [Mottakeroppsett](Mottakeroppsett). For de fleste er det enklest å bruke to micro:bit - én som sender og én som mottaker: Alternativet er å få tak i en USB-pinne som mottaker, som i så fall må kjøpes separat. USB-pinnene er mindre og, når de først er satt opp, enklere å bruke. Skal man bruke ubitlogger mye, kan det være lurt å få tak i en usb-pinne. I denne veiledning tar vi for oss bruk av micro:bit som mottaker, som betyr at man er nødt til å ha to stykker micro:bit. 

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

*Skjermbilde av når microbit_firmware.hex dras over til micro:bit’en, gjort i OSX*

* Den bruker noen sekunder på å laste over fila. Du vil både se en kopieringsdialog på dataskjermen, samtidig som et gult lys på baksiden av micro:bit’en vil blinke. Den slutter å blinke når filen er ferdig lastet over.
* Vær oppmerksom på at fila du akkurat har kopiert over til MICROBIT vil være skjult, og dermed ikke synes. Du vil fortsatt kun se de to filene “DETAILS.TXT” og “MICROBIT.HTM”. Så lenge du har kopiert over “microbit_firmware.hex” slik som beskrevet ovenfor, så er mottakeren klar.

Mottakeren er nå ferdig programmert.

MEN, når man kobler i den andre micro:bit’en er det umulig å skille hvilken som er sender og mottaker i listen til venstre i utforsker (Windows) / Finder (OSX). Begge vil ha navnet “MICROBIT”. Derfor er det lurt å bruke to datamaskiner, eller koble ut mottakeren før man begynner å programmere senderen. Det kan også være lurt å fysisk markere hvilken micro:bit som er mottaker og sender, slik at det ikke går i surr. 

## Sender
Senderen må vi programmere selv, noe vi gjør i [MakeCode](https://makecode.microbit.org/). For det første må vi ha en kodesnutt som henter data fra en sensor, og for det andre må vi ha kode som sender sensordataen over radio til mottakeren. Vi starter med sistnevnte først - radio-koden. 

### Radio-koden
Det er veldig viktig at radio-koden blir helt riktig for at kommunikasjonen med mottakeren og ubitlogger skal fungere. På første bildet viser koden som micro:bit’en må starte med for å sette opp radiokommunikasjonen.

[[images/code_ex_1.png]]

*Oppsett av radiokommunikasjon på senderen*


Den første blokka er viktig å ha med hvis flere micro:bit’er skal sende til samme mottaker. Da må micro:bit’ens serienummer sendes slik at ubitlogger kan skille de ulike senderne. Vi vil anbefale at man har en rutine på å alltid ha med blokken likevel, så det ikke blir noe kluss. I den andre blokken velger man en radiogruppe. Radiogrupper brukes for at flere i samme område kan ha radiokommunikasjon uten at det forstyrrer hverandre. Dermed er det viktig at du velger samme radiogruppe i ubitlogger. 

Neste skritt er å bruke en blokk som sender informasjon gjennom radio. Mot ubitlogger må vi bruke følgende blokk, som settes i sammenheng med sensor-koden:

[[images/code_ex_2.png]]

*Blokken som brukes for å sende data*

### Sensor-koden
Vi har valgt å sende akselerasjonsdata på x-aksen. Dermed plasserer vi den i radio-blokka. Hvilken tekst du skriver først er valgfritt. Vi har valgt “ax” som forkortelse av akselerasjon x-aksen.

[[images/code_ex_3.png]]
*Eksempel på hvordan man sender akselerasjonsdata - x-aksen*

* Å sende noe over radio går veldig raskt, men vil alltid ta litt tid. Derfor er det nødvendig å legge inn en pause på minimum 20 ms. Pausens lengde må også tilpasses ditt program sitt behov. Andre programeksempler ser du lengre ned.
* Sørg for at micro:bit’en som er mottakeren er koblet fra datamaskinen og koble til micro:bit’en som er senderen.
* Last over programmet til micro:bit’en. Her finnes det to alternativer: 
    * Alternativ 1: Last programmet direkte over fra makecode til micro:bit’en. Dette gjelder kun hvis du har mulighet for, og gjennomført, en sammenkobling mellom makecode og micro:bit’en. 
    * Alternativ 2: Last ned programmet til din datamaskin. Programmet vil i så fall bli lastet ned til din nedlastningsmappe på din datamaskin og ha filendelsen .hex. Kopier hex-filen over til micro:bit’en (senderen) ved å følge samme prosedyre som forklart ved kopiering over til mottakeren. 

### Andre programeksempler

I eksempelet ovenfor har vi brukt “Gjenta for alltid”-løkke, som gjør at senderen sender akselerasjonsdata helt til micro:bit’en blir stoppet. Her er det mulig å tilpasse koden etter behovet i programmet du har. For eksempel kan man velge at det kun sendes én melding over radio, med sensor-data hver gang man trykker på knapp A. I så fall er akselerasjonsdata uegnet, men temperatur kan for eksempel passe. Da vil koden se ut som på bildet under.

[[images/code_ex_4.png]]

*Eksempel på hvordan man sender sender temperaturen hver gang knapp A trykkes*

Det er også mulig å sende ulike data så og si samtidig. Det kan løses ved koden som vist på eksempelet under: 

[[images/code_ex_5.png]]

*Eksempel på hvordan man kan sende flere sensordata, så og si samtidig*

## Ubitlogger - Monitor
Nå er sender ferdig programmert og mottakeren ferdig satt opp. Sørg for at mottakeren er koblet i USB-porten. 
* Gå inn på siden **Monitor** og trykk på “Koble til”. 
    * Hvis du nå har to micro:bit koblet til anbefales det å koble fra sender i denne prosessen, slik at du vet hvilken du skal velge. En mulighet er å la senderen få strøm gjennom en batteripakke, eller være koblet til med USB fra en annen datamaskin. Men du kan også koble den til samme datamaskin når du er ferdig med denne prosessen. 

[[images/serial_connect.png]]

*Valg for hva du kan koble til - eksempel med micro:bit som mottaker (OSX)*

* Velg enheten som står på lista. Navnet på enheten avhenger av operativsystemet du har (Windows, OSX, ChromeOS eller Linux). Den vil enten ha navnet Micro:bit i seg, men det kan også stå noe sånt som “USB Serial Device”. Uansett er det bare å prøve de ulike for å se om du får opprettet kontakt. 
* Trykk på “Koble til” en gang til. 
* Velg samme radiogruppe du valgte når du programmerte senderen.

[[images/radio_group.png]]

*Velg samme radiogruppe som senderen har*

Sørg for at senderen har strøm slik at den begynner å sende data. Du vil straks se at “Mottatte meldinger” endres, og at du får se data bli mottatt under “Forrige melding”.

Under “Grafisk fremstilling” har du mulighet til å vise dataene grafisk ved å velge “Data”, og trykke på “Plott i sanntid”, slik som vist på bildet under.

[[images/example_plot.png]]

*Grafisk visning av akselerasjonsdata (x-aksen) mens micro:bit’en roteres sakte*

Under “Last ned data” er det også mulig å laste ned datamaterialet som en CSV-fil som kan importeres i regneark.

## MicroPython
For de som ønsker å programmere senderen med Micropython i stedet kan dette [eksempelet](https://github.com/amundas/python-example-ubitlogger/blob/master/micropython_example.py) være til hjelp for hvordan man setter opp senderen. Eksempelet blinker et tilfeldig LED og sender akselerasjonsdata. 


