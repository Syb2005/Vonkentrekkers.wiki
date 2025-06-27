# testen

Om bij het eindproduct te komen is er gebruikgemaakt van een praktijkmatige methode: veel testen dus. Om iets meer overzicht te creëren van hoe en wat, staat hieronder een overzicht met alle grote testen.

## wimshurst machine

https://github.com/user-attachments/assets/4f40628b-3d61-4bbe-a150-d6a1888a06df


Voordat het ontwikkelen van het product begon, is er gekeken naar wat er al was. Op school is er een Wimshurst-machine. Deze machine genereert hoogspanning en vonkt. Er is waargenomen dat deze vonken hoorbaar waren op de AM-band van een radio.

## transformator 1

https://github.com/user-attachments/assets/58dab1cb-ac7a-4a56-ae6b-f87b29e7e59a


De eerste test met een echte trafo was om de driver van Thijn te testen. Hij had deze in de eerste week al in elkaar gezet en dit was de aanstichter tot het ontwerp van de driver. De driver was opgebouwd op gaatjesprint en was instelbaar op frequentie en duty-cycle. Echter, er werd ontdekt dat de duty-cycle weinig invloed had op de grootte van de vonk, waardoor deze in het vervolg vastgezet is op 50%.

## transformator 2

https://github.com/user-attachments/assets/7b25c5e5-d4b0-4867-8808-b74e122f610f


Helaas had de eerste trafo geen lange levensduur. De trafo werd aangestuurd door een draad die om de ferrietkern van de trafo zat. Hierdoor was de wikkelverhouding extreem groot, en de trafo is daardoor helaas doorgebrand. Gelukkig had Thijn online nieuwe trafo’s besteld. Vanaf dit punt is er gebruikgemaakt van deze nieuwe trafo. Deze trafo had geen interne cascade, met als gevolg dat deze eerst plasma trok. Bij het testen was ondertussen de driver ook verbeterd: nog steeds op gaatjesprint, maar nu met een snubber om de MOSFET te beschermen.

## cockcroft-walton prototype

https://github.com/user-attachments/assets/43043ce5-388d-41dd-93df-fbfd1e849a60

https://github.com/user-attachments/assets/25042bee-6a01-43a1-aa0e-8f01de15e5ad



In deze test is er voor het eerst gebruikgemaakt van de Cockcroft-Walton-trap. De test had dezelfde apparatuur, met een 2-treden Cockcroft-Walton-trap hierachter. De effecten werden erg zichtbaar, onder andere door het crashen van het scherm van de labvoeding. De test diende als proof of concept voor het definitieve ontwerp. Op hetzelfde moment was de driver opnieuw verbeterd, want deze was ondertussen op een PCB gezet.

## cockcroft-walton defenitief

https://github.com/user-attachments/assets/8f9cd167-dfa9-4b49-b3d8-0040fbadafa6


Dit ontwerp bestond uit 2 trappen met elk 2 treden. Het idee hierachter was dat de spanning even hoog zou zijn als bij een 4-treden trap, maar met de helft van de oplaadtijd. De effecten werden steeds sterker en duidelijker zichtbaar.

## demo "tetris"

https://github.com/user-attachments/assets/6e803fdc-818a-4f26-9508-00489ed26fed


Als demo heeft Sybren een programma geschreven van een blokje dat op een verkleurend vlak te zien was. Wanneer de stoorzender aan stond, veranderde de kleur en versprong het blokje steeds. Dit toonde aan dat EMI kan storen op softwareniveau. Ook werd soms het scherm wit, wat wees op het crashen van de ESP32, en dus op storing op hardwareniveau.

## onbedoelde effecten van storing

Momenten van storing die niet de bedoeling waren (maar wel mooi):
1. Het meerdere keren crashen van het scherm van de labvoeding
2. Het verstoren van een meting van een hogerejaars op een afstand van 10 meter
3. Op de dag van de posterpresentatie het activeren van de motor van de personen tegenover ons
4. Het uitzetten van de koptelefoon van Sybren
5. De Bluetooth-verbinding van Wouter onderbreken
