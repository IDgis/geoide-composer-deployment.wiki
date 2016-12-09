# Benodigdheden
Geoide Composer maakt gebruik van Meteor als runtime omgeving. Meteor maakt weer gebruik van MongoDB als database systeem.   
De versies van Composer, Meteor en MongoDB zijn op elkaar afgestemd.   
Een initiele database voor Crs2 wordt meegeleverd.   
Benodigde ruimte op C: of D: schijf ca 5 Gb.

Er worden 3 zip bestanden opgeleverd:
- mongodb-2.6.12.zip met mongo installatie bestand en mongo configuratie
- meteor-[versie].zip met een geinstalleerde versie van meteor
- geoide-composer-[versie].zip met een geinstalleerde versie van geoide composer

# Stappen
- Installeren van MongoDB
- Installeren van Meteor
- Installeren van Geoide Composer
- Installeren van initiele database

## Installatie van MongoDB als Windows service
#### Installatie MongoDB
``
Open het bestand mongodb-2.6.12.zip en kopieer het bestand mongodb-win32-x86_64-2008plus-2.6.12-signed.msi naar een tijdelijke folder.  Voer het MSI bestand uit als administrator en kies 'Complete Installation' (dubbelklik op dit bestand  of rechtsklik en kies Installeren).
``   
Mongo wordt in een van de standaard Windows folders geinstalleerd C:\Program Files\ of C:\Program Files (x86)\.

#### MongoDB als Windows service starten
`` 
Open het bestand mongodb-2.6.12.zip en kopieer de folder mongodb\ naar de C: schijf.   
``   
Het resultaat is dan C:\mongodb\   
``   
Open een terminal (DOS prompt)als Administrator (run as administrator) en ga naar C:\Program Files\MongoDB 2.6 Standard\bin\   
Voer het volgenden commando uit:   
C:\Program Files\MongoDB 2.6 Standard\bin> mongod --config  C:\mongodb\config\mongo.config --install
``   
Verifieer in Windows Services beheer of MongoDB service is toegevoegd en draait.   

## Installatie van Meteor

`` 
Open het bestand meteor-[versie].zip en kopieer de folder .meteor\ naar de C: schijf.
``      

`` 
Voeg het pad naar meteor (C:\.meteor) toe aan de systeem omgevingsvariabele PATH.
``


## Installatie van Geoide Composer als Windows service
#### Installatie Geoide Composer 
....

#### Geoide Composer als Windows service starten
....

## Installeren van initiele database
....

# Verificatie
....