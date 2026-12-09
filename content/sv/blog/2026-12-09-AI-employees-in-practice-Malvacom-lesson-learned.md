---
title: "AI-medarbetare i praktiken"
date: 2026-12-09
draft: false
thumbnail: "/images/blog/2026-12-09-Mobilix-Agentic-AI-Emplyees-thumbnail.png"
tags:
  - AI
  - Agentic AI
  - Software Governance
  - IT Governance
  - Mobilix
---
## Lärdomar från Malvacom

![Malvacoms presentation om hur man arbetar med intelligenta agenter som medarbetare](/images/blog/2026-12-09-Mobilix-Agentic-AI-Emplyees.png)
På Onsdag 4 november 2026, vid ett event som [**Blue Science Park**](https://www.bluesciencepark.se/) i Karlskrona arrangerade, höll **Eric Anderbjörk** tillsammans med två kollegor från [**Malvacom**](https://malvacom.com/) en presentation om AI-medarbetare och hur de tar sig an dem internt och hur de säljer dem till kunder. Han presenterade gruppen, som består av ett holdingbolag för innovation, Malvacom som konsultbolag för mjukvara, [**Mobilix**](https://mobilix.io/) (SaaS- och betallösningar för kollektivtrafiken i Sverige) och ett labb för att sälja AI-medarbetare. I presentationen beskrev han att arbetet med chattar som **ChatGPT** eller **Claude** i själva verket är att agera i ett statiskt fönster: man ställer en fråga, får ett svar och går själv vidare med svaren. En AI-medarbetare sätts däremot in i en arbetskontext, agerar autonomt, plockar upp uppgifter själv och tar dem i mål.


## Onboarding av en AI-medarbetare som när man tar in en nyanställd

För att ta in en agentisk AI-medarbetare på samma sätt som nyanställda behöver man först göra en onboarding av den med kontexten för de uppgifter den ska utföra. Vanligtvis handlar det om följande:
- **Triggers:** till exempel hur den ska plocka upp ett ärende eller en uppgift från kommunikationskanaler eller digitala arbetssystem.
- **Roll:** en arbetsbeskrivning med begränsningar, alltså vad agenten får göra och vad den inte får göra.
- **Verktyg:** att introducera och ge access till de verktyg som behövs, som projektledningssystem, lagringsutrymmen och andra interna system.
- **Minne:** att ge agenten data den kan använda för att hantera sina uppgifter och lära sig av framgångar och misstag under arbetets gång.
- **Handledare:** att koppla AI-medarbetaren till en person som leder och kontrollerar arbetet.

## Presentation av AI-medarbetarna och hur de fungerar

De presenterade flera AI-medarbetare som de arbetar med dagligen. En personlig assistent som heter **Aida** tar mötesanteckningar och sköter kalendern i det interna arbetet, koordinerar möten och draftar svar på mejl. En bolagsjurist som följer upp och granskar avtal, en intern webbyrå som sköter bolagets webbplatser och en AI-utvecklare som nyligen har ersatt en utvecklare. Aida jobbar också i ett projekt för hållplatsinventering i norra Sverige och fungerar dessutom som resguide och kundtjänst som pratar med resenärer via chatt och telefon. Hon har en annan AI-medarbetare som heter **Bella**, som hittar bokningsförfrågningar i mejlen och skriver utkast på svar, men det är en människa som godkänner det som skickas. Efter en månad i drift har alla meddelanden och mejl skickats till kunderna utan att någon ändring behövts.

## Två nya produkter från Mobilix

Talarna berättade därefter mer om Mobilix två nya produkter, **Kompass** och **Aida**. Kompass är resesöket, byggt på [**OpenTripPlanner**](https://www.opentripplanner.org/) med hela Sveriges kollektivtrafik i grunden, och under användningen bestämmer användaren själv vad en bra resa är, till exempel i fråga om antal byten, gångavstånd till hållplatsen eller val av tåg och buss. Aida är den dygnet runt tillgängliga samtalsassistenten som resenären kan prata med via chatt, röst och telefon. Hon kan de regler och skills som behövs för att hantera kunderna, visar källan till sina svar, ser var bussen är just nu och följer resenären hela vägen till biljettköpet. Gruppens nästa steg är att Aida även ska finnas som en integrerad del av ChatGPT och Claude, så att användaren kan använda henne även via de chattarna.

## Lärdomar från arbetet med utvecklaragenten

Den här delen av presentationen innehöll intressanta erfarenheter av att arbeta med intelligenta agenter för publik med bakgrund inom mjukvaruutveckling. Utifrån talarnas erfarenhet blir definierade processer oftast till återkommande loopar när man arbetar med agenter, som man agentifierar steg för steg. Underhållsprocessen är ett exempel och följer den här cykeln: ärendet kommer in, analyseras, en åtgärd föreslås, godkänns och går till produktion. Agenten har samma access som en människa och sitter också med i teamets möten, men kan inte pilla direkt i koden. Dess beteende styrs av en **"konstitution"**: agenten får inte hitta på något själv, ska bara utföra godkända uppgifter i backloggen, inte gissa i onödan utan fråga, och jobba lugnt så att den inte stressar teamet. Resultaten sparas i logg och minne, och ett lås förhindrar att två kloner jobbar samtidigt på samma ärende. För att inte bli alltför beroende av aktörer utanför bolaget används olika modeller för olika uppgifter, och bolagets tekniska team har dessutom utvecklat en kontrollstation som övervakar och utbildar agenterna. Genomgående prioriteras säkerhet och regelefterlevnad, och det måste alltid vara en människa som har kontroll.

## Frågor från publiken

I slutet av presentationen svarade talarna på några frågor från publiken. På en fråga om **hur de säljer de nya produkterna** svarade de att man oftast börjar med att bygga en prototyp i deras eget labb, och att kunden därefter kan ta över den i sin egen infrastruktur och driva den själv. Mest tid vid ett sådant införande går åt till granskning och anpassning till regelverk och regulatoriska frågor, inte till teknisk anpassning eller utveckling.

På frågan om **mottagandet hos kunder** svarade de att deras erfarenhet är att personer med teknisk bakgrund och utvecklare är skeptiska till den här sortens samarbete och produkter, medan icke-tekniska kunder är mer positiva och inte ser det som ett hot, eftersom de får en konkret upplevelse av att slippa repetitiva uppgifter.

En annan fråga gällde **underhåll eller att bygga från scratch**. Svaret var att till skillnad från mänskliga utvecklare, som oftast inte vill rätta buggar i gamla system och alltid vill bygga något nytt, fungerar utvecklaragenter bättre på legacy-system. Utmaningen att få en helhetsbild av ett stort system och att dokumentera och ändra det finns dock fortfarande kvar.

Den sista frågan gällde **kostnaden för produktutveckling** jämfört med traditionella metoder som bygger på mänskliga utvecklare. Talarna förklarade att man för att arbetet med agenter ska löna sig använder billigare modeller för enklare uppgifter och starkare modeller för mer komplexa, och att vissa av dessa ramverk dessutom gör växlingen mellan billigare och dyrare modeller automatiskt.