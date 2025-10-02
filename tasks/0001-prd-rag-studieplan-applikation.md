# PRD: RAG-baserad Studieplan Applikation för Elever

## Introduktion/Översikt

Denna applikation är en RAG (Retrieval-Augmented Generation) baserad studieplan som hjälper elever genom skolgången baserat på Skolverkets krav. Applikationen löser problemet med att elever har svårt att förstå vad som krävs i läxorna, föräldrar vet inte hur de ska hjälpa sina barn med skolarbetet, och det saknas tydlig koppling mellan läxor och Skolverkets läroplaner.

**Huvudmål:** Skapa en intelligent studieplan som kan analysera elevers läxor och generera anpassade studieplaner baserat på Skolverkets krav och olika pedagogiska metoder.

## Mål

1. **Automatisera studieplanering:** Elever ska kunna ladda upp en enskild läxa och få en komplett studieplan som visar vilka kunskaper som behövs
2. **Koppla läxor till läroplaner:** Säkerställa att alla läxor är kopplade till relevanta delar av Skolverkets läroplaner
3. **Ge pedagogisk vägledning:** Erbjuda olika metoder och strategier för att lösa samma problem
4. **Konfigurerbar beteende:** Möjliggöra anpassning av applikationens beteende genom regelbaserad konfiguration
5. **Skalbar datakälla:** Stödja flera datakällor som kan förändras över tid

## Användarscenarier

### Primärt scenario
**Som elev i årskurs 6 vill jag ladda upp min matte-läxa så att jag får en studieplan som visar vilka kunskaper jag behöver**

- Eleven laddar upp en matte-läxa (PDF, bild, text)
- Systemet analyserar läxan och identifierar relevanta kunskaper från Skolverkets läroplaner
- Eleven får en strukturerad studieplan med:
  - Vilka specifika kunskaper som behövs
  - Olika metoder för att lära sig dessa kunskaper
  - Steg-för-steg vägledning
  - Relevanta resurser och material

### Sekundära scenarier
- **Som elev vill jag få olika metoder för att lösa samma problem** - Systemet erbjuder flera pedagogiska tillvägagångssätt
- **Som elev vill jag förstå hur min läxa kopplar till större kunskapsområden** - Systemet visar kopplingar till bredare ämnesområden

## Funktionella krav

### 1. Filuppladdning och analys
1.1. Systemet ska kunna acceptera läxor i format: PDF, bilder (JPG, PNG), och textfiler
1.2. Systemet ska kunna extrahera text och struktur från uppladdade filer
1.3. Systemet ska kunna identifiera ämne och svårighetsgrad från läxan

### 2. RAG-funktionalitet
2.1. Systemet ska kunna söka i Skolverkets API för relevanta läroplaner
2.2. Systemet ska kunna söka i läroböcker och utbildningsmaterial
2.3. Systemet ska kunna söka i pedagogiska metoder och strategier
2.4. Systemet ska kunna kombinera information från flera källor

### 3. Studieplan-generering
3.1. Systemet ska generera en strukturerad studieplan baserat på analyserad läxa
3.2. Studieplanen ska innehålla specifika kunskaper som behövs
3.3. Studieplanen ska innehålla olika metoder för att lära sig dessa kunskaper
3.4. Studieplanen ska innehålla steg-för-steg vägledning
3.5. Studieplanen ska innehålla relevanta resurser och material

### 4. Konfigurerbarhet
4.1. Systemet ska ha en regelbaserad konfigurationsmodul
4.2. Regler ska kunna ändras utan att behöva ändra kod
4.3. Regler ska kunna påverka hur systemet analyserar läxor
4.4. Regler ska kunna påverka hur studieplaner genereras
4.5. Regler ska kunna påverka vilka datakällor som används

