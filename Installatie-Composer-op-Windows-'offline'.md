# Inleiding
Deze installatieprocedures is niet zoals een standaard meteor applicatie wordt geinstalleerd. Het is hier de bedoeling dat een kant en klaar systeem wordt opgeleverd bij de klant. Op de klant computer gaan we er vanuit dat er geen toegang tot het internet is.
Dit zorgt ervoor dat meteor niet geinstalleerd kan worden en ook het programma niet zijn eigen afhankelijkheden qua packages kan ophalen. Er wordt dus een van te voren gebouwde applicatie opgeleverd. Deze staat al klaar om gebruikt te worden.


Hoe deze applicatie gebouwd wordt, is [hier](https://github.com/IDgis/geoide-composer-deployment/wiki/Voorbereiden-offline-installatie) omschreven.

# Systeemvereisten
- Windows versie 2008R2, 2012, 2012R2 of 2016 ivm Mongo 2.6
- Altijd minimaal 2 GB aan vrije ruimte op de harde schijf waar Mongo de logs bewaart. Zonder deze vrije ruimte werkt Mongo niet.

# Benodigdheden
Geoide Composer maakt gebruik van Meteor als runtime omgeving. Meteor maakt weer gebruik van MongoDB als database systeem.   
De versies van Composer, Meteor en MongoDB zijn op elkaar afgestemd.   
Een initiële database voor CRS2 wordt meegeleverd.   
Benodigde ruimte op C: of D: schijf ca 2 Gb. Let op: MongoDB heeft ook meer dan 2GB aan vrije ruimte nodig voor de log bestanden.

De volgende 5 bestanden moeten op de server aanwezig zijn:
1. het [7-zip](https://www.7-zip.org/) installatiebestand: [7z[versieNr].exe](https://www.7-zip.org/). 7-zip is nodig bij het uitpakken van 7z bestanden
2. het MongoDB installatiebestand: [mongodb-win32-x86_64-2008plus-2.6.12-signed.msi](http://downloads.mongodb.org/win32/mongodb-win32-x86_64-2008plus-2.6.12-signed.msi)
3. configuratiebestanden voor mongo: [mongodb-[versieNr].zip](https://148.251.183.26/geoide-installatie/mongodb-1.0.1.zip)
4. een zip-bestand met een geinstalleerde meteor instantie: [meteor-[versieNr].zip](https://148.251.183.26/geoide-installatie/meteor-1.8.1.zip)
5. een zip-bestand van een geinstalleerde geoide-composer: [geoide-composer-installed-[versieNr].zip](https://148.251.183.26/geoide-installatie/geoide-composer-installed-v1.2.2.zip)


# Stappen
- Installeren van 7z
- Installeren van MongoDB
- Installeren van Meteor
- Installeren van Geoide Composer
- Installeren van initiële database

## Algemeen
Onderstaande instructie gaat uit van installatie op C:. De Geoide Composer kan ook op een andere schijf worden geïnstalleerd. Lees in dat geval de door u gekozen schijfletter waar in onderstaande instructie schijf C wordt genoemd.

## Installatie van 7z
``Open het bestand 7z.zip en kopieer het bestand 7z[versieNr].exe naar een tijdelijke folder.``    
``Dubbelklik op het installatie bestand om de installatie uit te voeren.``    

Pak vervolgens alle andere .7z en .zip files uit met 7z. 

## Installatie van MongoDB als Windows service

#### Installatie MongoDB
``
Voer het bestand mongodb-win32-x86_64-2008plus-2.6.12-signed.msi uit als administrator en kies 'Complete Installation' (dubbelklik op dit bestand  of rechtsklik en kies Installeren).
``   

Mongo wordt in de standaard Windows folders geinstalleerd C:\Program Files\ .

`` 
Voeg het pad "C:\Program Files\MongoDB 2.6 Standard\bin" toe aan de systeem omgevingsvariabele PATH.
``

#### MongoDB als Windows service starten
`` 
Pak het bestand mongodb-[versieNr].zip uit in de map C:\ .
``   

Het resultaat is dan C:\mongodb\   

``
Open een terminal (DOS prompt) als Administrator (run as administrator)
``

Voer het volgende commando uit** :

``
mongod --config  C:\mongodb\config\mongo.config --install
``   

** Als mongodb-[versieNr].zip in een andere schijf dan C: is uitgepakt, pas dan eerst de schijfletter in mongo.config aan.

Verifieer in Windows Services beheer of MongoDB service is toegevoegd en draait.   

## Installatie van Meteor

`` 
Pak het bestand meteor-[versie].7z uit in de map C:\. 
``      
Dit resulteert in de map C:\\.meteor

`` 
Voeg het pad C:\.meteor toe aan de systeem omgevingsvariabele PATH.
``


## Installatie van Geoide Composer als Windows service
#### Installatie Geoide Composer 
``Pak het bestand geoide-composer-installed-[versie].7z uit in de map C:\.``   

Het resultaat is dan C:\geoide-composer

#### Geoide Composer als Windows service starten
1. Open een terminal (als administrator uitvoeren) en ga naar folder ``C:\geoide-composer\nssm\`` en 
start het batch bestand ``nssm-install-meteor-service.bat`` met de volgende parameters:   
``nssm-install-meteor-service.bat [lokatie meteor installaties] [meteor programma naam] [meteor poort]``     
Voorbeeld: ``nssm-install-meteor-service.bat C: geoide-composer 3010``    
[lokatie meteor installaties] : schijfletter van Geoide Composer installatie bijv. C:    
[meteor applicatienaam] : geoide-composer    
[meteor poort] : tcp poort die door meteor gebruikt moet worden, bijv 3010    
2. Start Windows Service beheer op, selecteer de service ``geoide-composer`` en start de service.
  
## Installeren van initiële database
#### Installeren initiële dataset voor CRS2 in Geoide Composer 
De database van Geoide Composer moet vóór het eerste gebruik worden gevuld.    
Stappen:    
1. Stop de Windows service ``geoide-composer``   
2. Open een terminal (DOS prompt)     
   Voer het restore commando uit:   
   ``C:\mongodb\scripts\mongo-restore.bat C:\geoide-composer\data\geoide-composer-basis_crs2 geoide-composer``    
   Waarbij geoide-composer (de database naam) gelijk is aan de programma naam en de service naam.   
3. Start de service ``geoide-composer``   

## Configuratie van Geoide Composer met Geoide Viewer 
#### Locatie van de Geoide Viewer opgeven aan Geoide Composer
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
     ``<VIEWER-POORT>`` is de poort waarop de Geoide Viewer is te benaderen (bijvoorbeeld 9000).    
    Deze kan gevonden worden in de viewer configuratie.   
    Geoide Composer roept deze url aan telkens als er iets wordt opgeslagen.    
    Hierdoor blijft de Viewer up-to-date bij wijzigingen met de Composer.   
  * uploadFolder - dit is de folder waar legendGraphic plaatjes, die met de Geoide Composer zijn geüpload, worden bewaard.   
    Bijv   "C:/geoide-composer/images/"  (gebruik hier "/" in plaats van de in Windows gebruikelijke "\\"). 

#### Locatie van Geoide Composer opgeven aan de Geoide Viewer 
In de configuratie van Geoide Viewer staan de url's waarmee de database van Geoide Composer kan worden opgehaald.   
Het configuratie bestand staat in ``crs-geoide.conf``, bijvoorbeeld:   
``C:\geoide-crs\conf\crs-geoide.conf``

In de 'resources' items staat de url van de Geoide Composer:   

      geoide.service.components{
          mapProvider {              
              resources.maps = "http://localhost:3010/json-gv-api-maps"
              resources.services = "http://localhost:3010/json-gv-api-services"
              resources.featureTypes = "http://localhost:3010/json-gv-api-featuretypes"
              resources.serviceLayers = "http://localhost:3010/json-gv-api-servicelayers"
              resources.layers = "http://localhost:3010/json-gv-api-layers"
              configDir = null
          }
          imageProvider {
              dir = null
          }
      }   
   
Pas zo nodig het poortnummer aan dat bij installatie van Geoide Composer is opgegeven.

Toelichting:   
Deze urls worden aangeroepen, telkens als met de Composer een wijziging wordt opgeslagen.   
De Composer geeft na een wijziging een signaal aan de Viewer om de configuratie opnieuw op te halen.

# Verificatie
``
Ga met een browser naar adres http://localhost:POORT, waar POORT het nummer is, wat met de installatie van Geoide Composer is opgegeven (default 3010).
``   

Als alles goed is, verschijnt het hoofdscherm van de Composer en zijn de initieel geladen services, lagen en kaarten zichtbaar.    
Maak nu een account aan om items met de Composer te kunnen aanpassen.    
Klik op ``Sign in``, voer een gebruikersnaam en wachtwoord in en kies ``Create account``.

NB. Het opstarten in de browser, nadat de service is gestart, kan enige tijd duren omdat meteor eerst de applicatie moet bouwen.   
