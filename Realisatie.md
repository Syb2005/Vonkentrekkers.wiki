# **Flyback transformator driver**
## Introductie
Om de flybacktransformator aan te sturen hebben we een blokgolf nodig die ook een relatief hoog vermogen aankan. Hiervoor zijn veel verschillende schakelingen mogelijk. Uiteindelijk is gekozen voor een van de simpelste oplossingen: een 555-timer die een blokgolf genereert, met een MOSFET op de uitgang. Zo is het mogelijk om een relatief stabiele en precieze blokgolf te maken, terwijl deze ook meerdere ampères kan doorsturen naar zijn belasting.

## Simulatie
Thijn was verantwoordelijk voor dit circuit en heeft dit als volgt aangepakt. Eerst is de schakeling gesimuleerd in LTspice, om een algemeen inzicht te krijgen en om verschillende veiligheidsschakelingen te testen.
![image](https://github.com/user-attachments/assets/eccd4db0-f971-4e75-8c68-68e0d59f4aaa)  
Voor deze simulatie zijn realistische componenten gekozen, zoals de IRF540 en de NE555-timer. Er is een potmeter aanwezig in de schakeling om de frequentie van de blokgolf aan te passen. Dit was nodig omdat nog niet zeker was welke flybacktransformator zou worden gebruikt. Zo bleef er wat flexibiliteit in de schakeling.

## Prototype 1
Na de simulatie is ervoor gekozen om de schakeling ook in het echt op te bouwen. Het 555-timercircuit is op een gaatjesprint gezet, waarbij de MOSFET via female pin headers werd verbonden. Zo kon er geëxperimenteerd worden met verschillende MOSFET's. Deze schakeling bevatte nog geen beschermingscircuits, zoals snubbers of vrijloopdiodes. In de simulatie was echter al duidelijk geworden dat er zonder een soort laagdoorlaatfilter over de Vds van de MOSFET veel ringingen ontstaan.  
Zie hier prototype #1:  
![image](https://github.com/user-attachments/assets/a2537d1b-e1db-4a97-a5b8-8bcceb26aa79)  
Deze versie kon een blokgolf genereren van 5 tot 20 kHz en had enige vorm van duty-cycle control; de duty-cycle kon betrouwbaar worden aangepast van ongeveer 10% tot 90%.

## Prototype 2
De opstelling met het driverbord (met PWM- en frequentiecontrole) en MOSFET werkte op zich goed met de TV-transformator, maar het bleek lastig om de trafo goed te verbinden met het driverbord. In eerste instantie gebeurde dit met Dupont-kabels, die zoals verwacht warm werden bij hogere stromen.

Thijn nam het daarom op zich om een nieuw prototypebord te maken op gaatjesprint. Dit nieuwe bordje had de MOSFET en de 555-timer op hetzelfde printje. De MOSFET was beschermd met een snubber, en in eerste instantie waren er ook vrijloopdiodes aanwezig. Dit bordje had echter geen PWM-controle meer; voor de toepassing van dit project was dat niet nodig. Een duidelijke verbetering was het gebruik van terminalblocks. Zo konden gemakkelijk MOSFET's en verschillende belastingen vervangen worden. Er zijn ook tests gedaan met verschillende MOSFET's, namelijk de STW80NE06 en de IRF540N. De STW80NE06 is een echte vermogens-MOSFET die zo’n 80 ampère aankan, maar heeft een relatief lage maximale Vds. Daarom bleek de IRF540N beter geschikt, omdat deze beter tegen de spanningspieken van de primaire spoel kan.

Waarom werden er dan vrijloopdiodes gebruikt? In eerste instantie waren ze bedoeld om de MOSFET te beschermen, maar ze bleken de output van de transformator sterk te beperken. Bovendien kortsloten ze in feite de primaire spoel, waardoor ze warm werden. Daarom is besloten ze te verwijderen en een MOSFET te kiezen die bestand is tegen de spanningspieken. De IRF540N bleek hiervoor zeer geschikt.

Zie hieronder een foto van prototype 2:  
![image](https://github.com/user-attachments/assets/de654041-d8d4-4b9a-bef5-5ea16902e3f2)  
Deze werkte uiteindelijk zeer goed; de uiteindelijke PCB is dan ook op dit bord gebaseerd.

## Altium-schematics
De Altium-schematics zijn relatief simpel. Ze bestaan uit een paar weerstanden, condensatoren, een 555-timer, een paar terminals en enkele ledjes. Zie hieronder een afbeelding van de schematic:  
![image](https://github.com/user-attachments/assets/a66a0ed1-ea7b-4098-9cf4-41f7442a768f)  

Daarnaast zijn in de schematic ook enkele veiligheidsfuncties toegevoegd die niet aanwezig waren in de prototypes. Zo zijn er twee terminals waar schakelaars op aangesloten kunnen worden om te voorkomen dat er direct hoogspanning ontstaat zodra de voeding wordt aangesloten. Ook zijn er drie ledjes aanwezig om aan te geven welk deel van de schakeling actief is: één voor de voeding, één voor ‘scherp’, en één voor wanneer de hoogspanning actief is. Verder is er een zekering aanwezig; als deze doorbrandt, stopt de gehele schakeling.

## PCB design
Van de schematic is een PCB ontworpen van ongeveer 5 bij 7,5 cm, die ordelijk en logisch is opgezet. Er zijn testpunten geïmplementeerd om problemen eenvoudiger te kunnen diagnosticeren:
- TP-1 = VDD  
- TP-2 = Vds  
- TP-3 = blokgolf-output  
- TP-4 = Vgs  

De 555-timer wordt in een IC-voet geplaatst, omdat de verwachting is dat deze ooit defect zal raken door de hoogspanning. Zo kan hij eenvoudig vervangen worden. De routes waar de hogere stromen lopen (naar de belasting en door de MOSFET) zijn 1 mm dik gemaakt, om opwarming door hoge stromen te minimaliseren.  
Zie de afbeelding hieronder:  
![image](https://github.com/user-attachments/assets/653734b3-1990-4054-9734-5c13fadeda3d)

## PCB product
Zie hier het volledig gesoldeerde PCB-product:  
![image](https://github.com/user-attachments/assets/bf675a0b-18b2-4292-8c16-2be3a98daa36)

# **Flyback-trafo**
Nu is er wel een manier om een flybacktransformator aan te sturen, maar er ontbreekt nog een cruciaal onderdeel: de transformator zelf. Normaal zijn flybacktransformatoren eenvoudig te vinden in oude CRT-tv’s. Dus zijn Thijn en Sybren vrijwel alle kringloopwinkels in Zwolle langsgegaan. Hoewel er meerdere tv’s te zien waren, bleken ze allemaal alleen voor show. Geen enkele was daadwerkelijk te koop. Daarom werd besloten een tv via Marktplaats te kopen en te slopen voor de transformator. De goedkoopste tv stond in Smilde, dus Thijn maakte in de meivakantie een kleine roadtrip naar Drenthe om deze op te halen.

De eerste transformator die we bemachtigden, kwam uit een relatief moderne tv met interne cascadeschakelingen. Deze zou, mits goed aangestuurd, zo’n 27,5 kV kunnen leveren. Er was echter geen duidelijke documentatie beschikbaar, en ook geen duidelijk gemarkeerde primaire spoel. Daarom hebben we zelf een primaire gewikkeld om de ferrietkern. Deze bestond uit ongeveer 7 windingen en werd aangestuurd door de 12V-blokgolf uit de 555-timer.  
![image](https://github.com/user-attachments/assets/1e4e13d7-dec4-4f88-8d7f-a05f85988d97)

Omdat Thijn het gevoel had dat deze transformator vroeg of laat zou sneuvelen, kocht hij een setje trafo’s op een wat dubieuze Oostenrijkse website: HighVoltageShop.com. Deze website heeft een echt retro-uiterlijk. Het setje bevatte twee trafo’s die leken op bovenstaande foto, en twee die ouder zijn en géén interne cascadeschakelingen hebben. Die zijn fijner, omdat er dan pure AC uit de trafo komt. Bij latere experimenten bleek ook dat deze beter presteerden. Zie hieronder de trafo die uiteindelijk gebruikt is:  
![image](https://github.com/user-attachments/assets/0f149bdc-dc08-41b9-aaff-3c903a29485a)  
Dit is de ITT TFAT 311 / 37. Deze is zo oud dat er helemaal geen documentatie over bestaat. Daarom is er met de hand een ruwe pinout opgesteld.

# **Cockcroft-Walton-trap**

## Samenvatting kerninformatie Walton-trap
Om grotere spanningsverschillen te verkrijgen, maken we gebruik van een Cockcroft-Walton-trap. Dit is een type spanningsvermenigvuldiger die door middel van diodes en condensatoren de spanning kan vermenigvuldigen. Het gebruik van dit soort spanningsvermenigvuldigers maakt het systeem echter trager. Daarom is ervoor gekozen om twee trappen te gebruiken, elk met twee treden. Het verschil tussen deze trappen is dat de diodes in de ene trap omgedraaid zijn. Het resultaat is dat één trap positief is en de andere negatief. Zo ontstaat een groot spanningsverschil zonder de nadelen van een lange oplaadtijd.

## LTSpice-simulatie
![image](https://github.com/user-attachments/assets/4b22f08e-2953-45bb-9ced-9d6928853216)

## Uiteindelijke schema Walton-trap
![image](https://github.com/user-attachments/assets/97f8e177-a334-4941-b6ce-b77eebcbd837)  

Op deze tekening is te zien hoe de bedrading en componenten zijn opgebouwd.

De afmetingen van het bordje zijn 21 cm bij 11 cm.  
Voor de veiligheid zitten de componenten ver uit elkaar. De diodes bevinden zich aan de ene kant en de condensatoren aan de andere kant.  
Er is minimaal 2 cm afstand tussen punten met een spanningsverschil om overslag te voorkomen.  
Er zijn "spark limits" om de componenten te beschermen tegen te hoge spanningen.  
De "moertjes" bovenop dienen om met schroeven de afstand en dus de spanning instelbaar te maken (grof geschat).

## Proof of concept
Om de werking en effecten te testen, hebben we eerst één zijde gebouwd.  
Een belangrijk punt van aandacht was dat een gewone schroevendraaier onvoldoende isolatie bood om het systeem veilig te ontladen. Daarom is aan de negatieve zijde 8 cm plexiglas vastgemaakt om schokken voor de gebruiker te voorkomen.  
![image](https://github.com/user-attachments/assets/25513870-6e3e-454a-9f57-791e57faa35d)

## Prototype
Het proof of concept leverde al enige effecten op. Daarom hebben we besloten beide zijden te bouwen. Naast het ontladingsprobleem is ook rekening gehouden met gebruiksvriendelijkheid. Beide zijden zijn afgeschermd; er hangen geen losse draadjes meer bovenop, maar er kan met schroeven de afstand worden ingesteld. Verder maken we gebruik van terminals die speciaal zijn ontworpen voor afgeschermde kabels. Dit alles om het risico op een schok zo klein mogelijk te maken.  
![image](https://github.com/user-attachments/assets/02267917-9aa4-4685-945a-621c0d013f54)
