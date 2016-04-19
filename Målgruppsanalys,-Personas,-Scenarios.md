# Målgruppanalys

### Beställare
Jocke är beställare och huvudanvändare av systemet. Han har gett utförliga instruktioner på vad som behövs i systemet. Jocke är mycket datorvan och har sagt att han vill ha ett system med snygg enkel design. 

### Användare
Användarna av detta system kommer vara elever och personal på It-Gymnasiet Göteborg varav några få kommer vara admins. De flesta lär vara ganska datorvana med ett behov av att använda systemet snabbt. Särskilt admins som har mycket att göra kommer ställ höga krav på att systemet är lätthanterligt. 

Målgrupper:
* Elever på ITG

* Personal på ITG

* Jocke & the Gang / Admins

Elever kommer ha målet att enkelt och effektivt få hjälp med olika problem. De vill lätt kunna skicka in ett ärende och få uppdateringar på hur det går. De vill också lätt kunna beskriva sitt problem. Vissa elever kan också vara Trolls. De kan försöka hitta buggar och hacka sig in i systemet. 

Personal kommer ha samma mål som elever men kan ibland vilja rapportera problem för elever. 

Admins har mycket att göra och vill därför på ett enkelt sätt hantera ärenden. De vill alltså kunna uppdatera statusen på ärendet och kommunicera med ärendeshavanden inom några knapptryckningar. Eftersom de arbeta mycket med systemet vill de ha en ögonbehagande design. 

**Konflikter mellan målen**
En elev kan lämna in en dator eller ha ett problem som hen vill ha löst med en gång. Jocke och de andra som har mycket att göra har inte tid att lösa problemet med en gång. För att ändå göra eleven lite nöjd kan de däremot informera han om när de börjat jobba med hens problem. 

Jocke vill att användare ska läsa förslag på lösningar innan de skickar in ett ärende men användare orkar inte läsa igenom allt. Detta kan lösas genom att ge förslag på lösningar som baseras på hur användaren har kategoriserat problemet och göra "förslag på lösningar sidan" lättnavigerad. 

Användarna skickar in för lite information om problemet. Detta kan lösas med ett välbyggt formulär som uppmanar användaren till att ge så mycket information om problemet som möjligt. 

# Personas
**Eleven Elvis**  

