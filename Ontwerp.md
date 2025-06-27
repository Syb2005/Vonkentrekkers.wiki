# Algemeen-schema
![image](https://github.com/user-attachments/assets/b23bbd55-f7a2-4225-980e-aff92b6333f0)
Om hoogspanning te Creeeren zijn er veel mogelijkheden. In dit Hoofdstuk vind je de ontwerpkeuzes en de onderbouwing hiervan. bovenstaand diagram geeft het globale ontwerp weer. Wij hebben gekozen om een Flyback-Trafo te gebruiken. Hiervoor is een driver nodig en verder maken wij gebruik van een spanningsvermedigvuldiger om de spanning die laatste stap omhoog te geven


# Driver-Trafo
# FlyBack-Trafo

Normaliter zijn flybacktransformatoren heel simpel te vinden in oude CRT TV's. Dus Thijn en Sybren zijn langs vrijwel iedere kringloopwinkel in Zwolle geweest. Er zijn wel meerdere TV's gespot in de kringloopwinkels, maar deze waren allemaal voor show. Geen enkele was in Zwolle te koop. Er werdt dus de keuze gemaakt om een TV van marktplaats te halen, en deze te slopen voor zijn flyback transformator. De goedkoopste TV van marktplaats was er eentje uit Smilde, dus Thijn heeft in de meivakantie een kleine roadtrip gemaakt naar Drenthe om de TV in smilde op te halen.

De eerste transformator die we in onze handen gekregen hebben was een relatief moderne TV transformator met interne cascadeschakelingen, deze zou (indien goed aangestuurd) zo'n 27,5Kv op zijn uitgang kunnen hebben. Alhoewel was er geen duidelijke documentatie te vinden over de transformator en aangezien we ook geen duidelijke primaire konden vinden hebben we onze eigen primaire gewonden om de ferrietkern. Deze bestond uit zo'n 7 windingen en werdt aangestuurd met de 12V blokgolf uit de 555 timer.
De eerste transformator die we in onze handen gekregen hebben was een relatief moderne TV transformator met interne cascadeschakelingen, deze zou (indien goed aangestuurd) zo'n 27,5Kv op zijn uitgang kunnen hebben. Alhoewel was er geen duidelijke documentatie te vinden over de transformator en aangezien we ook geen duidelijke primaire konden vinden hebben we onze eigen primaire gewonden om de ferrietkern. Deze bestond uit zo'n 7 windingen en werdt aangestuurd met de 12V blokgolf uit de 555 timer.

![image](https://github.com/user-attachments/assets/1e4e13d7-dec4-4f88-8d7f-a05f85988d97)

Omdat Thijn al het gevoel had dat deze flyback transformator ooit op de een of andere manier ging sneuvelen, heeft hij een setje trafo's gekocht op een sketchy website uit Oostenrijk. Dit setje bevatte 2 trafo's die lijken op bovenstaande foto, en 2 trafo's die wat ouder zijn en geen interne cascadeschakelingen heeft. Dat is wel fijn aangezien er dan pure AC uit de trafo komt, later met de experimenten werdt er ook gemerkt dat die trafo's beter presteerde. Zie hieronder de uiteindelijke trafo die gebruikt werd.

![image](https://github.com/user-attachments/assets/0f149bdc-dc08-41b9-aaff-3c903a29485a)
Zie hier de ITT TFAT 311 / 37, deze is zo oud dat er helemaal geen documentatie over bestaat. Dus er is met de hand een hele ruwe pinout gerealiseerd.
# Spannings-vermedigvuldiger