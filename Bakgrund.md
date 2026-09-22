## Studien
Vårt projekt bygger på en svensk studie av Hökby m.fl. från 2025, publicerad i tidskriften PLOS Global Public Health. Studien undersökte om skärmtid kan leda till depressiva symptom hos ungdomar, och om det i så fall sker genom att man sover sämre.
I studien deltog 4 810 elever mellan 12 och 16 år från skolor i Stockholmsområdet. Samma elever svarade på enkäter vid tre tillfällen under ett år, om bland annat skärmtid, sömn och mående. Depressiva symptom mättes med BDI-II, där man kan få 0 till 63 poäng och högre poäng betyder fler symptom.
Forskarna kom fram till att mer skärmtid gjorde att sömnen blev sämre. För flickor ledde den sämre sömnen i sin tur till fler depressiva symptom, där sömnkvaliteten var viktigast. För pojkar fanns bara en väldigt liten direkt effekt av skärmtid, och sömnen var inte någon länk där. Flickorna hade också ungefär dubbelt så höga depressionspoäng som pojkarna.

## Projektet
Vi har använt ett dataset från studien för att bygga en webbapp med maskininlärningsmodeller. Appen har en frontend i React och en backend i C# med ML.NET, där modellerna tränas och används.
Projektet utgår från studiens idé om att skärmtid påverkar sömnen, som i sin tur påverkar måendet. Appen har en sida som uppskattar depressionspoäng utifrån sömnen, en som uppskattar sömnkvalitet utifrån skärmtid och sömnvanor, och min livsstils-prediktor som tar med både skärmtid och sömn. Eftersom studien visade stora skillnader mellan könen tränas modellerna separat för pojkar och flickor, och alla sidor har en varning om att resultatet inte är medicinsk rådgivning.
Innan modellerna byggdes analyserade flera i gruppen datan i Python och jämförde olika modelltyper. Ingen modell kunde förklara mer än en ganska liten del av variationen i depressionspoäng, vilket visar hur svårt det är att förutsäga någons mående utifrån bara några få frågor.