![](https://s3.amazonaws.com/uifaces/faces/twitter/vladarbatov/128.jpg) 

Elvis är en kille som går i tvåan på It-Gymnasiet Göteborg. Han bor på Hisingen med sin familj bestående av Mamma, Pappa och två yngre bröder. Han har ca 60 minuters restid till skolan på grund av dåliga bussförbindelser. Elvis är full av självförtroende och vill studera till läkare i framtiden. Han är säker på att han kan nå de höga betygen som krävs. Han är därför väldigt studiemotiverad och i behov av sin skoldator och sitt skolkonto. Han är också väldigt aktiv inom Scouterna och lägger ner mycket av sin tid där. Mellan Scouterna och plugg får han inte mycket tid över och tycker inte om onödigt tidsspill. Han är dock mycket duktig på datorer och kan navigera internet och datorprogram med enkelhet. När han har tid över löser han programmeringsproblem och utvecklar påhittade hemsidor. 


**Studenten Stina**

![](https://s3.amazonaws.com/uifaces/faces/twitter/nuraika/128.jpg)

Stina är en tjej som går i trean på IT-Gymnasiet Göteborg. Hon har precis flyttat hemifrån och har i slutet av månaden inte många kronor kvar. Hennes största dröm är att skapa sitt eget företag där hon arbetar som frilansdesigner. Hon jobbar hårt hela dagarna för att nå bra betyg och gör ofta designprototyper för kläder, hemsidor och byggnader. Hon trivs i skolan eftersom hon får ägna sig åt sina intressen men är lite besvärad av hur beroende hon är av sin dator. Hon är nämligen inte jättebra på att ta hand om den och har flera gånger lämnat in den för reparation och för support med diverse olika problem. För Stina är det viktigt att allt hon ser och gör är estetiskt tillfredsställande, allt från kläderna hon har på sig till färgerna på maten hon äter ska på något sätt se väldesignat ut.  


**Läraren Lena**

![](https://s3.amazonaws.com/uifaces/faces/twitter/stylecampaign/128.jpg)

Lena är en 55-årig kvinna som jobbar som lärare på IT-Gymnasiet Göteborg. Hon bor bekvämt nog i Landala, endast 10 minuters gång från sitt jobb. Hon bor tillsammans med sin man och har en son som nyligen flyttat ut. Lena älskar sitt jobb och brinner för att lära ut och se elever utvecklas. Hon har dock varit under mycket stress under senaste tiden på grund av äktenskapsproblem och har inte kunnat lägga ner lika mycket tid på sitt jobb som hon skulle vilja. Lena föddes på landet och hade under hela sin ungdom inte mycket kontakt med teknik. Hon har aldrig tyckt om datorer som hon tycker krånglar på helt ologiska sätt. Hennes jobb på IT-Gymnasiet har motiverat henne att implementera datorer i sitt utlärande vilket hon motvilligt insett gett goda resultat. Hon föredrar dock fortfarande penna och papper framför Word och brev framför E-mail. 


**IT-Ansvarig Adam**

![](https://s3.amazonaws.com/uifaces/faces/twitter/sauro/128.jpg)

Adam är 30 år gammal och IT-Ansvarig på ITG Göteborg. Han bor i en två vid brunnsparken och lever livet. Hans stora instresse i livet är IT. Han är gamer, programmerare och utbildad IT-tekniker. På grund av detta älskar han sitt jobb. Han brinner för att visa människor hur mycket datorer och annan teknik kan förbättra deras liv. Han vet att IT är något som bara kommer bli större i framtiden och är alltid sugen på att lära sig något nytt. Han älskar att hitta nya sätt att effektivisera sitt och andras arbete med hjälp av IT och hyser särskild förtjusning för system som är enkla att använda men som ändå erbjuder en djup funktionalitet. Adams svaghet är att han kan vara lite slarvig och ibland handlar före han tänker vilket kan leda till att han ibland till exempel råkar slänga viktiga filer eller ställer till andra mindre problem. Han är däremot väldigt duktig på att planera och lyckas alltid vara klar med sina arbetsuppgifter i tid, på grund av detta gillar han system som ger han mycket kontroll och som han kan använda för att planera sin arbetstid. 


## Scenarios
### Användare

**Ärendehantering för användare - Start till slut**

Elvis har suttit och grejat i BIOS på sin dator. Nästa dag möts han av en blåskärm så fort han startar datorn. Han vet inte hur han ska lösa problemet och vill skicka in ett ärende till IT-Support. Han går in på Helpdesken, loggar in och väljer "Registrera nytt ärende". Han väljer kategorin Dator och ger en utförlig beskrivning på hur felet uppkom. Han väljer att han inte vill få mail om när ärendet arbetas på eller uppdateras och kommer då endast få mail om att det registreras och avslutas. Han får ett mail om att ärendet är registrerat. Efter ett tag undrar Elvis hur det går för hans ärende, han klickar på länken han fått i mailet och kommer in på helpdesken och sektionen "Dina ärenden". Han ser att supporten precis har börjat arbeta på hans ärende. Efter några dagar får han ett mail om att ärendet är avslutat och att han kan hämta sin dator. 

**Uppdatera ärende**

Stina har ett ärende hon väntar på. Plötsligt kommer hon på att hon glömt nämna en viktigt detalj. Hon loggar in på  helpdesken och visar alla sin ärenden. Hon klickar på det ärendet hon vill uppdatera och kan då se uppdateringshistoriken på det. Hon klickar på "Lägg till en uppdatering" och skriver in det hon vill meddela. Hon bifogar till och med en bild för att det ska vara extra tydligt. Efter ytterligare några dagar får hon ett tips från en kompis om hur hon ska lösa problemet. Det lyckas och hon går därför in på ärendet och markerar det för stängning. 

**Användning av knowledgebasen**

Stina har problem med sin inloggning på datorn, hon kan inte låsa upp den. Hon lånar en kompis dator och registrerar ett ärende under kategorin inloggning. Hon får då en länk till en knowledgebase som hon rekommenderas kolla på innan hon skickar in ett ärende. Hon tittar igenom, hittar sitt problem och löser det utan att skicka in ett ärende. 

**Avancerad användning av knowledgebasen**

Stina har problem med sin inloggning på datorn, hon kan inte låsa upp den. Hon lånar en kompis dator och registrerar ett ärende under kategorin inloggning. Hon får då en länk till en knowledgebase som hon rekommenderas kolla på innan hon skickar in ett ärende. Hon tittar igenom, hittar sitt problem med kan inte lösa det själv. Hon klickar då på en länk i slutet av dokumentet där det står: "Om du fortfarande inte kan lösa problemet...". Då kommer hon automatiskt till vyn för att skapa ett ärende. I vyn står redan en förklaring av hennes problem och information om att hon försökt med alternativen i knowledgebasen. Hon granskar ärendet och lägger till lite information hon tycker saknas och skickar in det. 

**Rapportera problem för någon annan (Avancerat)**

Lena har en elev som har problem med sin dator som gör att han inte kan skriva ett prov. Lena behöver bedömmningsmaterial snabbt och bestämmer sig därför för att själv anmäla elevens problem så att hon kan be supporten att fixa det extra snabbt. Hon loggar in på systemet och eftersom hon är lärare ser hon altivernativt "Rapportera ett problem för en elev". Hon skriver in vem hon rapporterar problemet för och den vanliga infon. Hon väljer också att eleven ska få aviseringar via email och skickar in ärendet. 

**Skriva ut**
Elvis skulle vilja ha sitt ärende utskrivit. Han visar
 sitt specifika ärende och klickar på knappen "Skriv ut". Han kommer till en ruta han är van att se ooch väljer rätt skrivare och skriver ut. 

### Admin 

**Admins lägger till/tar bort admins**

Adam är Admin på systemet. Nu vill han att hans kollega också ska få admin-rättigheter. Han går in sektionen "Admins" där han ser alla aktuella admins i systemet. Han klickar på lägg till admin och skriver in kollegans ITG-mail. Han klickar ja på bekräftelserutan och hans kollega är nu en Admin. Efter några dagar bestämmer han sig för att kollegan inte behöver vara admin längre. Han går in på listan över admins och ser kollegans namn, han klickar på krysset bredvid namnet och ja i bekräftelserutan. Kollegan är nu inte admin längre. 

**Admins tilldelar ärenden**


Adam har lite jobb att göra med många ärenden som väntar på han. Han går in på sektionen ärenden och filtrerar på otilldelade ärenden. Han tilldelar varje ärende genom en genväg i listan till sina kollegor eller sig själv. Vissa ärenden som ser mystiska ut klickar han på och kommer då in i en vy där han kan granska informationen i ärendet. När han tilldelat alla ärenden går han till listan över tilldelade ärenden och kan planera sin arbetsdag. 

**Admins visar och tar bort gamla ärenden **

Adam letar efter flera gamla ärenden han löst för länge sedan eftersom det är dags att radera dem från systemet. Han går in i sektionen ärenden och klickar på "lösta ärenden". Han kommer då till en stor lista med alla gamla ärenden som fortfarande finns kvar i systemet. Han kan nu filtrera på Elev och Datum samt söka på ett ärendenummer. Han hittar de ärenden han söker, markerar alla  och raderar dem från systemet för gott. 

**Admins tar bort elever/lärare som inte längre går i skolan**

Adam behöver ta bort elever och lärare som inte längre går på skolan från systemet. Han går in på sektionen användare och filtrerar elever på datumet de är tillagda, de elever som inte längre går på skolan tar han bort.

**Avancerat**
Systemet håller automatiskt koll på vilka elever som går ut genom att be dom skriva in sin klass när de loggar in. När de inte längre går på skolan ges de en notis som säger att de bör bli borttagna. För lärare måste det göras manuellt eftersom de slutar lite mer oregelbundet


**Admins uppdaterar och visar ärenden**

Adam har ett ärende han ska lösa. Han går in i listan över tilldelade ärenden och väljer det som är aktuellt. Han klickar på knappen "Aktiv" så att ett mail skickas till eleven/personalen som meddelar att deras ärende är under arbete och gör så att ärendet hamnar i listan över aktiva ärenden. Han lyckas lösa problemet och stänger därför ärendet, han bifogar text med vad han gjorde och en uppdatering skickas till ärendeshavande. _(Uppdatering av ärende sker på samma sätt som för elev eller personal, se ovan)_


**Händelselogg (avancerat)**

Adam har gjort ett misstag och raderat ett ärende som han inte borde raderat. Lyckligtvis inser han det snabbt vilket innebär att det finns kvar i händelseloggen. Han går in i händelseloggen och letar upp ändringen han gjorde. Han klickar på "Återställ ändring" och ärendet finns åter igen i systemet. 

**Lägga till artikel i knowledgebase**

Adam har uppmärksammat att många ärenden handlar om samma sak, nämligen vad man ska göra om man glömt ett lösenord. Han bestämmer sig för att göra en artikel i knowledgebasen. Han går in i sektionen "Knowledgebase" och klickar på "Skapa ny artikel". Han kommer till ett formulär där han kan välja en titel och en eller flera kategorier (samma som när man skapar ett ärende) samt skriva text och bifoga filer. Han skriver en utförlig förklaring av hur man får ett nytt lösenord och klickar på "spara". Artikeln läggs då till i knowledgebasen och visas när användare skapar ett ärende inom den relevanta kategorin. 

**Avancerade funktioner som kan läggas till**

Knowledgebase-artiklar med markdown. Kunna sätta prioritet på ett ärende som lägger det i en separat lista. Genväg för senaste ärendet som uppdaterats. Lägga till ett löst problem i knowledgebasen. 