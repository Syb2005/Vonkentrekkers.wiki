# Algemeen-schema
![image](https://github.com/user-attachments/assets/b23bbd55-f7a2-4225-980e-aff92b6333f0)

Om hoogspanning te Creeeren zijn er veel mogelijkheden. In dit Hoofdstuk vind je de ontwerpkeuzes en de onderbouwing hiervan. bovenstaand diagram geeft het globale ontwerp weer. Wij hebben gekozen om een Flyback-Trafo te gebruiken. Hiervoor is een driver nodig en verder maken wij gebruik van een spanningsvermedigvuldiger om de spanning die laatste stap omhoog te geven

# FlyBack-Trafo
De keuze voor een Flyback-Trafo stond snel fast. Er is veel informatie over de werking te vinden. Het is haalbaar om flybacktrafo's te vinden. En met zijn hoge wikkelverhouding zeer geschikt om hoogspaning mee te maken. De rest van het ontwerp is hier dus omheen ontworpen.


# Driver-Trafo
Concepten-Driver
Een driver is nodig een Flyback-Trafo aan te kunnen sturen.
Er is gekeken naar:

Zero-Voltage Switching (ZVS) driver. 
Switching Mosfet(555 timer) driver.


## ZVS-driver
## 555 timer
## Keuze


# Spannings-vermedigvuldiger

Concepten-vermedigvuldiger
Als laate stap is er nog een spannings vermedigvuldeging nodig om nog grotere spaningen te maken.
mogelijke opties waren:

## Cockcroft-Walton
Een Cockcroft-Walton trap werkt door diodes en condensatoren te gebruiken om dc te 'stapelen'. eerst wordt pulserend dc gebruikt om de eerste condensator op te laden. De diode zorgt ervoor dat de stroom maar de helft van de tijd kan lopen zodat de condesator de spanning "omhoog" tilt. de tweede condensator en diode worden gebruikt om dit signaal gelijk te richten. Dit wis dan de nieuwe referentiespanning vorde volgende trap in de cascade. Dit Systeem werkt dus het beste op een hoge freqentie. Verder kun je de spaning negatief maken door de diodes om te polen. dit gebruiken wij in ons project om het poitenciaalverschil groot te maken en de oplaadtijd te halveren.

Onderstaande link verwijst naar een video die dit in meer ditail uitlegt.
[EEVblog #469 - Cockcroft-Walton Multiplier](https://www.youtube.com/watch?v=ep3D_LC2UzU) 

## Marx generator
 Een Marx generator laad condesatoren parralel aan elkaar op. Door het gebruik van vonkbruggen kunnen de condesatoren allemaal ontladen wat dus een enorme spanningspuls geeft. Perfect voor het maken van EMI dus. Alleen het gebruik brengt meer risico's met zich mee. 

Onderstaande link verwijst naar een site met meer informatie over hoe Marx generatoren werken.
[Marx generator](https://www.electricstuff.co.uk/marxgen.htm)

## Keuze

In eerste instantie leek een Marx generator een goed plan, maar aangezien deze opstelling mogelijk gebruikt zou worden als deme en mogelijk op open dagen . Is er gekozen voor de "veilerige optie' een Cockcroft-Walton trap brengt ook gevaren met zich mee vanwege de hoge spanning, desondanks is de stroom een stuk lager, zijn de vonken voorspelbaarder en is het niet 'explosief' als er iets fout zou gaan. Daarom is er toch voor een cockcroft walton trap gekozen.