### 5. Datakällshantering
5.1. Systemet ska kunna integrera med Skolverkets API
5.2. Systemet ska kunna lägga till nya datakällor dynamiskt
5.3. Systemet ska kunna uppdatera befintliga datakällor
5.4. Systemet ska kunna hantera förändringar i datakällor över tid

### 6. Användargränssnitt
6.1. Systemet ska ha en enkel och barnvänlig design
6.2. Systemet ska vara lätt att använda för elever i grundskolan
6.3. Systemet ska ha en drag-and-drop funktion för filuppladdning
6.4. Systemet ska visa studieplaner på ett tydligt och strukturerat sätt

## Icke-mål (Utanför omfattning)

- **Ersätta lärare eller klassrum:** Applikationen är ett hjälpmedel, inte en ersättning för pedagogisk vägledning
- **Ge betyg eller bedömningar:** Systemet ger inte betyg eller bedömer elevers prestationer
- **Lagra personlig information:** Systemet lagrar inte känslig personlig information om elever
- **Realtidskommunikation:** Systemet erbjuder inte chatt eller direktkommunikation med lärare
- **Automatisk rättning:** Systemet rättar inte läxor automatiskt

## Designöverväganden

### Användarupplevelse
- **Barnvänlig design:** Färgglad, enkel och intuitiv interface
- **Drag-and-drop:** Enkel filuppladdning med visuell feedback
- **Tydlig struktur:** Studieplaner presenteras i logiska sektioner
- **Responsiv design:** Fungerar på olika enheter (dator, tablet, mobil)

### Visuella element
- Ikoner och illustrationer som är lämpliga för barn
- Tydlig typografi som är lätt att läsa
- Färgkodning för olika ämnen och svårighetsgrader
- Progressiva indikatorer för att visa framsteg

## Tekniska överväganden

### RAG-implementering
- **Vector database:** För att lagra och söka i embeddings av läroplaner och material
- **LLM-integration:** För att generera naturliga språk-svar baserat på hämtad information
- **API-integration:** För att ansluta till Skolverkets API och andra datakällor

### Konfigurationssystem
- **Regelbaserad konfiguration:** JSON eller YAML-baserade regler som kan ändras utan kodändringar
- **Hot-reloading:** Möjlighet att uppdatera regler utan att starta om systemet
- **Validering:** Automatisk validering av konfigurationsregler

### Datakällshantering
- **Modulär arkitektur:** Möjlighet att enkelt lägga till nya datakällor
- **Caching:** Effektiv cachning av data från externa källor
- **Synchronisering:** Automatisk uppdatering av data från källor

### Prestanda
- **Asynkron bearbetning:** För att hantera tunga analyser utan att blockera användargränssnittet
- **Caching:** För att minska laddningstider för ofta använda data
- **Skalbarhet:** Möjlighet att hantera många samtidiga användare

## Framgångsmått

1. **Användaradoption:** Antal elever som använder systemet regelbundet
2. **Användarupplevelse:** Genomsnittlig tid från uppladdning till mottagen studieplan
3. **Kvalitet:** Användarfeedback på relevansen och användbarheten av genererade studieplaner
4. **Teknisk prestanda:** Systemets svarstider och tillgänglighet
5. **Datakällsutnyttjande:** Effektiv användning av tillgängliga datakällor

## Öppna frågor

1. **Åldersgrupp:** Vilka specifika årskurser ska systemet fokusera på initialt?
2. **Ämnesprioritering:** Vilka ämnen ska prioriteras först (matematik, svenska, etc.)?
3. **Språkstöd:** Ska systemet stödja flera språk eller endast svenska?
4. **Offline-funktionalitet:** Behöver systemet fungera offline eller endast online?
5. **Integration:** Ska systemet integrera med befintliga skolplattformar?
6. **Moderering:** Behöver genererade studieplaner modereras innan de visas för elever?
7. **Användarautentisering:** Ska elever logga in eller kan systemet användas anonymt?
8. **Datahantering:** Hur länge ska uppladdade läxor och genererade studieplaner sparas?


