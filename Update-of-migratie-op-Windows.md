# Migratie op Windows
Standaard wordt een bestaande installatie verhuist. In overleg kan ook de laatste versie worden geinstalleerd en wordt alleen de configuratie overgenomen.

- Installeer de laatste versie volgens de instructie op windows. Gebruik echter niet de zip bestanden van een release, maar gebruik de bestaande bestanden van de oude server. Standaard zijn dit de mappen c:/mongodb, c:/geoide-composer en c:/.meteor 
- Zorg er voor dat het settings.json bestand wel wordt aangepast naar de nieuwe situatie. 
- Hierna kan een MongoDB dump gemaakt worden van de oude installatie. Restore deze op de nieuwe server. Voor een uitgebreidere instructie zie de [README.md](https://github.com/IDgis/mongodb/tree/master/mongodb/scripts) in het bestand ``C:\mongodb\scripts``. 
- De ge-uploade bestanden moeten ook verplaatst worden. De locatie staat in het settings.json bestand onder `legendGraphic->uploadFolder`
- Installeer Geoide Composer als een service
- Controleer de composer op localhost:3010
- Pas eventueel in de composer applicatie de url's naar de wms/wfs services aan.

# Update op Windows

1. stop de service bijv. ``geoide-composer``
2. ga naar ``C:\geoide-composer\meteor``
3. delete alles in deze folder

Voer je een offline update uit volg dan de stapen 4 t/m 6. Bij een online update voer je de stappen 7 t/m 9 uit. In beide gevallen voer je de laatste stap 10 uit.

### Offline:

4. Open de programmatuur zip: ``geoide-composer-installed-[versieNr].zip``
5. kopieer inhoud van zip (onder ``geoide-composer-installed-[versieNr]``, dus niet deze foldernaam zelf) naar ``C:\geoide-composer\meteor``
6.  Bij het updaten naar de laatste versie van de programmatuur, kan het zo zijn dat er ook een nieuwe versie van Meteor nodig is. Verwijder dan de map c:/.meteor en kopieer de map .meteor uit het zip bestand ``meteor-[versieNr].7z`` dan naar C:/.meteor

### Online:

7. Open de programmatuur zip: ``geoide-composer-[versieNr].zip``
8. kopieer inhoud van zip (onder ``geoide-composer-[versieNr]``, dus niet deze foldernaam zelf) naar ``C:\geoide-composer\meteor``
9. Ga in de command prompt naar ``C:\geoide-composert\meteor`` en voer daar de volgende regel uit: ``meteor npm install --save``

### Voor beide manieren:

10. start de service ``geoide-composer``

NB: Het opstarten kan lang duren omdat meteor eerst de applicatie moet bouwen.

