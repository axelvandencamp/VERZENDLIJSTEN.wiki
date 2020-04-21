# VERZENDLIJST nazendingen en opvolging
## Inhoud
ToDo's
* namen temptabellen moeten aangepast worden van `_AV_naam` naar `_AV_temp_naam`

Tabellen
* _AV_myvar
* _AV_nazendingenopvolging
* _AV_nieuweleden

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

### _AV_nazendingenopvolging

    DROP TABLE IF EXISTS _AV_nazendingenopvolging;
    CREATE TABLE _AV_nazendingenopvolging (lidnummer text, npblad1 integer, npblad2 integer, toevoeging date);
_AV_nazendingenopvolging wordt gevuld met data uit bestand: "S:\Ledenadministratie\Databeheer\Upld\nazendingen opvolging utf8.csv"
Na de import worden `NULL` values op "0" gezet.

    UPDATE _AV_nazendingenopvolging SET npblad1 = 0 WHERE COALESCE(_AV_nazendingenopvolging.npblad1,0) = 0;
    UPDATE _AV_nazendingenopvolging SET npblad2 = 0 WHERE COALESCE(_AV_nazendingenopvolging.npblad2,0) = 0;

### _AV_nieuweleden

    DROP TABLE IF EXISTS _AV_nieuweleden;
    CREATE TABLE _AV_nieuweleden (lidnummer text, type_lid text, aanmaak_datum text);
_AV_nieuweleden wordt gevuld met de data uit het totaal bestand van de verwerking van de nieuwe leden.  Het wordt manueel klaargezet en opgeladen.
## Werking
### import huidige situatie
* aanmaak: _AV_nazendingenopvolging
* bestaande toestand importeren met data uit bestand: "S:\Ledenadministratie\Databeheer\Upld\nazendingen opvolging utf8.csv" = toestanden laatste verzending/nazending
### import nieuwe leden
* aanmaak: _AV_nieuweleden
* data uit het totaal bestand van de verwerking van de nieuwe leden importeren
### update: _AV_nazendingenopvolging
* _AV_nazendingenopvolging vergelijken met _AV_nieuweleden
* op basis van settings in _av_myvar en de data uit _av_nieuweleden
* nieuwe leden na verschijnen NPblad aanduiden als blad OK
* * 1 in 
### leden huidige toestand toevoegen



