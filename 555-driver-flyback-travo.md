# introductie
Om de flyback transformator aan te sturen hebben we een blokgolf nodig die ook een relatief vermogen aankan. Hier zijn veel mogelijkheden en veel verschillende schakelingen mogelijk voor. Uiteindelijk is hier voor de meest simpele gekozen, de 555 timer die een blokgolf genereerd met een mosfet op de output. Zo is het mogelijk om een relatief stabiele en precieze blokgolf te maken, terwijl deze ook nog meerdere ampères door kan sturen naar zijn belasting.

# simulatie
Thijn was verantwoordelijk voor dit circuit en heeft dit als volgt aangepakt. Als eerst is er een schakeling gesimuleerd in LTspice, om een algemeen inzicht te geven en ook om verschillende veiligheidsschakelingen te testen.
![image](https://github.com/user-attachments/assets/eccd4db0-f971-4e75-8c68-68e0d59f4aaa)
Voor deze simulatie zijn realistische componenten gekozen, zoals de IRF540 en de NE555 timer. Er is een potmeter aanwezig in de schakeling om de frequentie van de blokgolf te kunnen veranderen, dit is nodig omdat er nog niet zeker was welke flyback transformator werdt gebruikt. En zo blijft er een beetje flexibiliteit aanwezig in de schakeling.

# prototypes
Na deze simulatie is er voor gekozen om de schakeling ook in het echt op te bouwen. Het 555 timer circuit is op een gaatjes print gezet, waarbij de mosfet via een stel female pin headers werdt verbonden. Zo kon er geëxperimenteerd worden met verschillende mosfets. De schakeling op dit gaatjesprint had nog geen beschermingscircuits zoals bijvoorbeeld snubbers of vrijloopdiodes. In de simulatie was wel duidelijk geworden dat als er geen type laagdoorlaatfilter over de Vds van de mosfet staat dat daar veel ringingen ontstaan.
Zie hier prototype #1.
![image](https://github.com/user-attachments/assets/a2537d1b-e1db-4a97-a5b8-8bcceb26aa79)
Deze versie kan een blokgolf outputten van 5 tot 20Khz en heeft ook enige vorm van dutycycle control, de dutycycle kon betrouwbaar van zo'n 10 tot 90% worden aangepast.

# Flyback transformatoren
Nu is er wel een manier om een flybacktransformator aan te sturen, maar er mist een cruciaal ding. De flybacktransformator. Normaliter zijn flybacktransformatoren heel simpel te vinden in oude CRT TV's. Dus Thijn en Sybren zijn langs vrijwel iedere kringloopwinkel in Zwolle geweest. Er zijn wel meerdere TV's gespot in de kringloopwinkels, maar deze waren allemaal voor show. Geen enkele was in Zwolle te koop. Er werdt dus de keuze gemaakt om een TV van marktplaats te halen, en deze te slopen voor zijn flyback transformator. De goedkoopste TV van marktplaats was er eentje uit Smilde, dus Thijn heeft in de meivakantie een kleine roadtrip gemaakt naar Drenthe om de TV in smilde op te halen.

De eerste transformator die we in onze handen gekregen hebben was een relatief moderne TV transformator met interne cascadeschakelingen, deze zou (indien goed aangestuurd) zo'n 27,5Kv op zijn uitgang kunnen hebben. Alhoewel was er geen duidelijke documentatie te vinden over de transformator en aangezien we ook geen duidelijke primaire konden vinden hebben we onze eigen primaire gewonden om de ferrietkern. Deze bestond uit zo'n 7 windingen en werdt aangestuurd met de 12V blokgolf uit de 555 timer.

![image](https://github.com/user-attachments/assets/1e4e13d7-dec4-4f88-8d7f-a05f85988d97)
