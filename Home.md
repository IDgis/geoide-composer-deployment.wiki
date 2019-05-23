<div align="right"><A href="https://github.com/IDgis/geoide-develop/wiki">Geoide-overzicht</A></div> 

# Installatie
Geoide-Composer wordt momenteel in twee projecten gebruikt. 
1. De composer is geinstalleerd bij alle CRS2 klanten in combinatie met geoide-vfp (ca/crs viewer). Dit betreft een windows omgeving.
2. De composer wordt gebruikt in geoide-viewer. Dit is de online variant van geoide-vfp (ca/crs viewer). Hier draait de composer in een docker container.

Beide installaties vereisen een andere installatie procedure. De installatie op Windows wordt [hier](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-op-Windows-'offline') beschreven. Dit is een zogenaamde 'offline' installatie waar Meteor al is voorbereid. De installatie voor docker vind je [hier](https://github.com/IDgis/geoide-composer-deployment/wiki/Installatie-Composer-via-docker). 

# Update op docker
Het updaten naar de laatste versie is in docker vrij eenvoudig. Maak een nieuwe image met de laatste versie en gebruik deze als basis voor de nieuwe container. Zie hiervoor de installatie instructie voor docker.
# Migratie op docker
Voor migreren naar een andere server moet je zorgen dat de volumes met de db en de ge-uploade bestanden gebackuped zijn. Deze kunnen je daarna terugzetten op de nieuwe server. De installatie gaat volgens de installatie instructie voor docker.
