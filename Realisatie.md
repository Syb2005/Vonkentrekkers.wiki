# **Flyback transformator driver**
## introductie
Om de flyback transformator aan te sturen hebben we een blokgolf nodig die ook een relatief vermogen aankan. Hier zijn veel mogelijkheden en veel verschillende schakelingen mogelijk voor. Uiteindelijk is hier voor de meest simpele gekozen, de 555 timer die een blokgolf genereerd met een mosfet op de output. Zo is het mogelijk om een relatief stabiele en precieze blokgolf te maken, terwijl deze ook nog meerdere ampères door kan sturen naar zijn belasting.

## simulatie
Thijn was verantwoordelijk voor dit circuit en heeft dit als volgt aangepakt. Als eerst is er een schakeling gesimuleerd in LTspice, om een algemeen inzicht te geven en ook om verschillende veiligheidsschakelingen te testen.
![image](https://github.com/user-attachments/assets/eccd4db0-f971-4e75-8c68-68e0d59f4aaa)
Voor deze simulatie zijn realistische componenten gekozen, zoals de IRF540 en de NE555 timer. Er is een potmeter aanwezig in de schakeling om de frequentie van de blokgolf te kunnen veranderen, dit is nodig omdat er nog niet zeker was welke flyback transformator werdt gebruikt. En zo blijft er een beetje flexibiliteit aanwezig in de schakeling.

## prototype 1
Na deze simulatie is er voor gekozen om de schakeling ook in het echt op te bouwen. Het 555 timer circuit is op een gaatjes print gezet, waarbij de mosfet via een stel female pin headers werdt verbonden. Zo kon er geëxperimenteerd worden met verschillende mosfets. De schakeling op dit gaatjesprint had nog geen beschermingscircuits zoals bijvoorbeeld snubbers of vrijloopdiodes. In de simulatie was wel duidelijk geworden dat als er geen type laagdoorlaatfilter over de Vds van de mosfet staat dat daar veel ringingen ontstaan.
Zie hier prototype #1.
![image](https://github.com/user-attachments/assets/a2537d1b-e1db-4a97-a5b8-8bcceb26aa79)
Deze versie kan een blokgolf outputten van 5 tot 20Khz en heeft ook enige vorm van dutycycle control, de dutycycle kon betrouwbaar van zo'n 10 tot 90% worden aangepast.



## protoype 2
De opstelling die nu aanwezig was met het driver bord met PWM en Freq control en mosfet werkten opzich prima met de TV transformator. Maar er werd al snel duidelijk dat het een heel gezeur was om de trafo te verbinden met het driverbord. Dit werdt in eerste instantie gewoon gedaan met Dupont kabels en zoals verwacht, deze werden warm bij hogere stromen.

Dus Thijn nam het opzich om een nieuw prototype bord te maken op gaatjesprint, dit nieuw bordje had de mosfet en de 555 timer op hetzelfde printje. Daarnaast was de mosfet bescherm doormiddel van een snubber en in eerste instantie waren er ook vrijloopdiodes aanwezig. Het bordje had echter geen PWM control meer, voor de toepassing van dit project had dat niet zoveel effect. Een duidelijke verbetering was wel het gebruik van terminalblocks. Zo konden er gemakkelijk MOSFET's en verschillende belastingen vervangen of verwisseld worden. Zo is er ook getest of bepaalde type MOSFET's beter presteerde dan de ander. Er zijn twee verschillende getest, namelijk de STW80NE06 en de IRF540N. De STW80NE06 is een echte vermogens MOSFET en kan zo'n 80 ampère aan, alleen heeft deze een relatief lage maximale Vds. Daarom kwamen we eruit dat de IRF540N beter was, omdat deze beter tegen de spikes kon die de primaire spoel genereerd. Waarom werden er dan vrijloopdiodes gebruikt? In eerste instantie waren die aanwezig om de MOSFET's te beschermen, maar het blijkt dat de output van transformator dan zeer gelimiteerd wordt. En apart daarvan sluiten ze de primaire spoel eigenlijk kort dus ze worden ook nog eens warm. Daarom is er besloten om ze weg te halen en te kiezen voor een MOSFET die bestemd is tegen de spanningspieken van de spoel, de IRF540N was hiervoor zeer geschikt.

Zie hieronder een foto van prototype bord 2.
![image](https://github.com/user-attachments/assets/de654041-d8d4-4b9a-bef5-5ea16902e3f2)

Deze werkte uiteindelijk zeer goed, de uiteindelijke PCB is daarom ook op dit bord gebaseerd.

## altium schematics
De altium schematica zijn relatief simpel. Deze bestaat uit een paar weerstanden, condensatoren, een 555 timer, een paar terminals en een paar ledjes. Zie hieronder een foto van de schematic.

![image](https://github.com/user-attachments/assets/a66a0ed1-ea7b-4098-9cf4-41f7442a768f)

Daarnaast zijn in de schematic ook een paar veiligheidsfuncties en eigenschappen gedesigned die niet aanwezig waren in de prototypes. Zoals de twee terminals waar schakelaars in verbonden kunnen worden om te voorkomen dat er direct hoogspanning gemaakt wordt zodra de voeding aangesloten is. Ook zijn er drie ledjes aanwezig om weer te geven welk deel van de schakeling aanstaat en actief is. 1 voor de voeding, 1 laat zien dat alles op "scherp" staat en 1 gaat aan zodra er hoogspanning gemaakt wordt. Ook is er een zekering aanwezig, als deze doorbrandt dan stopt ook direct de hele schakeling.

## PCB design
Van de schematic is er een PCB ontworpen. Deze is zo'n 5 bij 7,5cm en is orderlijk en logisch ontworpen. Ook zijn er testpunten geïmplementeerd, zo valt er makkelijker problemen te diagnostiseren. De testpunten geven de volgende dingen aan: TP-1 = VDD, TP-2 = Vds, TP-3 = blok output en TP-4 = Vgs. De 555 timer gaat in een IC voet gemonteerd worden, hier is voor gekozen omdat de verwachting is dat deze een keer gaat sneuvelen door de hoogspanning die gemaakt wordt. Zo kan die makkelijk vervangen worden. Ook zijn de routes waar de hogere stromen doorheen lopen die de belasting voeden en door de MOSFET gaan 1mm dik gemaakt. Hier is voor gekozen om er zeker van te zijn dat ze niet veel opwarmen door de mogelijke hoge stromen door de flyback trafo. Zie de foto hieronder.

![image](https://github.com/user-attachments/assets/653734b3-1990-4054-9734-5c13fadeda3d)


## PCB product

Zie hier het volledig gesoldeerde PCB product.

![image](https://github.com/user-attachments/assets/bf675a0b-18b2-4292-8c16-2be3a98daa36)

# **FLYBACK-TRAFO**

Nu is er wel een manier om een flybacktransformator aan te sturen, maar er mist een cruciaal ding. De flybacktransformator. Normaliter zijn flybacktransformatoren heel simpel te vinden in oude CRT TV's. Dus Thijn en Sybren zijn langs vrijwel iedere kringloopwinkel in Zwolle geweest. Er zijn wel meerdere TV's gespot in de kringloopwinkels, maar deze waren allemaal voor show. Geen enkele was in Zwolle te koop. Er werdt dus de keuze gemaakt om een TV van marktplaats te halen, en deze te slopen voor zijn flyback transformator. De goedkoopste TV van marktplaats was er eentje uit Smilde, dus Thijn heeft in de meivakantie een kleine roadtrip gemaakt naar Drenthe om de TV in smilde op te halen.

De eerste transformator die we in onze handen gekregen hebben was een relatief moderne TV transformator met interne cascadeschakelingen, deze zou (indien goed aangestuurd) zo'n 27,5Kv op zijn uitgang kunnen hebben. Alhoewel was er geen duidelijke documentatie te vinden over de transformator en aangezien we ook geen duidelijke primaire konden vinden hebben we onze eigen primaire gewonden om de ferrietkern. Deze bestond uit zo'n 7 windingen en werdt aangestuurd met de 12V blokgolf uit de 555 timer.

![image](https://github.com/user-attachments/assets/1e4e13d7-dec4-4f88-8d7f-a05f85988d97)

Omdat Thijn al het gevoel had dat deze flyback transformator ooit op de een of andere manier ging sneuvelen, heeft hij een setje trafo's gekocht op een sketchy website uit Oostenrijk. De website heet HighVoltageShop.com en heeft een echte retro website uiterlijk. Dit setje bevatte 2 trafo's die lijken op bovenstaande foto, en 2 trafo's die wat ouder zijn en geen interne cascadeschakelingen heeft. Dat is wel fijn aangezien er dan pure AC uit de trafo komt, later met de experimenten werdt er ook gemerkt dat die trafo's beter presteerde. Zie hieronder de uiteindelijke trafo die gebruikt werd.

![image](https://github.com/user-attachments/assets/0f149bdc-dc08-41b9-aaff-3c903a29485a)
Zie hier de ITT TFAT 311 / 37, deze is zo oud dat er helemaal geen documentatie over bestaat. Dus er is met de hand een hele ruwe pinout gerealiseerd.
# **COCKCROFT-WALTON TRAP**
# **Samenvatting kerninformatie Walton-trap**

Om grotere spanningsverschillen te krijgen, wordt er gebruikgemaakt van een Cockcroft-Walton-trap. Dit is een type spanningsvermenigvuldiger die door middel van diodes en condensatoren de spanning kan vermenigvuldigen. Het gebruik van dit soort spanningsvermenigvuldiger maakt het systeem echter trager. Daarom hebben wij ervoor gekozen om twee trappen te gebruiken, met elk twee traptreden. Het verschil tussen deze trappen is dat de diodes omgedraaid zijn. Het resultaat van deze aanpassing is dat één trap positief en de andere negatief wordt. We gebruiken dus dit spanningsverschil om een grote vonk te creëren, zonder het nadeel van een langere oplaadtijd bij een langere trap.

## LTSpice-simulatie
![image](https://github.com/user-attachments/assets/4b22f08e-2953-45bb-9ced-9d6928853216)

## Uiteindelijke schema Walton-trap
![image](https://github.com/user-attachments/assets/97f8e177-a334-4941-b6ce-b77eebcbd837)

Op deze tekening is te zien hoe de bedrading en componenten eruit komen te zien.

De afmetingen van het bordje zijn 21 cm bij 11 cm.  
Voor de veiligheid zitten de componenten ver uit elkaar. De diodes zitten aan de ene kant en de condensatoren aan de andere kant.  
Er zit minimaal 2 cm afstand tussen punten met een spanningsverschil om vonken tussen deze punten te voorkomen.  
Er zijn "spark limits" om de componenten te beschermen tegen te hoge spanningen.  
De "moertjes" bovenop zijn er om door middel van schroeven de spanning regelbaar in te stellen ('schatten').

## Proof of concept
Om de werking en de effecten te kunnen testen, hebben wij eerst één zijde gebouwd. Dingen waar wij daarbij rekening mee moesten houden, zijn dat een schroevendraaier niet voldoende isolatie biedt om het systeem veilig te kunnen ontladen. Hierdoor is aan de negatieve zeide 8 cm plexiglas vastgemaakt om schokken bij de gebruiker van het product te voorkomen.
![image](https://github.com/user-attachments/assets/25513870-6e3e-454a-9f57-791e57faa35d)

## Prototype
Het proof of concept had al enige effecten. Hierdoor hebben wij besloten beide zijden te maken. Naast het probleem van ontlading hebben wij hier ook aan gebruiksvriendelijkheid gedacht. Beide kanten zijn afgeschermd; bovenop hangen geen draadjes meer, maar kun je met schroeven de afstand instellen. Verder maken wij gebruik van terminals die speciaal zijn ontworpen voor afgeschermde kabels. Dit alles om het risico op het ontvangen van een schok zo klein mogelijk te maken.
![image](https://github.com/user-attachments/assets/02267917-9aa4-4685-945a-621c0d013f54)