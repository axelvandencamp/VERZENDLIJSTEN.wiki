# VERZENDLIJST nazendingen en opvolging
## Inhoud
ToDo's
* namen temptabellen moeten aangepast worden van `_AV_naam` naar `_AV_temp_naam`

Tabellen
* `_AV_myvar`
* `_AV_temp_nazendingenopvolging`
* `_AV_temp_nieuweleden`

Werking
* import huidige situatie
* nieuwe leden toevoegen
* leden huidige toestand toevoegen
## Tabellen
### _AV_myvar


    DROP TABLE IF EXISTS _AV_myvar;
    CREATE TEMP TABLE _AV_myvar (startdatum DATE, einddatum DATE, vz_blad1 DATE, vz_blad2 DATE, npblad integer);
    --start- en einddatum; datum verzending tijdschrift NPBlad1 en -NPBlad2; NPblad1 of NPblad2
    INSERT INTO _AV_myvar VALUES('2020-01-01', '2021-12-31', 1);

### _AV_temp_nazendingenopvolging

    DROP TABLE IF EXISTS _AV_temp_nazendingenopvolging;
    CREATE TABLE _AV_temp_nazendingenopvolging (lidnummer text, npblad1 integer, npblad2 integer, toevoeging date);
_AV_temp_nazendingenopvolging wordt gevuld met data uit bestand: "S:\Ledenadministratie\Databeheer\Upld\nazendingen opvolging utf8.csv"
Na de import worden `NULL` values op "0" gezet.

    UPDATE _AV_temp_nazendingenopvolging SET npblad1 = 0 WHERE COALESCE(_AV_temp_nazendingenopvolging.npblad1,0) = 0;
    UPDATE _AV_temp_nazendingenopvolging SET npblad2 = 0 WHERE COALESCE(_AV_temp_nazendingenopvolging.npblad2,0) = 0;

### _AV_temp_nieuweleden

    DROP TABLE IF EXISTS _AV_temp_nieuweleden;
    CREATE TABLE _AV_temp_nieuweleden (lidnummer text, type_lid text, aanmaak_datum text);
_AV_temp_nieuweleden wordt gevuld met de data uit het totaal bestand van de verwerking van de nieuwe leden.  Het wordt manueel klaargezet en opgeladen.
## Werking
### import huidige situatie
* aanmaak: `_AV_temp_nazendingenopvolging`
* bestaande toestand importeren met data uit bestand: "S:\Ledenadministratie\Databeheer\Upld\nazendingen opvolging utf8.csv" = toestanden laatste verzending/nazending
* in ``_AV_temp_nazendingenopvolging``
### INSERT nieuwe leden
* aanmaak: `_AV_temp_nieuweleden`
* data uit het totaal bestand van de verwerking van de nieuwe leden importeren
* in `_AV_temp_nieuweleden`
### UPDATE: `_AV_temp_nazendingenopvolging` met de nieuwe leden `_AV_temp_nieuweleden`
* alle huidige leden: actief, niet overleden en huidige lidmaatschap status IN ('paid','free','invoiced')
* adres status <> 'adres verkeerd' en geen magazine gewenst niet waar
indien `lidnummer._AV_temp_nieuweleden` reeds bestaat in `_AV_temp_nazendingenopvolging` negeren
* indien `lidnummer._AV_temp_nieuweleden` nog niet bestaat in `_AV_temp_nazendingenopvolging` het lidnummer toevoegen 
* * op basis van het veld `aanmaak_datum._AV_temp_nieuweleden` bepalen of het blad nog moet verstuurd worden
* * `aanmaak_datum._AV_temp_nieuweleden` moet vergeleken worden met de datum dat het NPblad ter beschikking was. **OPGELET:** dit is niet de datum dat de verzendlijst voor het NPblad werd aangemaakt: 
* * * we gaan ervan uit dat de nieuwe leden na die datum het blad in hun welkomstpakket kregen `toevoeging._AV_temp_nazendingenopvolging` wordt in dat geval op `now()::date -1` gezet; 
* * * indien het nieuwe leden van voor die datum betreft moet het nog opgestuurd worden;  `toevoeging._AV_temp_nazendingenopvolging` wordt in dat geval op `now()::date` gezet

