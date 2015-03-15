Här är listan på krav för lösningen.

Övergripande
* Ö1. Inget får byggas som inte kan spåras till ett specifikt krav.
* Ö2. All access till databasen skall gå via webbtjänster baserade på stored procedures.
* Ö3. Alla tabeller skall ha webbtjänst för manipulering av data.
* Ö4. Ingen kod får skrivas förrän enhetsmötet är *incheckade* för TDD.
* Ö5. Kod som inte löser ett problem i ett TDD-test får inte skrivas.
* Ö6. Lösningen skall vara minsta möjliga för att få tidredovisning till Lotte.
* Ö7. Data skapas bara, ingen uppdatering. Förändring via ny post.

Datamodell
* D1 Alla tabeller måste ha ett namn bestående av minste två ord separerade med _.
* D2 Alla kolumner har en domän angiven som sista nod (efter sista _).
* D3 Ingen kolumn får ha en domän som inte är definierad i datadomän.txt
* D4 Alla kolumners definition skall följa domänens spec.
* D5 Reglerna för datamodellen skall valideras automatiskt då tabeller skapas. Det görs via en databastrigger.
* D6 Kvalitetskontrollen definieras i ett separat schema så rätt att ändra den inte ges till den som får ändra
     systemets objekt.

Konsulter
* K1. Det skall gå att registrera nya konsulter.
* K2. Det skall gå att inaktivera konsulter.
* K3. Det skall gå att registrera kunder.
* K4. Det skall gå att registrera projekt på en kund.
* K5. Det skall gå att koppla projekt till konsulter.
* K6. Konsulter skall bara kunna lägga tid på projekt de är kopplade till.

Tidrapportering
* T1. Tid skall gå att redovisa i hela och halva timmar.
* T2. Tid skall redovisas per dag.
* T3. Tid skall inte kunna registreras mot inaktiva projekt.
* T4. Mer tid än definierad max per dag eller totalt för konsulten kan inte registreras.
* T5. Tid kan inte registreras mot stängda rapporter.
* T6. Data kan sparas som draft och sen skickas när konsulten anser rapporten vara komplett.
* T7. Vid komplett rapport skapas månadsrapport i Google Drive och email skickas till Rebecca.

Webapplikation
* W1. Byggd i APEX och 100% baserad på webbtjänster.
* W2. Tillåter registrering av enligt krav för tidrapportering.
* W3. Byggd med responsive design som hanterar iphone, iPad, och desktop storlek på skärm.
* W4. Fokus på enkelhet för tidrapportering. Minimera antal sidladdningar och steg för redovisning av tid.

IOS-applikation
* I1. Byggd med Swift och med autolayout för att hantera både iPhone och iPad.
* I2. Hanterar alla krav under Tidrapportering.
* I3. 100% baserad på webbtjänster
* I4. Fokuserad på enkelhet för tidrapportering
* I5. Inloggning skall kommas ihåg

Säkerhet
* S1. Låg nivå, men egen säkerhet behövs så att både IOS och Webb kan logga på med samma mekanism.
* S2. Webbtjänst.
* S3. Ingen admin eller gruppalternativ i fas 1
* S4. I den mån adnin behövs har alla åtkomst till det i fas 1
* S5. Tre-schema arkitektur, med parsing schema för båda applikationerna som samma access-schema.
