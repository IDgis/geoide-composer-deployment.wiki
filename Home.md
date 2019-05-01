
# Installatie
Geoide-Composer wordt momenteel in twee projecten gebruikt. 
1. De composer is geinstalleerd bij alle CRS2 klanten in combinatie met geoide-vfp (ca/crs viewer). Dit betreft een windows omgeving.
2. De composer wordt gebruikt in geoide-viewer. Dit is de online variant van geoide-vfp (ca/crs viewer). Hier draait de composer in een docker container.

Beide installaties vereisen een andere installatie procedure. De standaard installatie op Windows wordt [hier](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-op-Windows-zonder-internet-toegang) beschreven. Dit is een zogenaamde 'offline' installatie waar Meteor al is voorbereid. De installatie voor docker vind je [hier](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-via-docker). Er is ook een '[online](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-op-Windows)' installatie voor Windows. Deze wordt gebruikt om de offline installatie voor te bereiden.

# Update op docker
Het updaten naar de laatste versie is in docker vrij eenvoudig. Maak een nieuwe image met de laatste versie en gebruik deze als basis voor de nieuwe container. Zie hiervoor de installatie instructie voor docker.
# Migratie op docker
Voor migreren naar een andere server moet je zorgen dat de volumes met de db en de ge-uploade bestanden gebackuped zijn. Deze kunnen je daarna terugzetten op de nieuwe server. De installatie gaat volgens de installatie instructie voor docker.


# Migratie op Windows
In het algemeen wordt bij een migratie ook de laatste versie geinstalleerd, waardoor alleen de configuratie moet worden aangepast. 

- Installeer daarom de laatste versie volgens de instructie op windows. 
- Zorg er voor dat het settings.json bestand wel wordt aangepast naar de nieuwe situatie. 
- Hierna kan een MongoDB dump gemaakt worden van de oude installatie. Restore deze op de nieuwe server. Voor een uitgebreidere instructie zie de [README.md](https://github.com/IDgis/mongodb/tree/master/mongodb/scripts) in het bestand ``C:\mongodb\scripts``. 
- De ge-uploade bestanden moeten ook verplaatst worden. De locatie staat in het settings.json bestand.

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

