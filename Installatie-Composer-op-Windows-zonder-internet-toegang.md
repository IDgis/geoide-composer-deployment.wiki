# Benodigdheden
Geoide Composer maakt gebruik van Meteor als runtime omgeving. Meteor maakt weer gebruik van MongoDB als database systeem.   
De versies van Composer, Meteor en MongoDB zijn op elkaar afgestemd.   
Een initiële database voor Crs2 wordt meegeleverd.   
Benodigde ruimte op C: of D: schijf ca 5 Gb.

Er worden 3 zip bestanden via mail aangeleverd:
- mongodb-2.6.12.zip met mongo installatie bestand en mongo configuratie
- meteor-[versie].zip met een geinstalleerde versie van meteor
- geoide-composer-[versie].zip met een geinstalleerde versie van Geoide Composer

# Stappen
- Installeren van MongoDB
- Installeren van Meteor
- Installeren van Geoide Composer
- Installeren van initiële database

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
Voer het volgende commando uit:   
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
``Open het bestand geoide-composer-[versie].zip en kopieer de folder geoide-composer\ naar de C: schijf.``   

Het resultaat is dan C:\geoide-composer

#### Geoide Composer als Windows service starten
1. Open een terminal (als administrator uitvoeren) en ga naar folder ``C:\geoide-composer\nssm\`` en   
start de batch bestand nssm-install-meteor-service.bat met de volgende parameters:   
``nssm-install-meteor-service.bat [lokatie meteor installaties] [meteor programma naam] [meteor poort]``   
``nssm-install-meteor-service.bat C: geoide-composer 3010``   
2. Start Windows Service beheer op.     
3. Ga naar de service ``geoide-composer`` en start de service.   
   
##### Toelichting bij Geoide Composer als service starten:
Parameters nssm-install-meteor-service.bat:   
``[lokatie meteor installaties]`` hoofdlokatie van Geoide Composer installaties bijv. ``C:``   
``[meteor programma naam]`` een subfolder van de hoofdlokatie bijv. ``geoide-composer-test``   
  De *service naam* en *database naam* worden gelijk aan de *programma naam*   
``[meteor poort]``
Kies meteor poorten uit de reeks 3010, 3020, 3030 etc.   
Elk meteor programma moet een uniek poort nummer krijgen.   
*Voorbeelden:*   
1. bij installatie op ``C:\geoide-composer-test\`` :   
      ``nssm-install-meteor-service.bat  C:  geoide-composer-test  3010``   
   de service en database naam worden dan 'geoide-composer-test'   
2. bij installatie op ``C:\geoide-composer\live\`` :   
      ``nssm-install-meteor-service.bat  C:\geoide-composer  live  3020``   
   de service en database naam worden dan 'live'    
  

## Installeren van initiële database
#### Installeren initiële dataset voor CRS in Geoide Composer 
De database van Geoide Composer kan voor gebruik worden gevuld. Er is data beschikbaar gemaakt voor CRS2 gebruikers.   
Stappen:

1. stop de service ``geoide-composer``   
2. Open een terminal (DOS prompt) en ga naar C:\Program Files\MongoDB 2.6 Standard\bin\   
   Voer het restore commando uit:   
   ``C:\mongodb\scripts\mongo-restore.bat C:\geoide-composer\data\geoide-composer-basis_crs2 geoide-composer``    
   Waarbij geoide-composer (de database naam) gelijk is aan de programma naam en de service naam.   
3. (her)start de service ``geoide-composer``  


## Configuratie van Geoide Composer en Geoide Viewer 
#### Lokatie van de Geoide Viewer opgeven aan Geoide Composer
 De configuratie van de Geoide Composer staat in het bestand ``C:\geoide-composer\conf\settings.json``     
 Dit bestand heeft de volgende structuur:
 
    {
      "viewer": {
        "reloadConfigUrl": "http://<VIEWER-HOST>:<VIEWER-POORT>/geoide/refresh"
      },
      "legendGraphic": {
        "uploadFolder": "C:/geoide-crs-config/images/"
      },
      "requestcache": {
        "delay" : 600000 
      }
    }

Dit bestand kan gewijzigd worden met een teksteditor zoals Windows kladblok of NotePad++.   
De volgende onderdelen moeten aangepast worden aan de huidige Composer instantie:
  * reloadConfigUrl - dit is de url van de Geoide Viewer.
     ``<VIEWER-HOST>`` is de host naam waarop de Geoide Viewer is geïnstalleerd   
     ``<VIEWER-POORT>`` is de poort waarop de Geoide Viewer is te benaderen (bijvoorbeeld 9000). Deze kan gevonden worden in de viewer configuratie   
    Geoide Composer roept deze url aan telkens als er iets wordt opgeslagen.    
    Hierdoor blijft de Viewer up-to-date bij wijzigingen met de Composer.   
  * uploadFolder - dit is de folder waar legendGraphic plaatjes, die met de Geoide Composer zijn geüpload, worden bewaard.   
    Het is aan te bevelen om hier de locatie van de images folder van de viewer configuratie te gebruiken bijv   "C:/geoide-crs-config/images/"  (gebruik hier "/" in plaats van de in Windows gebruikelijke "\"). 

#### Lokatie van Geoide Composer opgeven aan de Geoide Viewer 
In de configuratie van Geoide Viewer staan de url's waarmee de database van Geoide Composer kan worden opgehaald.   
Het configuratie bestand staat in ``crs-geoide.conf``, bijvoorbeeld:   
``C:\geoide-crs\conf\crs-geoide.conf``

In de 'resources' items staat de url van de Geoide Composer:   

      geoide.service.components{
          mapProvider {              
              resources.maps = "http://localhost:3020/json-gv-api-maps"
              resources.services = "http://localhost:3020/json-gv-api-services"
              resources.featureTypes = "http://localhost:3020/json-gv-api-featuretypes"
              resources.serviceLayers = "http://localhost:3020/json-gv-api-servicelayers"
              resources.layers = "http://localhost:3020/json-gv-api-layers"
              configDir = null
          }
          imageProvider {
              dir = null
          }
      }   
   
Pas hier de url aan (meestal alleen het poortnummer dat bij installatie van Geoide Composer is opgegeven).

Toelichting: deze urls worden aangeroepen, telkens als de Composer een refresh commando richting de Viewer geeft.   
Hierdoor kan de Viewer het kaartbeeld vernieuwen als in de Composer aanpassingen zijn aangebracht.

# Verificatie
``
Ga met een browser naar adres http://localhost:POORT, waar POORT het nummer is wat met de installatie van Geoide Composer is opgegeven.
``   

Als alles goed is, verschijnt na enige tijd het hoofdscherm van de Composer en zijn er ook al services, lagen en kaarten geconfigureerd.   

NB. Het opstarten in de browser, nadat de service is gestart, kan enige tijd duren omdat meteor eerst de applicatie moet bouwen.   