### INSERT: `_AV_temp_nazendingenopvolging` met huidige leden
* voor nazendingen van NPBlad1 (`_AV_myvar.npblad` = 1): een lidnummer dat wordt toegevoegd moet altijd NP blad 1 nog krijgen.
* * indien het lidnummer reeds bestaat in `_AV_temp_nazendingenopvolging` negeren
* * indien het lidnummer nog niet bestaat in `_AV_temp_nazendingenopvolging`:
* * * `_AV_temp_nazendingenopvolging.lidnummer` toevoegen
* * * `_AV_temp_nazendingenopvolging.npblad1` = 1
* * * `_AV_temp_nazendingenopvolging.npblad2` = 0
* * * `_AV_temp_nazendingenopvolging.toevoeging` = `now()::date`
* voor nazendingen van NPBlad2 (`_AV_myvar.npblad` = 2): een lidnummer dat wordt toegevoegd moet altijd NP blad 1 & -2 nog krijgen.
* * indien het lidnummer reeds bestaat in `_AV_temp_nazendingenopvolging` negeren
* * indien het lidnummer nog niet bestaat in `_AV_temp_nazendingenopvolging`:
* * * `_AV_temp_nazendingenopvolging.lidnummer` toevoegen
* * * `_AV_temp_nazendingenopvolging.npblad1` = 1
* * * `_AV_temp_nazendingenopvolging.npblad2` = 1
* * * `_AV_temp_nazendingenopvolging.toevoeging` = `now()::date`

ook hier enkel voor 
* alle huidige leden: actief, niet overleden en huidige lidmaatschap status IN ('paid','free','invoiced')
* adres status <> 'adres verkeerd' en geen magazine gewenst niet waar

### UPDATE: `_AV_temp_nazendingenopvolging` met huidige leden
* voor nazendingen van NPBlad1 (`_AV_myvar.npblad` = 1):
* * indien het lidnummer reeds bestaat in `_AV_temp_nazendingenopvolging` en `_AV_temp_nazendingenopvolging.npblad1` = 0
* * * `_AV_temp_nazendingenopvolging.npblad1` = 1
* * * `_AV_temp_nazendingenopvolging.npblad2` = 0 (zou al op 0 moeten staan en kan dus in principe genegeerd worden)
* * * `_AV_temp_nazendingenopvolging.toevoeging` = `now()::date`
* * indien het lidnummer reeds bestaat in `_AV_temp_nazendingenopvolging` en `_AV_temp_nazendingenopvolging.npblad1` = 1
* * * negeren
* voor nazendingen van NPBlad2 (`_AV_myvar.npblad` = 2):
* * indien het lidnummer reeds bestaat in `_AV_temp_nazendingenopvolging` en `_AV_temp_nazendingenopvolging.npblad1` = 0
* * * `_AV_temp_nazendingenopvolging.npblad1` = 1
* * indien het lidnummer reeds bestaat in `_AV_temp_nazendingenopvolging` en `_AV_temp_nazendingenopvolging.npblad1` = 1
* * * `_AV_temp_nazendingenopvolging.npblad1` = 0 (indien npblad1 op 1 staat werd het in een vorige verzending verzonden en moet dat dus niet opnieuw gebeuren)
* * indien het lidnummer reeds bestaat in `_AV_temp_nazendingenopvolging` en `_AV_temp_nazendingenopvolging.npblad2` = 0
* * * `_AV_temp_nazendingenopvolging.npblad2` = 1
* * * `_AV_temp_nazendingenopvolging.toevoeging` = `now()::date`
* * indien het lidnummer reeds bestaat in `_AV_temp_nazendingenopvolging` en `_AV_temp_nazendingenopvolging.npblad2` = 0
* * * negeren

ook hier enkel voor 
* alle huidige leden: actief, niet overleden en huidige lidmaatschap status IN ('paid','free','invoiced')
* adres status <> 'adres verkeerd' en geen magazine gewenst niet waar

### EXPORT: verzendlijst
### EXPORT: `_AV_temp_nazendingenopvolging` + overschrijven upload file




