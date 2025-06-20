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

