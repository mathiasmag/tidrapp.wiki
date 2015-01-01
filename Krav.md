Här är listan på krav för lösningen.

Övergripande
* Ö1. Inget får byggas som inte kan spåras till ett specifikt krav.
* Ö2. All access till databasen skall gå via webbtjänster baserade på stored procedures.
* Ö3. Alla tabeller skall ha webbtjänst för manipulering av data.
* Ö4. Ingen kod får skrivas förrän enhetsmötet är *incheckade* för TDD.
* Ö5. Kod som inte löser ett problem i ett TDD-test får inte skrivas.
* Ö6. Lösningen skall vara minsta möjliga för att få tidredovisning till Lotte.
* Ö7. Data skapas bara, ingen uppdatering. Förändring via ny post.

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
