# Teknisk Specification

MlStackImp är byggt som skelettet på en fullstack lösning för nyttjandet av machine-learning modeller i produktionsscenarion, och bygger i botten på ett #C/.net API, samt en React klient.

## API
För att utföra våra prediktioner använder vi oss av Microsofts bibliotek Microsoft.ML, som innehåller både metoder för att utföra prediktioner samt träna ml modeller, och även wrappers som underlättar hanteringen av C# objekt i samband med machine learning. 
För kommunikation mellan APIn och klienten så nyttjar vi Microsofts AspNetCore WebbApplication bibliotek på API-sidan, där vi själva kan definiera de endpoints vi vill tillhandgöra vår klient, samt det vi vill ska utföras när APIn blir kallad, medan vi via klienten hanterar vår kommunikation med vår API via den inbyggda fetch APIn.

## Klient
Vår frontend är byggd via React biblioteket, ett bibliotek som bygger på Javascript samt HTML, för att underlätta webutveckling, vi använder oss även av Typescript, för att enforca data-typing. För att underlätta utvecklingen, så använder vi oss även av biblioteket Vite, vilket skapar en lokal server, för snabb testning. Routing mellan de olika sidorna i vår klient utförs med hjälp av React biblioteket React Router. Web styling utförs via CSS ramverket Tailwind, där vi även drar in visuella komponenter via Lucide.

## Analys
Vi använder oss även av specifika bibliotek, som ReCharts för att underlätta konstruktionen av grafer på klientsidan.
Bortom detta så nyttjar vi även Python biblioteket Jupyter för att skapa enkelt strukturerade analysflöden av både datasettet, samt träningen av våra modeller. Själva träningen, i våra analysflöden, utförs via Python biblioteket Scikit-learn, ett populärt machine-learning bibliotek. För att underlätta våra analyser, och skapa intuitiva analyser, använder vi oss av både Matplotlib, samt Seaborn, två olika visualiseringsbibliotek. Vi nyttjar även en del standardbibliotek så som pandas, samt Numpy.