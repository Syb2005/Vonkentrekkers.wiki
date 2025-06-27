# **DRIVER FLYBACK-TRAFO**
# **FLYBACK-TRAFO**

Nu is er wel een manier om een flybacktransformator aan te sturen, maar er mist een cruciaal ding. De flybacktransformator. Normaliter zijn flybacktransformatoren heel simpel te vinden in oude CRT TV's. Dus Thijn en Sybren zijn langs vrijwel iedere kringloopwinkel in Zwolle geweest. Er zijn wel meerdere TV's gespot in de kringloopwinkels, maar deze waren allemaal voor show. Geen enkele was in Zwolle te koop. Er werdt dus de keuze gemaakt om een TV van marktplaats te halen, en deze te slopen voor zijn flyback transformator. De goedkoopste TV van marktplaats was er eentje uit Smilde, dus Thijn heeft in de meivakantie een kleine roadtrip gemaakt naar Drenthe om de TV in smilde op te halen.

De eerste transformator die we in onze handen gekregen hebben was een relatief moderne TV transformator met interne cascadeschakelingen, deze zou (indien goed aangestuurd) zo'n 27,5Kv op zijn uitgang kunnen hebben. Alhoewel was er geen duidelijke documentatie te vinden over de transformator en aangezien we ook geen duidelijke primaire konden vinden hebben we onze eigen primaire gewonden om de ferrietkern. Deze bestond uit zo'n 7 windingen en werdt aangestuurd met de 12V blokgolf uit de 555 timer.

![image](https://github.com/user-attachments/assets/1e4e13d7-dec4-4f88-8d7f-a05f85988d97)

Omdat Thijn al het gevoel had dat deze flyback transformator ooit op de een of andere manier ging sneuvelen, heeft hij een setje trafo's gekocht op een sketchy website uit Oostenrijk. Dit setje bevatte 2 trafo's die lijken op bovenstaande foto, en 2 trafo's die wat ouder zijn en geen interne cascadeschakelingen heeft. Dat is wel fijn aangezien er dan pure AC uit de trafo komt, later met de experimenten werdt er ook gemerkt dat die trafo's beter presteerde. Zie hieronder de uiteindelijke trafo die gebruikt werd.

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